# TerraformReactjsInS3

Terraform that provisions static hosting for a React app on AWS, plus a sample React app (`website/`) to deploy.

## What it creates

- S3 buckets: one for the site, one that redirects `www.<domain>`, and one for access logs
- CloudFront distribution in front of the site bucket (origin access identity, HTTPS redirect, `index.html` as root object)
- ACM certificate validated through DNS
- Route 53 records for the domain and `www`
- A `null_resource` that runs `aws s3 sync ../website/build/ s3://<domain>` after the build

## Stack

Terraform (AWS provider), AWS S3, CloudFront, ACM, Route 53, React (create-react-app).

## Usage

Prerequisites: Terraform, AWS CLI with credentials, Node.js, and an existing Route 53 hosted zone for your domain.

```bash
# 1. Build the site
cd website
yarn install && yarn build      # or: npm install && npm run build

# 2. Provision and publish
cd ../terraform
terraform init
terraform apply -var domain=example.com -var region=us-east-2
```

`terraform/variables.tf` holds the `region` and `domain` variables; override the defaults for your own domain.

## Structure

```
terraform/   S3, CloudFront, ACM, Route 53 definitions and the bucket policy template
website/     React app (create-react-app) that gets built and synced to S3
```

Terraform state is not tracked in this repository (see `.gitignore`).
