# Project Documentation

## Project Ideas
Out of all my project ideas, I choose project idea number 1 because:
The Project, while not being the most interesting of all, is the one that is most feasable in AWS learner lab. Also it is a good starting point and encompasses all of the Advanced points highlighted in the [competencymatrix](https://gitlab.com/ch-tbz-it/Stud/m300/m300-bivo2021/-/blob/main/Kompetenzmatrix.md)

### [Project Idea - EKS/ECS](https://github.com/Campus-Castolo/m300/wiki/Project-Idea-%E2%80%90-EKS-ECS)
### [Project Idea - Multi Cloud](https://github.com/Campus-Castolo/m300/wiki/Project-Idea-%E2%80%90-Multi-Cloud)
### [Project Idea - Hybrid Architecture](https://github.com/Campus-Castolo/m300/wiki/Project-Idea-%E2%80%90-Hybrid-Architecture)

## Project Conceptulisation
The concept of the project is pretty easy and simple to understand. A GitHub action workflow is implemented, that will trigger on `push` to `main` branch. This GitHub action workflow will then begin building and semantically tag, based on git tag, a docker image and push it to Amazon Web Services Elastic Container Repository (AWS ECR). Then the cloud infrastructure will get provisioned by deploying Terraform on the AWS tenant.

### [Project Conceptulisation - AWS ECR]()

## Cloud Provider
The Chosen cloud provider is AWS, because it was simple, since AWS is already generously provided by the school. See more down below what made this choice definitive.

### [Cloud Provider - Choice](https://github.com/Campus-Castolo/m300/wiki/Cloud-Provider-%E2%80%90-Choice)