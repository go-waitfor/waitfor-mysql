# waitfor-mysql

[![Build Status](https://github.com/go-waitfor/waitfor-mysql/workflows/Build/badge.svg)](https://github.com/go-waitfor/waitfor-mysql/actions)
[![Go Report Card](https://goreportcard.com/badge/github.com/go-waitfor/waitfor-mysql)](https://goreportcard.com/report/github.com/go-waitfor/waitfor-mysql)
[![Go Version](https://img.shields.io/badge/go-1.26+-blue.svg)](https://golang.org/dl/)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

Wait for MySQL with [waitfor v2](https://github.com/go-waitfor/waitfor).
Each attempt opens a fresh connection, selects the requested database if
specified, calls `PingContext`, and closes the connection.

## Installation

Requires Go 1.26 or later.

```sh
go get github.com/go-waitfor/waitfor-mysql/v2
```

When upgrading from v1, add `/v2` to both the integration and core import paths.
Handle the error returned by `waitfor.New` and use `time.Duration` for retry
intervals. Existing v1 consumers can continue using the original module paths.

## Quick start

```go
package main

import (
    "context"
    "log"
    "os"
    "time"

    "github.com/go-waitfor/waitfor-mysql/v2"
    "github.com/go-waitfor/waitfor/v2"
)

func main() {
    runner, err := waitfor.New(mysql.Use())
    if err != nil {
        log.Fatal(err)
    }

    err = runner.Test(context.Background(), []string{os.Getenv("MYSQL_URL")},
        waitfor.WithAttempts(5),
        waitfor.WithInterval(2*time.Second),
        waitfor.WithMaxElapsedTime(30*time.Second),
    )
    if err != nil {
        log.Fatal(err)
    }
}
```

Set `MYSQL_URL` to a MySQL connection URL before running the example.
The elapsed time limit applies to the entire wait. Use the driver's
`timeout`, `readTimeout`, and `writeTimeout` query parameters to bound
individual connection and I/O operations.

## Connection URLs

```text
mysql://[username[:password]@][host[:port]][/database][?parameters]
```

The default TCP address is `localhost:3306`. Use brackets around IPv6
addresses. Percent-encode reserved characters in credentials and database
names. The driver receives the decoded values.

```text
mysql://localhost:3306
mysql://user:password@localhost/mydb
mysql://user:p%40ssword@[::1]:3307/mydb?timeout=5s&parseTime=true
```

Use [go-sql-driver/mysql parameters](https://github.com/go-sql-driver/mysql#parameters)
in the query string. The removed `strict` option is unsupported. Invalid
configuration returns an error matching `waitfor.ErrInvalidArgument` before
the first connection attempt. Check readiness errors with `errors.Is(err,
waitfor.ErrWait)`. Avoid logging raw URLs or individual result fields, which
may include credentials.

## Tests

```sh
go test -race ./...
```

To run the authenticated connection test locally, set `WAITFOR_MYSQL_TEST_URL`
to a reachable test database URL and run the following command. CI runs this
test against a disposable MySQL 8.4 service.

```sh
go test -count=1 -v -run '^TestMySQLIntegration$' ./...
```

## License

[Apache License 2.0](LICENSE)
