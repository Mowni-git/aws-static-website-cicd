
# Automated Static Website Deployment using AWS S3 and GitHub Actions

## Project Overview
This project demonstrates automated deployment of a static website to Amazon S3 using GitHub Actions and AWS OpenID Connect (OIDC).

Whenever code is pushed to the main branch, GitHub Actions automatically authenticates with AWS and deploys the website to the S3 bucket.

## Technologies Used
- Amazon Web Services (AWS)
- Amazon S3
- AWS IAM
- GitHub
- GitHub Actions
- OpenID Connect (OIDC)
- HTML

## Architecture
Developer → GitHub Repository → GitHub Actions → AWS OIDC Authentication → IAM Role → Amazon S3 → Live Website

## Implementation
1. Created a static website using HTML.
2. Created an S3 bucket in AWS Mumbai region.
3. Enabled S3 static website hosting.
4. Configured public read access using an S3 bucket policy.
5. Created an IAM OIDC identity provider.
6. Created a dedicated IAM deployment role.
7. Configured GitHub Actions to authenticate using OIDC.
8. Automated website deployment to S3 whenever code is pushed to main.

## Security
- Used OIDC instead of storing long-lived AWS access keys.
- Restricted role assumption to the specific GitHub repository and main branch.
- Granted only the required S3 upload permission.

## Deployment Result
Successfully deployed the static website to Amazon S3 using a GitHub Actions CI/CD pipeline.

## Learning Outcomes
- AWS S3 static website hosting
- IAM roles and policies
- OIDC authentication
- GitHub Actions automation
- CI/CD pipeline implementation
