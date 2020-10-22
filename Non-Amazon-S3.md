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

## IBM Cloud Object Store

TODO: add endpoint

To use IBM IAM Authentication, use the `-o ibm_iam_auth` option, and specify the Service Instance ID and API Key in your credentials file:

```
echo SERVICEINSTANCEID:APIKEY > /path/to/passwd
```

The Service Instance ID is only required when using the `-o create_bucket` option.

## Minio

```
s3fs BUCKET PATH \
    -o url=http://minio.server:9000/ \
    -o use_path_request_style
```

## Oracle Cloud Object Storage
```
# echo  "$AWSACCESSKEYID:$AWSSECRETACCESSKEY" > /root/.passwd-s3fs
# s3fs docker-shared-bucket /mnt -o url=https://[tenant-id].compat.objectstorage.[region-id].oraclecloud.com/ -o nomultipart -o use_path_request_style
# cat /etc/fstab
docker-shared-bucket /object-storage fuse.s3fs _netdev,allow_other,use_path_request_style,url=https://[tenant-id].compat.objectstorage.[region-id].oraclecloud.com/ 0 0
```
For details on how to get tenant-id, region-id and AWSACCESSKEYID/AWSSECRETACCESSKEY values please follow this post [Using Oracle Cloud Object Storage as Docker Volume](https://marcelo-ochoa.medium.com/using-oracle-cloud-object-storage-as-docker-volume-3ec7882f51b7).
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

* [Scaleway documentation](https://www.scaleway.com/en/docs/object-storage-with-s3fs/)

## Tencent Cloud Object Store

```
s3fs BUCKET PATH \
    -o url=https://cos.ap-shanghai.myqcloud.com
```

* [endpoints](https://cloud.tencent.com/document/product/436/6224)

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

