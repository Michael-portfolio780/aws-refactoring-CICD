# Drupal CI/CD

This repository contains a Drupal 11 application and a GitLab CI/CD pipeline in
`.gitlab-ci.yml`. The pipeline verifies the repository, scans for secrets and
code issues, validates and installs Composer dependencies, builds a ZIP
deployment artifact, uploads it to S3, and deploys it directly to AWS Elastic
Beanstalk.

## GitLab runner

Use a Linux GitLab Runner with the **Shell executor**; 
The Drupal application is packaged as a ZIP file
Install these command-line tools on the runner host and make them available on
the runner user's `PATH`:

- Gitleaks
- Semgrep
- Composer 2 and a compatible PHP CLI with the ZipArchive extension
- AWS CLI v2
- Standard shell utilities including `find` and `grep`

## CI/CD variables

Configure these variables under **Settings > CI/CD > Variables**:

| Variable | Purpose |
| --- | --- |
| `AWS_DEFAULT_REGION` | AWS region containing the S3 bucket and Elastic Beanstalk environment |
| `AWS_ACCESS_KEY_ID` | AWS access key for the deployment identity |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key for the deployment identity |
| `EB_APPLICATION_NAME` | Elastic Beanstalk application name |
| `EB_ENVIRONMENT_NAME` | Elastic Beanstalk environment to update |

If using temporary AWS credentials, also configure `AWS_SESSION_TOKEN`. Protect
and mask credentials according to your GitLab security policy. The AWS identity
needs permission to upload artifacts to S3 and create application versions and
update the specified Elastic Beanstalk environment.

The S3 bucket defaults to `aws-s3-lift-and-shift-120`. Override `S3_BUCKET` in
GitLab CI/CD variables to use a different bucket.

## Deployment

After Composer validation, audit, and installation, the pipeline packages
Drupal as `artifacts/drupal-<pipeline-iid>.zip`. It uploads both the
pipeline-specific ZIP and `drupal-latest.zip` to the bucket's `artifacts/`
prefix, creates an Elastic Beanstalk application version from the
pipeline-specific ZIP, updates the configured environment, and waits for the
environment update to complete.
