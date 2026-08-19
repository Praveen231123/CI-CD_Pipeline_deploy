# CI/CD Pipeline for Flask Application

This project uses **GitHub Actions** to automatically:

1. Run tests
2. Build a Docker image
3. Push the image to Amazon ECR
4. Deploy the application to Amazon EC2
5. Check the application health
6. Send success/failure email notifications

## Architecture

```text
Developer
   |
   v
GitHub Push
   |
   v
GitHub Actions
   |
   +--> Run Tests
   |
   +--> Build Docker Image
   |
   +--> Push Image to Amazon ECR
   |
   +--> Deploy to EC2 using SSH
   |
   +--> Health Check
   |
   +--> Email Notification
```

## Requirements

* GitHub repository
* AWS account
* Amazon ECR repository
* Amazon EC2 Ubuntu instance
* Docker installed on EC2
* AWS CLI installed on EC2
* GitHub Actions enabled
* SMTP/Gmail account for email notifications

## GitHub Secrets

Add these under:

**GitHub → Settings → Secrets and variables → Actions**

| Secret                  | Purpose                        |
| ----------------------- | ------------------------------ |
| `AWS_ACCESS_KEY_ID`     | AWS access key                 |
| `AWS_SECRET_ACCESS_KEY` | AWS secret key                 |
| `AWS_REGION`            | AWS region                     |
| `ECR_REPOSITORY`        | ECR repository name            |
| `EC2_HOST`              | EC2 public IP/DNS              |
| `EC2_USERNAME`          | EC2 username, usually `ubuntu` |
| `EC2_SSH_KEY`           | EC2 private SSH key            |
| `MAIL_SERVER`           | SMTP server                    |
| `MAIL_PORT`             | SMTP port                      |
| `MAIL_USERNAME`         | Sender email                   |
| `MAIL_PASSWORD`         | Email app password             |
| `NOTIFICATION_EMAIL`    | Email receiving notifications  |

## Deployment

The GitHub Actions workflow connects to EC2 using SSH.

On EC2, it:

```bash
docker pull <ECR_IMAGE>
docker stop flask-app || true
docker rm flask-app || true
docker run -d --name flask-app -p 5000:5000 <ECR_IMAGE>
```

## Health Check

After deployment, the pipeline checks:

```bash
curl -f http://127.0.0.1:5000/health
```

If the health check succeeds, the deployment is successful.

If it fails, the pipeline marks the deployment as failed and sends a failure notification.

## Manual Deployment

If the pipeline is unavailable:

### 1. Connect to EC2

```bash
ssh -i key.pem ubuntu@<EC2_PUBLIC_IP>
```

### 2. Login to ECR

```bash
aws ecr get-login-password --region <AWS_REGION> | \
docker login --username AWS --password-stdin \
<AWS_ACCOUNT_ID>.dkr.ecr.<AWS_REGION>.amazonaws.com
```

### 3. Pull the image

```bash
docker pull <ECR_IMAGE>
```

### 4. Start the application

```bash
docker stop flask-app || true
docker rm flask-app || true

docker run -d \
  --name flask-app \
  -p 5000:5000 \
  --restart always \
  <ECR_IMAGE>
```

### 5. Verify

```bash
curl -f http://127.0.0.1:5000/health
```

## Result

Every push to the `main` branch automatically goes through:

**Test → Build → ECR → Deploy → Health Check → Notification**
