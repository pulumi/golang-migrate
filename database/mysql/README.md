# MySQL

`mysql://user:password@tcp(host:port)/dbname?query`

| URL Query  | WithInstance Config | Description |
|------------|---------------------|-------------|
| `x-migrations-table` | `MigrationsTable` | Name of the migrations table |
| `x-no-lock` | `NoLock` | Set to `true` to skip `GET_LOCK`/`RELEASE_LOCK` statements. Useful for [multi-master MySQL flavors](https://www.percona.com/doc/percona-xtradb-cluster/LATEST/features/pxc-strict-mode.html#explicit-table-locking). Only run migrations from one host when this is enabled. |
| `x-statement-timeout` | `StatementTimeout` | Abort any statement that takes more than the specified number of milliseconds, functionally similar to [Server-side SELECT statement timeouts](https://dev.mysql.com/blog-archive/server-side-select-statement-timeouts/) but enforced by the client. Available for all versions of MySQL, not just >=5.7. With `x-metadata-lock-timeouts`, the timeout applies to each attempt rather than the whole schedule, so set it above the largest entry or a long attempt is cancelled before its lock wait ends. | 
| `x-metadata-lock-timeouts` | `MetadataLockTimeouts` | Comma-separated `lock_wait_timeout` seconds, one per attempt, e.g. `1,1,4,10`. An attempt that fails with `ER_LOCK_WAIT_TIMEOUT` is retried with the next timeout; the migration fails once the list is exhausted. A transaction the file left open is rolled back first; DDL that already ran is not, and the retry runs the whole file again. Unset makes one attempt under the server's `lock_wait_timeout`. |
| `x-metadata-lock-retry-delay` | `MetadataLockRetryDelay` | Minimum pause between those attempts as a Go duration, e.g. `30s`; each pause is jittered uniformly up to twice that. Requires `x-metadata-lock-timeouts`. |
| | `MetadataLockHelpURL` | Optional link appended to the metadata-lock retry log lines and to the error when the attempts run out. |
| `x-metadata-lock-timeout`, `x-metadata-lock-retries` | | Deprecated: equivalent to `x-metadata-lock-timeouts` repeating one timeout `retries+1` times, with a 0.5s minimum retry delay (pauses of 0.5–1s). A timeout of 0 or unset leaves `lock_wait_timeout` untouched on each attempt. `retries` above 1000 is rejected. Cannot be combined with `x-metadata-lock-timeouts` or `x-metadata-lock-retry-delay`. |
| `dbname` | `DatabaseName` | The name of the database to connect to |
| `user` | | The user to sign in as |
| `password` | | The user's password | 
| `host` | | The host to connect to. |
| `port` | | The port to bind to. |
| `tls`  | | TLS / SSL encrypted connection parameter; see [go-sql-driver](https://github.com/go-sql-driver/mysql#tls). Use any name (e.g. `migrate`) if you want to use a custom TLS config (`x-tls-` queries). |
| `x-tls-ca` | | The location of the CA (certificate authority) file. |
| `x-tls-cert` | | The location of the client certificate file. Must be used with `x-tls-key`. |
| `x-tls-key` | | The location of the private key file. Must be used with `x-tls-cert`. |
| `x-tls-insecure-skip-verify` | | Whether or not to use SSL (true\|false) | 

## Use with existing client

If you use the MySQL driver with existing database client, you must create the client with parameter `multiStatements=true`:

```go
package main

import (
    "database/sql"
    
    _ "github.com/go-sql-driver/mysql"
    "github.com/pulumi/golang-migrate/v4"
    "github.com/pulumi/golang-migrate/v4/database/mysql"
    _ "github.com/pulumi/golang-migrate/v4/source/file"
)

func main() {
    db, _ := sql.Open("mysql", "user:password@tcp(host:port)/dbname?multiStatements=true")
    driver, _ := mysql.WithInstance(db, &mysql.Config{})
    m, _ := migrate.NewWithDatabaseInstance(
        "file:///migrations",
        "mysql", 
        driver,
    )
    
    m.Steps(2)
}
```

## Upgrading from v1

1. Write down the current migration version from schema_migrations
1. `DROP TABLE schema_migrations`
2. Wrap your existing migrations in transactions ([BEGIN/COMMIT](https://dev.mysql.com/doc/refman/5.7/en/commit.html)) if you use multiple statements within one migration.
3. Download and install the latest migrate version.
4. Force the current migration version with `migrate force <current_version>`.
