## Contents

The upstream [Synapse](https://github.com/element-hq/synapse) image with
[synapse-s3-storage-provider](https://github.com/matrix-org/synapse-s3-storage-provider)
installed. Nothing else changes, so it's a drop-in replacement for
`ghcr.io/element-hq/synapse` at the same version.

## Usage

Add the provider to `homeserver.yaml`:

```yaml
media_storage_providers:
  - module: s3_storage_provider.S3StorageProviderBackend
    store_local: true
    store_remote: true
    store_synchronous: true
    config:
      bucket: synapse-media
      endpoint_url: https://s3.example.com  # omit for AWS
      # Or set AWS_ACCESS_KEY_ID / AWS_SECRET_ACCESS_KEY in the environment.
      access_key_id: ...
      secret_access_key: ...
```

Synapse still writes media to `media_store_path` first and treats it as a
cache. `s3_media_upload` (also in the image; Postgres only) uploads existing
media and removes local files that haven't been accessed recently:

```shell
docker run --rm -v synapse-data:/data -w /data/s3-upload \
  -e AWS_ACCESS_KEY_ID -e AWS_SECRET_ACCESS_KEY \
  --entrypoint sh ${IMAGE} -c '
    s3_media_upload update /data/media_store 30d
    s3_media_upload upload /data/media_store synapse-media --delete --endpoint-url https://s3.example.com'
```
