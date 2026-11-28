# blob

Blob storage for Zell: one `blob.Bucket` interface (Read, Write, Exists,
Delete, List, Copy, SignedURL) over S3 (`OpenS3`, through
github.com/zell-lang/s3) and over a local directory (`OpenDir`), and
`blob.Open(url)` for `s3://bucket/prefix?endpoint=...` or `file:///dir`.

```toml
[dependencies]
blob = { git = "github.com/zell-lang/blob" }
```

```zell
import blob

async func main() void! {
    var b = blob.Open("file:///tmp/cache")?
    await b.Write("reports/today.txt", strings.Bytes("hello"), "text/plain")?
    println(strings.FromBytes(await b.Read("reports/today.txt")?))
    try await b.Read("missing") catch err {
        println(errors.Is(err, blob.ErrNotFound))
    }
}
```

## Status

Moved from the zell stdlib (`cloud.blob`): the namespace is now `blob`,
`ErrNotFound` is a package variable. `zell test` runs the S3 mock-server
suite (with the S3 and directory buckets) and the example; `tests/real/`
runs against MinIO.

## License

MIT
