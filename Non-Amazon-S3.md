s3fs supports a variety of non-Amazon S3 services.  Users can override the default URL via the `-o url=https://` option.  Some providers do not support the full S3 API, e.g., lacking multi-part upload.  Examples follow:

## Alibaba

```
s3fs BUCKET PATH \
    -o url=https://oss-ap-northeast-1.aliyuncs.com \
    -o nomixupload
```

* [endpoints](https://www.alibabacloud.com/help/doc-detail/31837.htm)

## Backblaze

```
s3fs BUCKET PATH \
    -o url=https://s3.us-west-001.backblazeb2.com \
    -o nomixupload
```

* [endpoint instructions](https://secure.backblaze.com/b2_buckets.htm)
* [b2_fuse](https://github.com/sondree/b2_fuse)

## DreamObjects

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

* [more detailed instructions](https://github.com/s3fs-fuse/s3fs-fuse/wiki/Google-Cloud-Storage)
* [gcsfuse](https://github.com/GoogleCloudPlatform/gcsfuse/)

## Minio

```
s3fs BUCKET PATH \
    -o url=http://minio.server:9000/ \
    -o use_path_request_style
```

## S3Proxy

[S3Proxy](https://github.com/gaul/s3proxy) allows mounting non-S3 buckets, e.g., Microsoft Azure Blob.

```
s3fs BUCKET PATH \
    -o url=http://127.0.0.1:8081 \
    -o use_path_request_style
```

## Scaleway

```
s3fs BUCKET PATH \
    -o url=https://s3.nl-ams.scw.cloud
```

* [How to use Object Storage with s3fs](https://www.scaleway.com/en/docs/object-storage-with-s3fs/)

## Wasabi

```
s3fs BUCKET PATH \
    -o url=https://s3.wasabisys.com
```

* [Wasabi documentation](https://wasabi-support.zendesk.com/hc/en-us/articles/115001744651-How-do-I-use-S3FS-with-Wasabi-)

## Yandex Cloud
```
s3fs BUCKET PATH \
    -o url=https://storage.yandexcloud.net \
    -o use_path_request_style
```