s3fs supports a variety of non-Amazon S3 services.  Users can override the default URL via the `-o url=https://` option.  Some providers do not support the full S3 API, e.g., lacking multi-part upload.  Examples follow:

## Dream Objects

```
s3fs BUCKET PATH \
    -o url=https://objects-us-east-1.dream.io
```

## Google Cloud Storage

```
s3fs BUCKET PATH \
    -o url=https://storage.googleapis.com \
    -o nomultipart
```

## S3Proxy

[S3Proxy](https://github.com/gaul/s3proxy) allows mounting non-S3 buckets, e.g., Microsoft Azure Blob.

```
s3fs BUCKET PATH \
    -o url=http://127.0.0.1:8081 \
    -o use_path_request_style
```