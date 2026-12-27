# S3 driver for Kosh

Read-only object browsing for [Kosh](https://github.com/koshdb/kosh). The native Rust worker uses the [driver protocol](https://github.com/koshdb/drivers) over standard input and output. Kosh distributes the reviewed adapter through its [driver catalog](https://kosh.cc.cd/drivers/).

## Browse S3 objects

Choose **Amazon S3** when adding a connection and approve the optional driver. Enter the bucket and region. Leave the host blank for AWS or enter the hostname of a trusted S3-compatible endpoint without a scheme or path. Use HTTPS. Only local loopback endpoints allow disabling TLS.

Enter an access key ID and secret access key, or leave both blank for a public bucket that permits listing. The driver does not read the AWS CLI profile. Temporary credentials that require a session token are not supported. Use a dedicated identity with [ListBucket](https://docs.aws.amazon.com/AmazonS3/latest/API/API_ListObjectsV2.html) limited to the intended prefix and [GetObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_GetObject.html) limited to the objects you want to preview. Set permissions on the server. The prefix field is a browsing restriction.

For a connection with prefix `reports/`, open **objects** and page through the results, or run one command at a time.

| Command | Result |
| --- | --- |
| `LIST` | One page of keys under `reports/` |
| `LIST 2026/` | Keys under `reports/2026/` |
| `GET "reports/2026/sales & tax.csv"` | A UTF-8 preview of up to 64 KiB using the full key |

Use a JSON string to preserve leading or trailing spaces. The driver issues read requests only and refuses redirects. Connecting makes a small list request. Listings use continuation tokens and fetch up to 1,000 keys per page. Requests, retrieval, transfer and optional audit logging can incur charges. To audit object reads in AWS, configure [CloudTrail data events](https://docs.aws.amazon.com/AmazonS3/latest/userguide/cloudtrail-logging-s3-info.html) for the relevant bucket. Treat keys and query history as potentially sensitive.

## Folder and range commands on the development branch

Use the matching desktop and worker builds. The published 0.6.3 worker supports the original `LIST` and `GET` commands.

* `BROWSE {"prefix":"2026/"}` lists immediate children of `reports/2026/`. Start at the configured prefix with `{"prefix":""}`. The columns are kind, full key, size, modification time and ETag. When `has_more` is true, pass the first response message back as `cursor` with the same prefix.
* `READ {"key":"reports/2026/photo.jpg","offset":0,"length":65536,"etag":"\"v1\""}` reads a byte range. Use the exact ETag from the listing, including quotes, for all reads of the same file. Refresh after an object change. The offset is zero-based and the length must be between 1 and 262144 bytes. The result is one binary cell.

The browser, table and console share a serialized HTTP client. Opening a folder does not fetch its files. Only opening a preview or playing media requests object bytes.

## Develop and test

Use stable Rust and the checked-in lockfile.

```sh
cargo test --locked
cargo clippy --locked --all-targets -- -D warnings
cargo build --release --locked
```

The tests start an ephemeral HTTP server on loopback and use synthetic keys. They exercise connection reuse, pagination, idle release, cancellation, bounded previews and redaction. They require no AWS account. Never put credentials in source, logs or issue reports.
