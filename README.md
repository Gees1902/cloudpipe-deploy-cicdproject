# CloudPipe DevOps

CloudPipe automates static website deployments from GitHub to Amazon S3. A push to `main` triggers GitHub Actions to validate the site files, obtain temporary AWS credentials through OpenID Connect (OIDC), sync the files to S3, and verify what the live website serves.

[![Deploy Website](https://github.com/Gees1902/cloudpipe-deploy-cicdproject/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/Gees1902/cloudpipe-deploy-cicdproject/actions/workflows/deploy.yml)

## 1. The Architecture

```mermaid
flowchart LR
    Repo["GitHub repository"] -->|Push to main| Runner["GitHub Actions"]
    Runner -->|OIDC role assumption| STS["AWS STS"]
    STS -->|Temporary credentials| Runner
    Runner -->|Sync website files| S3["Amazon S3 website bucket"]
    S3 -->|Serve website files| Visitors["Website visitors"]
    Runner -->|Verify live responses| S3
```

CloudFormation provisions the S3 website bucket, its public-read bucket policy, and an IAM deployment role. The role trusts the GitHub OIDC provider, restricts access using the exact subject claim for this repository's `main` branch, and limits S3 permissions solely to the deployment bucket.

## 2. The Problem

CloudPipe's developers manually copied website changes from GitHub to a production server. A routine update could take 15–20 minutes. In the project scenario, a missed JavaScript upload broke a contact form for several hours. I built a repeatable deployment pipeline so site files move together from a versioned commit and the team can see where a deployment fails.

## 3. What I Built

1. GitHub Actions checks out the commit and checks that the HTML, CSS, and JavaScript files exist and contain content. It also checks JavaScript syntax.
2. The workflow checks its configuration, then exchanges a GitHub OIDC token for temporary AWS credentials.
3. The runner syncs `website/` to the dedicated S3 bucket. The `--delete` option removes objects that are no longer in the source directory.
4. The workflow fetches the live page, stylesheet, and script and compares each response with the corresponding file in the deployed commit.
5. GitHub Actions records the result and step logs. If a Slack webhook is configured, a failed run sends a message with a link to the logs.

The workflow also supports a manual run from the Actions tab on `main`.

### Repository layout

| Path | Purpose |
|---|---|
| `website/index.html` | Static page |
| `website/css/styles.css` | Page styles |
| `website/js/app.js` | Browser script that updates the page status |
| `.github/workflows/deploy.yml` | Validation, AWS authentication, sync, verification, and failure notification |
| `infrastructure/template.yaml` | CloudFormation template for the website bucket, bucket policy, and deployment role |

## 4. Decisions Made

| Decision | Why I made it |
|---|---|
| Trigger deployments on pushes to `main` | A versioned commit gives the team a clear record of what triggered the deployment. The manual trigger lets the team retry after a configuration fix without making a new commit. |
| Use GitHub OIDC and a bucket-scoped IAM role | GitHub Actions gets temporary AWS credentials, and the role trusts the exact subject for this repository's deployment branch. |
| Provision AWS resources with CloudFormation | The bucket, public-read policy, and deployment role are defined together and can be reviewed in Git. |
| Use direct S3 website hosting for this lab | The project serves a small static site and demonstrates the deployment pipeline with minimal infrastructure. The endpoint uses public HTTP. |
| Verify live file contents after sync | Comparing the live HTML, CSS, and JavaScript with the deployed commit helps catch incomplete uploads and incorrect website settings. |

## 5. What Broke and What I Fixed During the Build

| Symptom | Cause and fix |
|---|---|
| CloudFormation reported an unsupported template structure | The validation command had been pasted into the template file. I saved the CloudFormation YAML in `template.yaml` and ran the command in PowerShell. |
| The workflow could not load AWS credentials | The repository variable was saved as `AWS_DEPLOY_ROLE_AR`. Renaming it to `AWS_DEPLOY_ROLE_ARN` let the workflow read the role ARN. |
| AWS denied `sts:AssumeRoleWithWebIdentity` | The token's subject included the GitHub owner and repository IDs, while the trust policy expected a subject without them. I inspected only the issuer, audience, and subject in the workflow logs, then updated CloudFormation to trust the exact subject on `main`. |
| S3 rejected the bucket name | `S3_BUCKET` contained trailing spaces. I replaced the value with the exact bucket name. |
| The live check reported a malformed URL | I replaced `SITE_URL` with the plain-text S3 website endpoint from the stack outputs. |

## 6. Results and Limitations

- The first successful manual deployment, **run #10**, completed in **18 seconds**. The original 15–20 minute figure was the scenario's manual baseline.
- A separate push to `main` verified automatic deployment and the updated live page. Run #11 completed in 17 seconds.
- This lab uses S3's public HTTP website endpoint. The bucket is intended for public static assets only.
- S3 sync updates objects individually. An interrupted upload can leave a partial deployment. To recover a previous site version, revert the website commit, push the revert to `main`, and verify the resulting workflow run and live site.

## 7. Implementation Proof and Screenshots

| Evidence | What it demonstrates |
|---|---|
| CloudFormation CLI output | The template validated and AWS successfully created or updated the `cloudpipe-deploy` stack. |
| GitHub Actions run #10 | The first successful manual deployment completed in 18 seconds. |
| Successful run triggered by a push to `main` | GitHub Actions deployed automatically after a commit. |
| Updated page on the S3 website endpoint | The change reached the live site and the browser ran the JavaScript. |

[View CloudPipe deployment runs](https://github.com/Gees1902/cloudpipe-deploy-cicdproject/actions/workflows/deploy.yml)

![CloudPipe run #11 succeeded in 17 seconds after a push to main](github-actions-success.webp)

![AWS CLI output confirming successful deployment of the CloudPipe CloudFormation stack](cloudformation-stack.webp)

The AWS CLI validated the template and reported that the `cloudpipe-deploy` stack was successfully created or updated.

![CloudPipe website running on Amazon S3 with JavaScript loaded](live-website.webp)

The live site uses the Amazon S3 static website endpoint over HTTP. The status message confirms that the deployed JavaScript ran in the browser.

## 8. How to Reproduce It

1. Clone the repository and open it in VS Code. Open `website/index.html` in a browser to test the site locally. A working script changes the page status to **Website script loaded.**
2. In the AWS account that will host the site, create or reuse the IAM OIDC provider for `https://token.actions.githubusercontent.com` with the audience `sts.amazonaws.com`.
3. Review the OIDC subject in the template before deploying. The owner and repository IDs are specific to this repository. If you fork the project, use the exact subject GitHub issues for your repository and deployment branch.
4. From the repository root, validate and deploy the CloudFormation stack. These examples use the AWS CLI profile `gloria` and region `us-east-1`. Use your own profile when reproducing the project.

```powershell
aws cloudformation validate-template --template-body file://infrastructure/template.yaml --profile gloria --region us-east-1

aws cloudformation deploy --template-file infrastructure/template.yaml --stack-name cloudpipe-deploy --capabilities CAPABILITY_IAM --parameter-overrides GitHubOwner=Gees1902 GitHubRepository=cloudpipe-deploy-cicdproject --profile gloria --region us-east-1

aws cloudformation describe-stacks --stack-name cloudpipe-deploy --query "Stacks[0].Outputs[].[OutputKey,OutputValue]" --output table --profile gloria --region us-east-1
```

5. In GitHub, open **Settings → Secrets and variables → Actions → Variables**. Add these repository variables.

| Repository variable | Value |
|---|---|
| `AWS_REGION` | `us-east-1`, or the region where you deployed the stack |
| `AWS_DEPLOY_ROLE_ARN` | CloudFormation output `DeployRoleArn` |
| `S3_BUCKET` | CloudFormation output `BucketName`. Use the bare bucket name. |
| `SITE_URL` | CloudFormation output `WebsiteUrl`. Include `http://`. |

   Paste the values as plain text without surrounding whitespace. To enable Slack failure alerts, add `SLACK_WEBHOOK_URL` under **Secrets**.

6. Push a website change to `main` and open **Actions → Deploy Website**. Confirm that AWS authentication, S3 sync, and live verification pass. Open the website URL and confirm the browser runs the script and displays the expected change.


### Author: Gloria Page Cloud Security Engineer
### https://www.linkedin.com/in/gloriapage-cloudsec/
### https://github.com/Gees1902
### https://gloriapage.com/
