<html>
<body>
<ol>
<li><strong>Trigger on push to the <code inline="">main</code> branch.</strong></li>
<li><strong>Build and push a Docker image to AWS ECR.</strong></li>
<li><strong>Securely store secrets in GitHub.</strong></li>
<li><strong>Add and run scripts within the workflow.</strong></li>
</ol>
<hr>
<h2>🔹 1. Automate GitHub Workflow - Push Docker Image to AWS ECR on Push to Main</h2>
<h3>Example <code inline="">deploy.yml</code> Workflow</h3>
<p>Create this file under <code inline="">.github/workflows/deploy.yml</code> in your repository.</p>
<pre><code class="language-yaml">name: Build and Push Docker Image to ECR

on:
  push:
    branches:
      - main  # Triggers on push to main branch

jobs:
  build-and-push:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Repository
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v3
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-central-1  # Change to your AWS region

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Tag, and Push Docker Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: your-ecr-repository-name
          IMAGE_TAG: latest
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
</code></pre>
<hr>
<h2>🔹 2. How to Securely Store Secrets in GitHub</h2>
<h3>Steps to Store Secrets</h3>
<ol>
<li>Go to your <strong>GitHub Repository</strong>.</li>
<li>Navigate to:
<ul>
<li><code inline="">Settings</code> → <code inline="">Secrets and Variables</code> → <code inline="">Actions</code>.</li>
</ul>
</li>
<li>Click on <code inline="">New repository secret</code>.</li>
<li>Add:
<ul>
<li><code inline="">AWS_ACCESS_KEY_ID</code> (from AWS IAM)</li>
<li><code inline="">AWS_SECRET_ACCESS_KEY</code> (from AWS IAM)</li>
<li>(Optional) Other secrets like database credentials, tokens, etc.</li>
</ul>
</li>
</ol>
<h3>Example Secrets</h3>

Secret Name | Description
-- | --
AWS_ACCESS_KEY_ID | Your AWS Access Key ID
AWS_SECRET_ACCESS_KEY | Your AWS Secret Access Key
OTHER_API_KEY | Any other API key or token you might need


<hr>
</body>
</html>