# Week 3 - 17.03.2025 ‐ 23.03.2025

## Week 5 - 17.03.2025 ‐ 23.03.2025 - Task list
| Task                                                           | Description                                                               | Notes                                    | Status | Start Date | Completion Date | Hours Needed |
|----------------------------------------------------------------|---------------------------------------------------------------------------|------------------------------------------|--------|------------|-----------------|--------------|
| Workflow pushing wordpress docker image into AWS ECR           | Implement a basic workflow for container image deployment                 | Validate successful push to AWS ECR      | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |
| Semantic Tagging of Docker Image                               | Implement a script that semantically tags ECR Image upon successful build | Modify Workflow and Create Helper Script | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |
| Using Docker Image in a ECS Task and make it accessible        | Making the WordPress Accessible over the internet (Publicly)              | ---                                      | 🛠️      | ---        | ---             | ---          |
| Implementing a Terraform file for test                         | Terraform for automatic setup of EC2 instance to test out capability      | This is a test                           | ❌      | ---        | ---             | ---          |
| Implementing Terraform file for automated setup Infrastructure | Setup automated infrastructure by utilizing Terraform, VPC, RDS etc.      | ---                                      | ❌      | ---        | ---             | ---          |

---

## Daily Log 17.03.2025
The daily activities of 17.03.2025

### Daily Log 17.03.2025 - Activity
| Task                                                           | Description                                                               | Notes                                    | Status | Start Date | Completion Date | Hours Needed |
|----------------------------------------------------------------|---------------------------------------------------------------------------|------------------------------------------|--------|------------|-----------------|--------------|
| Workflow pushing wordpress docker image into AWS ECR           | Implement a basic workflow for container image deployment                 | Validate successful push to AWS ECR      | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |
| Semantic Tagging of Docker Image                               | Implement a script that semantically tags ECR Image upon successful build | Modify Workflow and Create Helper Script | ✅      | 17.03.2025 | 17.03.2025      | 2 Hrs        |

### Daily Log 17.03.2025 - Summary
Today, I had significant catching up to do, as I was out sick for the entirety of last week.

I successfully completed and adjusted the workflow initially pushed to the repository in Week 3. This process was challenging, and I'll elaborate on the difficulties below.

After pushing the modified Docker image, I implemented a helper script that automatically manages semantic tagging based on specific Git commit messages:
```Text
[M] = Major: Updates from 1.0.0 → 2.0.0
[m] = Minor: Updates from 1.1.0 → 1.2.0
[p] = Patch: Updates from 1.1.1 → 1.1.2
```
Example:If the current Docker image version is 1.0.0 and I commit to the main branch with the message:
```Text
new release [M]
```
This triggers the workflow, building and pushing a new Docker image to ECR, updating the version to 2.0.0.
However, this implementation encountered a minor issue, which I'll detail further below.

### Daily Log 17.03.2025 - Daily Results
This is the workflow

```yaml
name: Build and Push WP Image to ECR with Semantic Tagging

on:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  build-and-push:
    runs-on: ubuntu-latest
    steps:

      - name: Checkout Repo
        uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - name: Determine Version Increment
        id: versioning
        run: |
          COMMIT_MSG=$(git log -1 --pretty=%B)
          if [[ "$COMMIT_MSG" =~ \[M\] ]]; then
            echo "increment=major" >> $GITHUB_OUTPUT
          elif [[ "$COMMIT_MSG" =~ \[m\] ]]; then
            echo "increment=minor" >> $GITHUB_OUTPUT
          elif [[ "$COMMIT_MSG" =~ \[p\] ]]; then
            echo "increment=patch" >> $GITHUB_OUTPUT
          else
            echo "No valid tag [M|m|p] found in commit message. Exiting."
            exit 1
          fi

      - name: Increment Git Version
        id: increment-version
        run: |
          chmod +x ./helper_script/git_update.sh
          NEW_VERSION=$(./helper_script/git_update.sh ${{ steps.versioning.outputs.increment }})
          echo "new_version=$NEW_VERSION" >> $GITHUB_OUTPUT

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-session-token: ${{ secrets.AWS_SESSION_TOKEN }}
          aws-region: us-east-1

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Tag, and Push Docker Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: m300/m300
          IMAGE_TAG: ${{ steps.increment-version.outputs.new_version }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -f .wp-build/Dockerfile .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG

      - name: Push Latest Tag
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: m300/m300
          IMAGE_TAG: ${{ steps.increment-version.outputs.new_version }}
        run: |
          docker tag $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPOSITORY:latest
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Commit Updated Version
        run: |
          git config --global user.name 'github-actions'
          git config --global user.email 'github-actions@github.com'
          git add VERSION
          git commit -m "Bump version to ${{ steps.increment-version.outputs.new_version }}"
          git push origin main
```

The helper script

```Bash
#!/bin/bash

VERSION_FILE="VERSION"
CURRENT_VERSION=$(cat $VERSION_FILE)

IFS='.' read -r MAJOR MINOR PATCH <<< "$CURRENT_VERSION"

case "$1" in
    major)
        MAJOR=$((MAJOR + 1))
        MINOR=0
        PATCH=0
        ;;
    minor)
        MINOR=$((MINOR + 1))
        PATCH=0
        ;;
    patch)
        PATCH=$((PATCH + 1))
        ;;
    *)
        echo "Usage: git_update.sh [major|minor|patch]"
        exit 1
        ;;
esac

NEW_VERSION="$MAJOR.$MINOR.$PATCH"
echo "$NEW_VERSION" > "$VERSION_FILE"
echo "$NEW_VERSION"
```

### Daily Log 17.03.2025 - Problems

### Daily Log 17.03.2025 - Used Resources

### Daily Log 17.03.2025 - Exercise