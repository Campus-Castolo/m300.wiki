# Week 3 - 03.03.2025 ‐ 09.03.2025

## Week 3 - 03.03.2025 ‐ 09.03.2025 - Task list

| Task                                                              | Description                                                                              | Notes                                                                                         | Status | Start Date | Completion Date | Hours Needed |
|-------------------------------------------------------------------|------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|--------|------------|-----------------|--------------|
| Setup VPC in AWS                                                  | Create a Virtual Private Cloud for project infrastructure                                | Define subnets                                                                                | ✅      | 26.02.2025 | ---             | ---          |
| Research workflow integration                                     | research automation and CI/CD workflows                | no notes | ✅      | 26.02.2025 | 04.03.2025             |  3 hrs  |
| Research Terraform GitHub → ECR                                   | Explore Terraform configurations for automating ECR setup | no notes    | ✅      | 26.02.2025 | 04.03.2025             | 2 hrs        |
| Make custom WordPress Dockerfile                                  | Create custom WordPress Dockerfile, for push to ECR                                      | Create Dockerfile with additional funciton like setup script for automatic startup of plugins | ✅      | 05.03.2025 | 06.03.2025      | 5 hrs        |
| Recap docker                                                      | revise basics of docker-compose and dockerfile                                           | Play around with test wordpress docker compose                                                | ✅      | 05.03.2025 | 05.03.2025      | 2 hrs        |
| Demo workflow pushing simple Hello World image into AWS ECR       | Implement a basic workflow for container image deployment                                | Validate successful push to AWS ECR                                                           | ❌      | ---        | ---             | ---          |
| Demo "Hello World Image" to ECS task accessible via public subnet | Deploy and test a containerized app on ECS                                               | Ensure public accessibility                                                                   | ❌      | ---        | ---             | ---          |

---

## Daily Log 03.03.2025
The daily activities of monday 03.03.2025

### Daily Log 03.03.2025 - Activity

| Task                                                              | Description                                               | Notes                                            | Status | Start Date | Completion Date | Hours Needed |
|-------------------------------------------------------------------|-----------------------------------------------------------|--------------------------------------------------|--------|------------|-----------------|--------------|
| Setup VPC in AWS                                                  | Create a Virtual Private Cloud for project infrastructure | Define subnets  | ✅      | 26.02.2025 | 03.03.2025      | 0.5 hrs      |
| Research workflow integration                                     | research automation and CI/CD workflows                | Identify best practices for seamless integration | 💡      | 26.02.2025 | ---             |  ---  |
| Research Terraform GitHub → ECR                                   | Explore Terraform configurations for automating ECR setup | Understand security and IAM role requirements    | 💡      | 26.02.2025 | ---             |   ---      |

### Daily Log 03.03.2025 - Summary
Created a VPC today with the following specifications:
- Name: m300
- IPv4 CIDR block: 10.0.0.0/16
- Nr. of availibility zones: 2
  - availability zone 1: us-east 1a
  - availability zone 2: us-east 1b
- Nr. of private subnets per avaiability zone: 1
- Nr. of public subnets per availability zone: 1
- NAT-Gateway: 0
- VPC endpoints: 1 S3 Gateway
- DNS Options: Enabled DNS Hostnames, Enabled DNS Resolution

### Daily Log 03.03.2025 - Daily Results
![image](https://github.com/user-attachments/assets/f46cc4a8-84a5-4b6e-82c9-0a81c6c03ff6)
![image](https://github.com/user-attachments/assets/06db6892-fdc4-4a3a-923b-5780c3dd5f05)

### Daily Log 03.03.2025 - Problems
No problems occured simply less time as assumed as well I was a bit distracted today, so doing work was very difficult

### Daily Log 03.03.2025 - Used Resources
None needed

### Daily Log 03.03.2025 - Exercise
Create VPC

---

## Daily Log 04.03.2025
### Daily Log 04.03.2025 - Activity

| Task                                                              | Description                                               | Notes                                            | Status | Start Date | Completion Date | Hours Needed |
|-------------------------------------------------------------------|-----------------------------------------------------------|--------------------------------------------------|--------|------------|-----------------|--------------|
| Research workflow integration                                     | research automation and CI/CD workflows                | no notes | ✅      | 26.02.2025 | 04.03.2025             |  3 hrs  |
| Research Terraform GitHub → ECR                                   | Explore Terraform configurations for automating ECR setup | no notes    | ✅      | 26.02.2025 | 04.03.2025             | 2 hrs        |

### Daily Log 04.03.2025 - Summary
Today I have spent the bulk of my time researching how to even use Terraform, for me its difficult since its my first time using or even encountering Terraform so I watched alot of videos on Terraform learning — What is Terraform, what is it used for and how does it work in conjuction with AWS.
Also did research into GitHub Workflows and experimenting with creating a few workflows these workflows are displayed are documented on the WikiPage.

### Daily Log 04.03.2025 - Daily Results
- [📃Terraform Documentation | m300 Wiki](https://github.com/Campus-Castolo/m300/wiki/Terraform)
- [📃GitHub Actions Workflow Documentation | m300 Wiki](https://github.com/Campus-Castolo/m300/wiki/GitHub-Actions-%7C-Workflow)

### Daily Log 04.03.2025 - Problems

### Daily Log 04.03.2025 - Used Resources
- [Amazon AWS guide using Terraform with GitHub Actions](https://docs.aws.amazon.com/prescriptive-guidance/latest/patterns/build-and-push-docker-images-to-amazon-ecr-using-github-actions-and-terraform.html#:~:text=This%20pattern%20explains%20how%20you%20can%20create%20reusable,your%20Dockerfiles%20by%20using%20Terraform%20and%20GitHub%20Actions.)

### Daily Log 04.03.2025 - Exercise
Try out a GitHub Workflow of publishing a HTML-site onto GitHub pages, this is however independent of the Workflows documented.

---

## Daily Log 05.03.2025
### Daily Log 05.03.2025 - Activity

| Task                                                              | Description                                               | Notes                                            | Status | Start Date | Completion Date | Hours Needed |
|-------------------------------------------------------------------|-----------------------------------------------------------|--------------------------------------------------|--------|------------|-----------------|--------------|
| Recap docker                                                      | revise basics of docker-compose and dockerfile                                           | Play around with test wordpress docker compose                                                | ✅      | 05.03.2025 | 05.03.2025      | 2 hrs        |
| Create Dockerfile with additional funciton like setup script for automatic startup of plugins | 🛠️      | 05.03.2025 | ---             | ---        |
| Recap docker                                                      | revise basics of docker-compose and dockerfile     

### Daily Log 05.03.2025 - Summary
I have played around a bit with docker compose, by trying setup a Wordpress standalone without a DB to simulate how it would be in the Cloud environment since the WordPress container would be standalone and then after be connected to the Amazon Relational Database Service.
I did work flawlessly so I also tried out docker swarm since I wanted to use secrets within the docker compose.
> note: docker secrets are only available for use when using a stack, this simply means using docker swarm technology

To create a docker secrets execute the following command:
```bash
echo "SECRET VALUE" | docker secret create DOCKER_SECRET_NAME
```

then to use this in a `docker-compose.yaml` you have to implement it the following way:
```yaml
version: '3.1'

services:
  wordpress:
    image: wordpress:latest
    volumes:
      - wp_data:/var/www/html
    ports:
      - 8080:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER_FILE=/run/secrets/wp_db_user
      - WORDPRESS_DB_PASSWORD_FILE=/run/secrets/wp_db_password
      - WORDPRESS_DB_NAME_FILE=/run/secrets/wp_db_name
    secrets:
      - wp_db_user
      - wp_db_password
      - wp_db_name

volumes:
  wp_data:

secrets:
  wp_db_user:
    external: true
  wp_db_password:
    external: true
  wp_db_name:
    external: true
```
> this is a example wordpress docker-compose minus the db service part

### Daily Log 05.03.2025 - Daily Results
- [📃 Docker Compose example](https://github.com/Campus-Castolo/m300/wiki/Docker%E2%80%90Compose)

### Daily Log 05.03.2025 - Problems
No problems occured

### Daily Log 05.03.2025 - Used Resources
- [Docker Compose Guide | Docker Hub](https://docs.docker.com/compose/intro/compose-application-model/)

### Daily Log 05.03.2025 - Exercise
![image](https://github.com/user-attachments/assets/a8795973-4084-4e9b-b994-291fd4de87a8)
```bash
docker compose -f docker-compose-wordpress.yaml up
```

```yaml
services:
  wordpress:
    image: wordpress:latest
    volumes:
      - wp_data:/var/www/html
    ports:
      - 8080:80
    restart: always
    environment:
      - WORDPRESS_DB_HOST=db
      - WORDPRESS_DB_USER=wpuser
      - WORDPRESS_DB_PASSWORD=genericaahpassword
      - WORDPRESS_DB_NAME=wp
volumes:
  wp_data:
```

---

## Weekly Summary [dd.mm.yyyy - dd.mm.yyyy]

### Weekly Summary [dd.mm.yyyy - dd.mm.yyyy] - Activity
### Weekly Summary [dd.mm.yyyy - dd.mm.yyyy] - Weekly Results
### Weekly Summary [dd.mm.yyyy - dd.mm.yyyy] - Problems
### Weekly Summary [dd.mm.yyyy - dd.mm.yyyy] - Open Questions

---

###### last revised on [dd.mm.yyyy]







