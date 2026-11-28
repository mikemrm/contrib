# renovate: datasource=docker packageName=ghcr.io/element-hq/synapse versioning=semver
ARG UPSTREAM_VERSION=v1.166.0

FROM ghcr.io/element-hq/synapse:${UPSTREAM_VERSION}

# renovate: datasource=pypi packageName=synapse-s3-storage-provider
ARG S3_STORAGE_PROVIDER_VERSION=1.7.0

# The provider's dependencies (boto3, humanize, tqdm) are added alongside
# Synapse's; psycopg2, PyYAML and Twisted are already installed and stay as-is.
RUN pip install --no-cache-dir "synapse-s3-storage-provider==${S3_STORAGE_PROVIDER_VERSION}" \
 && python -c "import s3_storage_provider" \
 && s3_media_upload --help > /dev/null
