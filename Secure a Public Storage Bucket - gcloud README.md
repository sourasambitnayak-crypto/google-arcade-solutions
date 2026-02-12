## Replace the bucket name -

```bash
gsutil iam ch -d allUsers:objectViewer gs://BUCKET_NAME
gsutil iam get gs://BUCKET_NAME
