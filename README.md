# pgsql-gos

[![CI](https://github.com/gossamer-lang/pgsql-gos/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/gossamer-lang/pgsql-gos/actions/workflows/ci.yml)

A PostgreSQL driver written entirely in Gossamer.

The driver speaks the PostgreSQL protocol (version 3.0) directly over a TCP
or Unix socket. It uses no libpq, no Rust binding, and nothing outside the
Gossamer standard library: the message framing, SASL authentication, the
extended query protocol, COPY, LISTEN/NOTIFY, and the type codec are all
Gossamer code in `src/`.

```gossamer
use std::errors
use "github.com/gossamer-lang/pgsql-gos" as pgsql

fn main() -> Result<(), errors::Error> {
    let mut db = pgsql::connect("host=/var/run/postgresql dbname=app")?
    defer db.close()

    let _ = db.execute(
        "INSERT INTO people (name, age) VALUES ($1, $2)"
        #[pgsql::text("Ada"), pgsql::int(36)]
    )?

    for row in db.query("SELECT name, age FROM people ORDER BY name", #[])? {
        println("{} is {}", row.text_of("name")?, row.i64_of("age")?)
    }
    Ok(())
}
```

## Installing

```toml
# project.toml
[dependencies]
"github.com/gossamer-lang/pgsql-gos" = { git = "https://github.com/gossamer-lang/pgsql-gos", tag = "v0.2.0" }
```

Everything is available through the imported module. The submodules
(`value`, `temporal`, `conn`, `client`, `config`, `oid`, `rowmap`, `pool`)
are there when you need a type by name (`pgsql::value::Value`,
`pgsql::temporal::Timestamp`, `pgsql::conn::Row`).

## Connecting

Both libpq formats work: a keyword string and a URI. A parameter you leave
out falls back to its `PG*` environment variable, then to libpq's default:

```gossamer
pgsql::connect("host=localhost port=5432 user=me password=secret dbname=app")?
pgsql::connect("postgres://me:secret@localhost/app?sslmode=require")?
pgsql::connect("host=/var/run/postgresql dbname=app")?           // Unix socket
pgsql::connect("host=a.example.com,b.example.com dbname=app \
                target_session_attrs=read-write")?               // failover
```

Recognized parameters: `host`, `port`, `user`, `password`, `dbname`,
`sslmode`, `sslrootcert`, `channel_binding`, `application_name`,
`target_session_attrs`, `connect_timeout`, `socket_timeout`,
`statement_timeout`, `options`. Any other parameter is sent to the server as a
session setting at startup, so `search_path=app,public` works.

`pgsql::parse_config` returns the parsed parameters if you want to change them
before connecting.

### Deadlines

Three parameters limit three different waits. A program that wants a query to
fail instead of hanging usually wants the last two:

| Parameter | Unit | Limits |
|---|---|---|
| `connect_timeout` | seconds | Connecting: the dial, the TLS handshake, and authentication. Nothing after that. |
| `socket_timeout` | seconds | Each socket read or write after connecting. It catches a server that stops responding without closing the connection. |
| `statement_timeout` | milliseconds | The server's `statement_timeout`: the server cancels a long query, which reports `57014`. |

```gossamer
pgsql::connect("host=db.example.com dbname=app \
                connect_timeout=5 socket_timeout=30 statement_timeout=10000")?
```

`connect_timeout` works as in libpq: it limits connecting only, so a query
that runs longer is not affected. It applies to each host in a multi-host list
separately, so an unreachable first host fails after that time instead of
waiting for the operating system to give up.

`socket_timeout` is specific to this driver. libpq gets the same effect with
`tcp_user_timeout` and keepalive settings, which need socket options
`std::net` does not offer, so this driver uses a read deadline instead. A
connection that times out is closed, because the exchange stopped part-way.
It has no effect on a Unix socket, which has no read deadline; a local server
that dies closes the socket instead of going silent.

`statement_timeout` is sent at startup instead of with a later `SET`, so it is
the session default and survives `RESET ALL`.

### TLS

`sslmode` works as in libpq: `disable`, `prefer` (the default), `require`,
`verify-ca`, and `verify-full`. `require` encrypts without checking the
certificate; `verify-ca` and `verify-full` check it, and `sslrootcert` names a
PEM root certificate to use instead of the system store. A Unix-socket
connection is local and does not use TLS.

### Authentication

Trust, cleartext password, MD5, and SCRAM-SHA-256 all work. With SCRAM, the
driver checks the server's signature before accepting the session, so a server
that does not know the stored password verifier is rejected.

SCRAM channel binding (`SCRAM-SHA-256-PLUS`) ties authentication to the TLS
connection, so an exchange relayed through another connection fails. It is
used whenever the server offers it and the connection has a server
certificate. The binding type is `tls-server-end-point`, which hashes the
server's certificate with SHA-256. `channel_binding=require` refuses to
authenticate without it and explains why; a plain connection has no
certificate. GSSAPI and SSPI are reported as unsupported. See [what the driver does not
do](#what-the-driver-does-not-do).

## Values

A parameter is a `value::Value`, built with these functions:

```gossamer
pgsql::null()            pgsql::boolean(true)     pgsql::int(42)
pgsql::float(1.5)        pgsql::numeric("12.50")  pgsql::text("Ada")
pgsql::bytes(#[0, 255])  pgsql::int_array(#[1,2])  pgsql::text_array(#["a","b"])
pgsql::array(items)      pgsql::record(fields)
pgsql::opt_int(maybe)    pgsql::opt_text(maybe)
pgsql::timestamp(at)     pgsql::date(day)         pgsql::time(clock)
pgsql::interval(span)    pgsql::uuid(id)          pgsql::json("{\"a\": 1}")
```

`numeric` takes the digits as text, so an exact decimal is never rounded
through a float. `text` binds any type you have as text, such as an `inet`, a
range, or a geometric type; the server parses it.

Read a column with the methods on `Row`, by index (`_at`) or by name (`_of`):

```gossamer
row.i64_of("id")?         row.f64_of("ratio")?      row.bool_of("active")?
row.text_of("name")?      row.bytes_of("blob")?     row.json_of("doc")?
row.array_of("tags")?     row.record_of("addr")?    row.range_of("span")?
row.multirange_of("gaps")?
row.timestamp_of("at")?   row.date_of("day")?       row.time_of("clock")?
row.interval_of("span")?  row.uuid_of("id")?        row.system_time_of("at")?
row.opt_i64_of("score")?  row.opt_text_of("note")?  row.is_null_of("note")
```

Every non-NULL value has a text form, so `text_of` always works: `numeric`
keeps every digit, and a type with no specific method arrives exactly as the
server wrote it.

### Dates, times, intervals, and UUIDs

`timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, and `uuid`
decode to dedicated types, in either wire format, at the server's
resolution:

```gossamer
let at = row.timestamp_of("created_at")?
at.year  at.month  at.day  at.hour  at.minute  at.second  at.micros
at.offset_minutes            // None for a `timestamp without time zone`
at.to_unix_micros()          // microseconds, not milliseconds
at.to_rfc3339()              // "2026-08-16T12:34:56.789012Z"
at.to_utc()  at.date()  at.time()
```

An `interval` keeps the three parts PostgreSQL stores separately, because
they do not convert exactly: a month is not a fixed number of days, and a day
is not a fixed number of hours across a daylight-saving change.

```gossamer
let span = row.interval_of("age")?
span.months  span.days  span.micros
span.to_approximate_micros()   // a month as 30 days, when you have decided to
```

`timestamp` and `date` can be `infinity` or `-infinity`, and both read and
bind correctly in both wire formats (`at.bound`).

Values compare by the moment they represent, not by their fields: two
timestamps in different zones have different clock fields for the same
moment, and the infinities sort at the ends. Compare with `a.is_before(b)` /
`a.is_after(b)`, and sort by the Unix time:

```gossamer
let at = row.timestamp_of("created_at")?
at.is_before(deadline)      at.is_after(start)
rows.sort_by_key(|row| row.timestamp_of("created_at")?.to_unix_micros())
```

A `uuid` is its 16 bytes; `to_string` writes the standard form. `std::time`
counts milliseconds, so `row.system_time_of` returns that type when you need
it, dropping the microseconds `timestamp_of` keeps.

### Rows as JSON

A row renders as a JSON object keyed by column name, with each value typed by
its column: integers and floats as numbers, `numeric` as a string so no digit
is lost, `json` and `jsonb` inserted as they are, `bytea` as an array of
bytes, and an array column as a JSON array:

```gossamer
db.query_json("SELECT id, name FROM people", #[])?      // [{"id":1,...},...]
db.query_one_json("SELECT ... WHERE id = $1", #[id])?   // {"id":1,...}
pgsql::row_json(row)   pgsql::rows_json(rows)
```

To read a row into a struct, decode its JSON:

```gossamer
use std::encoding::json

struct Person { id: i64, name: String }

let row = db.query_one("SELECT id, name FROM people WHERE id = $1", #[id])?
let person = json::decode::<Person>(pgsql::row_json(row))
```

A NULL column decodes to `None` in an `Option` field, and a value to `Some`.
For writing, `pgsql::insert_sql`, `select_sql`, `update_sql`, and
`placeholders` build the statement from a column list, so you only supply the
parameters:

```gossamer
let columns: Vec<String> = #["id", "name"]
db.execute(
    pgsql::insert_sql("people", columns)
    #[pgsql::int(person.id), pgsql::text(person.name)]
)?
```

### Wire formats

Results arrive in text format by default, which every PostgreSQL type
supports. `db.set_result_format(pgsql::value::FORMAT_BINARY)` switches to
binary for the types the driver decodes in binary: integers, floats, `bool`,
`bytea`, text, `json`/`jsonb`, `uuid`, `numeric`, and arrays of these.
Parameters are sent as text, except `bytea`, which is sent as binary.

## Statements

```gossamer
db.execute(sql, params)?          // rows affected
db.query(sql, params)?            // every row
db.query_one(sql, params)?        // exactly one row, or an error
db.query_opt(sql, params)?        // at most one row
db.query_value(sql, params)?      // the single value of a 1x1 result
db.query_raw(sql, params)?        // a stream, pulled with next_row
db.batch_execute(sql)?             // DDL or a script, no parameters
db.simple_query(sql)?              // every result set of a multi-statement query
```

A call with parameters prepares its statement the first time and caches it
by SQL text, so repeating a query takes one round trip. The cache holds 256
statements. It evicts the least recently used one and deallocates it on the
server, so a program that generates SQL keeps a limited number of plans on
both sides:

```gossamer
db.set_statement_cache_capacity(1_000)   // or 0 to prepare every call
db.statement_cache_len()                 // what it holds now
db.clear_statement_cache()               // drop them all, on both sides
db.set_statement_cache(false)            // off entirely
```

A migration can change the result of a cached statement. The server then
reports `0A000`, or `26000` if it dropped the statement. The driver clears its
cache, prepares the statement again against the new schema, and retries the
call, so a migration does not cause failed queries. Other errors are reported
as they are. Inside a transaction this one is reported too: the transaction
has already failed, and only the caller can roll it back.

`db.prepare` / `db.prepare_typed` return the statement, with its parameter
types and column descriptions, if you want to keep it yourself.

For a result too large to hold at once, stream it:

```gossamer
let mut rows = db.query_raw("SELECT id FROM big", #[])?
loop {
    match db.next_row(&mut rows)? {
        Some(row) => consume(row.i64_at(0)?),
        None => break,
    }
}
```

After the last row, the connection is ready for the next call.
`db.close_stream(&mut rows)` stops early and discards the rest of the
result.

A server-side portal fetches in batches inside a transaction:

```gossamer
let mut tx = db.transaction()?
let mut portal = db.open_portal("SELECT id FROM big", #[])?
loop {
    let batch = db.fetch(&mut portal, 500)?
    if batch.len() == 0 { break }
    for row in batch { consume(row.i64_at(0)?) }
}
db.commit(&mut tx)?
```

`db.pipeline(sql_list, param_sets)` sends several statements before reading
the replies, so a batch of writes takes one round trip.

## Through `std::database::sql`

The driver registers with Gossamer's standard SQL interface as `postgres`, so
a program opens PostgreSQL like any other database:

```gossamer
use {std::{database::sql, errors}, pgsql_gos as pgsql}

fn main() -> Result<(), errors::Error> {
    pgsql::driver::register()
    let mut db = sql::open("postgres", "host=/var/run/postgresql dbname=app")?
    db.execute("INSERT INTO people (name, age) VALUES ($1, $2)", [
        sql::Value::Text("Ada"), sql::Value::Int(36)
    ])?
    let mut rows = db.query("SELECT id FROM people WHERE name = $1", [sql::Value::Text("Ada")])?
    while let Some(row) = rows.next_row()? {
        println("{}", row.get_i64("id")?)
    }
    rows.close()?
    db.close()
}
```

Placeholders are PostgreSQL's `$1`, `$2`. A connection is one session: its
statements and result sets take turns on the socket, and a query reads all its
rows before returning. Transactions (`db.begin()`, `begin_with(level)`),
`copy_in` / `copy_out`, and `listen` / `poll_notification` all work.
`last_insert_id()` returns `None`; use `INSERT .. RETURNING id` to get a new
row's id. A `numeric` comes back as exact text, a `timestamp` / `timestamptz`
as RFC 3339 text, `bytea` as a blob, and any other non-scalar type as the text
PostgreSQL writes for it.

`driver::Pipelined { sessions: n }` is the same driver for a server that many
goroutines query at once. Its connections are free to open and share `n`
sessions per server. Statements waiting for a session are sent together, with
one write and one read per batch. Each statement runs in its own implicit
transaction, so an error in one does not affect the rest of the batch. A
connection that starts a transaction, a copy, or a listener gets a session to
itself until it finishes. There is no background goroutine: whichever
goroutine finds a session free runs the next batch. `pipeline::share(url)`
gives you the shared session without the `sql` driver.

## Transactions

```gossamer
let mut tx = db.transaction()?
let _ = db.execute("UPDATE accounts SET balance = balance - $1 WHERE id = $2", #[...])?
let point = db.savepoint(&mut tx)?
match db.execute(risky, #[])? {
    ...
}
db.rollback_to(point)?      // the transaction stays usable
db.commit(&mut tx)?
```

`db.begin_with(options)` sets the isolation level, `READ ONLY`, and
`DEFERRABLE`:

```gossamer
let mut options = pgsql::client::TxOptions::defaults()
options.isolation = pgsql::client::Isolation::Serializable
options.read_only = false
options.deferrable = false
```

A failed statement inside a transaction makes the rest of it fail until a
rollback. That is PostgreSQL's rule, so put a step that may fail behind a
savepoint when the transaction should continue.

## COPY

```gossamer
db.copy_in_rows("COPY people (name, age) FROM STDIN", rows)?   // escaped for you
db.copy_in("COPY people FROM STDIN WITH (FORMAT csv)", bytes)? // your own payload
db.copy_out("COPY people TO STDOUT")?                           // raw bytes
db.copy_out_lines("COPY people TO STDOUT")?                     // split into lines
```

`copy_in_rows` writes each row in COPY's text format, escaping tabs,
newlines, backslashes, and NULL, and sends the rows in batches.

A load too large for memory can be sent in chunks. A chunk does not have to
end at a row boundary; the server joins the stream:

```gossamer
let mut copy = db.copy_in_begin("COPY people (name, age) FROM STDIN")?
for batch in batches {
    db.copy_in_write_rows(&mut copy, batch)?     // or copy_in_write for bytes
}
let rows = db.copy_in_end(&mut copy)?
```

`db.copy_in_abort(&mut copy, reason)` stops part-way, and the server keeps
none of it.

A result too large for memory can be read the same way, by chunk or by
line:

```gossamer
let mut copy = db.copy_out_begin("COPY people TO STDOUT")?
while let Some(line) = db.copy_out_line(&mut copy)? {
    consume(line)
}
```

After the last line, the connection is ready for the next call.
`db.copy_out_end(&mut copy)` stops early and discards the rest.

## LISTEN / NOTIFY

```gossamer
db.listen("orders")?
db.notify("orders", "order 42 shipped")?
match db.poll_notification(5_000)? {
    Some(n) => println("{}: {}", n.channel, n.payload)
    None => println("nothing within five seconds")
}
```

A notification that arrives during another call is queued, not lost;
`db.take_notification()` reads the queue without touching the socket. Channel
names are quoted, so a name from user input cannot inject SQL.

## Cancelling a query

A cancel request uses a separate connection, because the one running the
query is busy:

```gossamer
let token = db.cancel_token()
let cancel = || {
    time::sleep(1_000)
    let _ = token.cancel()
}
spawn(cancel, reason: "cancel token")
let outcome = db.query("SELECT pg_sleep(60)", #[])   // reports 57014
```

## Errors

A failed call reports `[SQLSTATE] message`, followed by the server's detail
and hint when there are any. Branch on the SQLSTATE, which stays the same
across server versions and languages:

```gossamer
match db.execute(insert, params) {
    Ok(n) => n,
    Err(e) if pgsql::unique_violation(e) => 0,
    Err(e) if pgsql::retryable(e) => retry(),
    Err(e) => return Err(e),
}
```

The SQLSTATE is also stored as a field on the error, and wrapping keeps it,
so code several layers up can still check it:

```gossamer
let wrapped = errors::wrap(e, "saving the person")
pgsql::unique_violation(wrapped)     // still true
pgsql::sqlstate_of(wrapped)          // still "23505"
```

`pgsql::sqlstate_of`, `unique_violation`, `foreign_key_violation`,
`not_null_violation`, `retryable`, and `in_error_class` classify an error.
`db.take_notices()` returns the notices the server sent, each as a
`dberror::DbError` with every field the protocol defines (severity, code,
detail, hint, position, schema, table, column, constraint, and the server's
file, line, and routine).

## Concurrency

A connection runs one request at a time: two overlapping requests would mix
their messages, so every call takes `&mut`. Give each concurrent task its own
connection, or share connections through `std::database::sql` with
`sql::pool_open("postgres", url, n)` or `driver::Pipelined`, which any
goroutine can use.

```gossamer
cohort {
    for shard in shards {
        spawn(|| {
            let mut db = pgsql::connect(url)?
            defer db.close()
            work(&mut db, shard)
        })
    }
}?
```

`pgsql::pool_open(url, max)` gives one goroutine a pool that reuses
connections and limits how many are open.

```gossamer
let mut pool = pgsql::pool_open(url, 8)?
pool.warm(2)?                        // open some before the first caller
pool.set_test_on_acquire(true)       // a round trip before lending, so a
                                     // restarted server reconnects rather
                                     // than failing a caller's first query
pool.set_max_lifetime(30 * 60_000)   // retire a connection after half an hour
pool.set_reset_on_release(false)     // keep what a borrower set (see below)

let mut db = pool.acquire()?
let outcome = work(&mut db)
pool.release(&mut db)
```

A returned connection is reset to the state of a new one before it is
reused: an open transaction is rolled back, and `RESET ALL; CLOSE ALL;
UNLISTEN *; DISCARD TEMP; DISCARD SEQUENCES` clears the rest. Otherwise a
`SET search_path` or `SET statement_timeout` from one user would change the
next user's queries, and temporary tables and LISTEN registrations would
remain. The reset costs one round trip per release;
`set_reset_on_release(false)` turns it off when no user changes the session.
`db.reset_session()` does the same on a connection you hold directly.

The reset is `DISCARD ALL` without its `DEALLOCATE ALL`, so the
prepared-statement cache is kept. Settings from the connection string are kept
too, `statement_timeout` included, because they are the session defaults.

`set_max_lifetime` limits how long a connection stays in the pool. Without it,
connections stay on the server they first reached, so the pool only notices a
failover, a rolling restart, or a changed address when connections fail. The
age is checked when a connection is handed out and when it is returned, so a
connection in use is never taken away. `db.age_ms()` reports a connection's
age.

A pool belongs to one goroutine. To limit connections across goroutines while
each goroutine opens its own, use a limiter. Goroutines share only permits,
which pass safely over a channel:

```gossamer
let limiter = pgsql::limit_open(url, 8)?
cohort {
    for shard in shards {
        spawn(|| work(limiter, shard))
    }
}?

fn work(limiter: pgsql::pool::Limiter, shard: i64) -> Result<(), errors::Error> {
    let mut db = limiter.acquire()?      // waits for a permit, then connects
    let outcome = run(&mut db, shard)
    limiter.release(&mut db)             // closes it, gives the permit back
    outcome
}
```

`acquire` waits for a permit instead of failing. If a connection fails to
open, its permit is returned, so a server that refuses connections does not
use up the limiter.

A limiter limits how many connections exist but does not reuse them, so a
request handler in its own goroutine connects once per request. To reuse
connections across goroutines, use `sql::pool_open`.

## Examples

Six programs in `examples/`. Each depends on the driver by path, so it tests
the working copy, creates and drops its own tables, and runs in CI.

| Example | What it is about |
|---|---|
| `crud` | The basics: connect, insert with parameters, read typed columns, read a row into a struct, bulk load, roll back. |
| `concurrent` | Both concurrency patterns: a `Limiter` for work across goroutines, each with its own connection, and a `Pool` that reuses connections in one goroutine. It counts its sessions on the server to show the limit holding. |
| `streaming` | 250,000 rows read three ways (a row stream, a portal in batches, and COPY by line) without holding the whole result. |
| `notify` | A work queue on LISTEN / NOTIFY: a worker waits on the channel instead of polling, then reads the table, since a notification only signals that work exists. |
| `service` | A JSON HTTP API. Each handler runs in its own goroutine and uses a limiter, and the SQLSTATE decides the status code. |
| `resilience` | Failures a correct program still has to handle: a retried serialization conflict, a classified constraint violation, a savepoint around a step that may fail, and a migration under a cached statement. |

Run one:

```
cd examples/streaming
GOS_PGSQL_URL='host=/var/run/postgresql dbname=gos_pgsql_test' gos run .
```

Or all of them, as CI does:

```
GOS_PGSQL_URL='host=/var/run/postgresql dbname=gos_pgsql_test' examples/run-all.sh
```

`examples/service` serves until stopped. With `--selftest` it binds a port,
calls every route, and exits:

```
cd examples/service
GOS_PGSQL_URL='...' gos run .              # serves on 8080
GOS_PGSQL_URL='...' gos run . --selftest   # checks every route and exits
```

Each example's `project.toml` uses the working copy. To use the published
package instead, replace the path with the git URL in the comment above it.

## Tests

Unit tests sit beside the code and need no server. They cover the codec in
both wire formats, the date and time arithmetic, connection-string parsing,
error classification, and JSON rendering:

```
gos test src
```

The integration suite in `tests/integration` depends on the driver by path, so
it tests the working copy, and it needs a real server:

```
cd tests/integration
GOS_PGSQL_TEST_URL='host=/var/run/postgresql dbname=gos_pgsql_test' gos test .
```

`gos test .` at the repository root runs both suites. Each test creates and
drops its own tables, so a run leaves nothing behind.

Set `GOS_PGSQL_TCP_URL` too to test over TCP. Some tests need it and are
skipped without it: SCRAM-SHA-256, channel binding, and `socket_timeout`,
since only a TCP socket has a read deadline.

Two tests check consistency instead of fixed expected values. One reads every
value in both wire formats and compares the results, so text and binary
decoding cannot disagree. The other reads every column by index and by name
and compares them.

`gos test` runs on the bytecode VM, so it cannot check that the compiled tiers
agree. `tests/parity` is a program that exercises the codec in both wire
formats, date arithmetic, streamed COPY, the statement cache, JSON rendering,
and many statements with new SQL text, and prints output with no clock, PID,
or server version in it. Its runner builds and runs it on all three tiers and
compares the output byte for byte:

```
GOS_PGSQL_TEST_URL='host=/var/run/postgresql dbname=gos_pgsql_test' \
    tests/parity/run.sh
```

### What CI runs

- `gos fmt --check`, `gos check`, and `gos lint` on the driver, and
  `gos check` on every example.
- The unit and integration suites against PostgreSQL 15, 16, 17, 18, and 19.
  The protocol is the same across them but the built-in types are not, so a
  codec change that needs a newer server fails here.
- Every example, run against each of those versions.
- Every example built with `gos build --release`, as a deployment would.
- The tier-parity program on all three tiers.
- All of the above again over a Unix socket, which skips TLS and has no read
  deadline.

## What the driver does not do

- **GSSAPI and SSPI** authentication are reported as unsupported.
- **Channel binding other than `tls-server-end-point`.** `tls-exporter` needs
  a TLS key exporter, which `std::net` does not offer. A certificate signed
  with a digest other than SHA-256 is still bound with SHA-256, as PostgreSQL
  does.
- **Sharing a `pgsql::connect` connection or `pgsql::pool_open` pool between
  goroutines.** Use `pgsql::limit_open` to limit connections across
  goroutines, or share connections through `std::database::sql` with
  `sql::pool_open("postgres", url, n)`. See [Concurrency](#concurrency).
- **Built-in row-to-struct mapping.** Decode `pgsql::row_json(row)` with
  `json::decode::<T>`; see [Rows as JSON](#rows-as-json).
- **Client certificates** (`sslcert` / `sslkey`). The TLS support in
  `std::net` cannot present a client certificate.
- **`~/.pgpass` and `PGPASSFILE`.** libpq refuses a password file that other
  users can read, and `fs::Metadata` does not report file permissions, so the
  driver could not apply the same check. Pass the password, or set
  `PGPASSWORD`.
- **`verify-ca` without a host-name check.** In libpq, `verify-ca` checks the
  certificate chain but not the host name. Here the host name is always checked
  along with the chain, so `verify-ca` works like `verify-full`. It may refuse
  a connection libpq would accept (a certificate whose name does not match the
  host), never the reverse.

## Toolchain

The package needs Gossamer 0.93.0 or newer. It implements the `sql::Driver`
trait from Gossamer 0.88, and the pipelined driver keeps spare connections in
`sync::Pool`, new in 0.93.0.

`tests/parity/run.sh` runs one program on the bytecode VM (`gos run`,
`gos test`), the Cranelift JIT (`gos build`), and LLVM (`gos build
--release`) and compares the output byte for byte on every CI run. The three
tiers agree.
