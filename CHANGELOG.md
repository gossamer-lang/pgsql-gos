# Changelog

## 0.2.1

- `foreign_key_violation(e)` and `DbError::is_foreign_key_violation` recognise a delete that an `ON DELETE RESTRICT` reference refuses. PostgreSQL 18 and later report it as `23001` instead of `23503`.

## 0.2.0

- Requires Gossamer 0.93.0.
- pgsql-gos is a `std::database::sql` driver: call `pgsql::driver::register()`, then `sql::open("postgres", url)`. Statements, transactions with an isolation level, `copy_in` / `copy_out`, and `listen` / `poll_notification` all work through it, and `sql::pool_open` shares connections between goroutines.
- `driver::Pipelined { sessions }` runs many goroutines over a few sessions per server, sending their statements together in one write per round trip. A transaction, a copy, or a listener gets a session to itself. `pipeline::share` and `PgConn::run_batch` are available for building on directly.
- Queries allocate less. Rows are decoded straight from the receive buffer, integers and booleans without copying, and integer parameters are sent in binary. An integer outside its parameter type's range is sent as text, so the server reports it as out of range.
- A binary `oid`, `xid`, `cid`, or `regproc` value of 2^31 or more now reads as the correct unsigned number instead of a negative one.
- `Value::as_int` returns `None` for a float that is NaN, infinite, or outside the `i64` range, instead of panicking.
- `bytea` in escape format rejects an octal escape above `\377` instead of panicking.
- An error about an unexpected protocol message shows the message's letter, or its hex code when the letter is not printable.
- `pgsql::VERSION` now reports the package version; it was stuck at `0.1.0`.

## 0.1.5

- Requires Gossamer 0.84.0.

## 0.1.4

- Requires Gossamer 0.80.0. A `json` / `jsonb` column's text is checked with `json::is_valid`, the new name of `json::valid`.

## 0.1.3

- Requires Gossamer 0.75.18.
- Every goroutine the driver starts runs inside a `cohort`, as Gossamer 0.75 requires: the dial raced against the connect timeout, the cancel-token test, and the service example's self-test server.
- `crypto::insecure::md5` and `md5_hex` take `Vec<u8>`, so the MD5 challenge hashes bytes; text goes through `as_bytes()`.

## 0.1.2

- Requires Gossamer 0.56.0, which removed shared references from the language: arguments no longer take `&`, and only a `&mut` parameter writes back to the caller.
- `pool.release(db)` and `limiter.release(db)` are now `pool.release(&mut db)` and `limiter.release(&mut db)`, because they close or reset the caller's connection. Before, the caller's variable still looked open, and compiled programs closed one socket twice and crashed.
- `conn::Column`'s `format` field is renamed `wire_format`, since `format` is reserved in Gossamer 0.56.
- Closing a connection that is already closed does nothing; it used to close the socket a second time.
- On compiled builds, a statement's SQL text could be overwritten by unrelated data, and the server reported `42601 syntax error at or near "gos_pgsql_sNN"`. Fixed.
- The cancel-request goroutine starts with `spawn`, which replaced `go`.

## 0.1.1

- Moved to `github.com/gossamer-lang/pgsql-gos`. Both the dependency key and the `use` path use the new id; the module name stays `pgsql_gos`.

## 0.1.0 - first release

- A PostgreSQL client written in Gossamer, speaking protocol version 3.0: startup, authentication, the simple and extended query protocols, COPY, and LISTEN/NOTIFY, over TCP or a Unix socket.
- Connection settings from a libpq keyword string or a `postgres://` URI, falling back to the `PG*` environment variables and then libpq's defaults. Multiple hosts are tried in order, and `target_session_attrs` decides which server is acceptable.
- TLS at every `sslmode` (`disable`, `prefer`, `require`, `verify-ca`, `verify-full`), with `sslrootcert` for a private root certificate, as in libpq.
- Authentication by trust, cleartext password, MD5, SCRAM-SHA-256, or SCRAM-SHA-256-PLUS. The server's SCRAM signature is checked before the session counts as authenticated, and channel binding is used whenever both sides support it, so a relayed exchange fails.
- Three timeouts:
  - `connect_timeout` (seconds) covers connecting, including the dial, so an unresponsive host fails at the deadline.
  - `socket_timeout` (seconds) covers each read or write after connecting, and catches a server that stops responding without closing.
  - `statement_timeout` (milliseconds) is sent at startup, so it is the session default and survives `RESET ALL`.
- Prepared statements with a per-connection cache of 256. The least recently used statement is evicted and deallocated on the server, so programs that generate SQL keep a bounded number of plans. `prepare_typed` fixes parameter types.
- When a migration invalidates a cached statement (`0A000` or `26000`), the statement is prepared again and the call retried, so migrations cause no failed queries.
- Result sets streamed row by row, server-side portals fetched in batches, and several statements pipelined in one round trip.
- Both wire formats, including arrays (with nulls, quoting, and nesting), composites, ranges and multiranges, `bytea` in hex and escape form, and `numeric` as exact digits.
- `timestamp`, `timestamptz`, `date`, `time`, `timetz`, `interval`, and `uuid` as typed values, at the server's resolution, for both reading and binding. `infinity` and `-infinity` work for `timestamp` and `date`, and values compare by the instant they represent.
- `json` and `jsonb` read as `Value::Json`, and bind with `pgsql::json`.
- Rows and result sets as JSON typed by each column: `pgsql::row_json`, `rows_json`, `db.query_json`, and `db.query_one_json`. `pgsql::insert_sql`, `select_sql`, `update_sql`, and `placeholders` build common statements.
- Transactions with isolation levels, `READ ONLY`, `DEFERRABLE`, and savepoints.
- COPY in both directions, streamed in chunks so neither side has to fit in memory. `copy_in_abort` leaves a failed load uncommitted.
- LISTEN and NOTIFY, with polling and a timeout. Notifications that arrive during another exchange are queued.
- Query cancellation through a token another goroutine can hold.
- Errors read `[SQLSTATE] message` with the server's detail and hint, and keep the SQLSTATE as a field, so wrapped errors can still be classified with `sqlstate_of`, `unique_violation`, `foreign_key_violation`, `not_null_violation`, `retryable`, and `in_error_class`. Notices are collected, with every field the protocol defines.
- A connection pool for one goroutine. A returned connection is reset to a fresh state, and `set_max_lifetime` retires old connections so a failover or rolling restart reaches the pool.
- `pgsql::limit_open` caps connections across goroutines. Each goroutine opens its own connection, and a permit passes between goroutines over a channel.
- Six examples in `examples/`, all run in CI: the main API, the two concurrency patterns, three ways to read a result too large for memory, a LISTEN/NOTIFY work queue, a JSON HTTP service, and the failures a correct program still has to handle. `examples/run-all.sh` runs them all.
- Requires Gossamer 0.55.3.
