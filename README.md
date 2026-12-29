# Task 03: Infrastructure as Code (IaC) Using Terraform

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker.

The objective was to provision and manage a local Docker container using Terraform instead of manually creating the container using Docker commands.

I used Terraform to download the Nginx Docker image, create a container, configure port mapping, verify the running container, check Terraform state, and destroy the infrastructure.

## Tools and Technologies Used

- Terraform – Infrastructure as Code tool.
- Docker – Containerization platform.
- Nginx – Web server running inside the container.
- VS Code – Code editor.
- Git and GitHub – Version control and project hosting.

## What I Learned

Through this task, I learned:

1. What Infrastructure as Code (IaC) means.
2. How Terraform manages infrastructure using configuration files.
3. How to configure and use a Terraform Docker provider.
4. How to create Docker images and containers using Terraform resources.
5. How to use Terraform commands such as init, plan, apply, destroy, and state list.
6. How to verify a running Docker container.
7. How to troubleshoot a port binding issue.

## Why Terraform?

Normally, we can create a Docker container manually using Docker CLI commands.

However, Terraform allows us to define infrastructure in a configuration file and manage it through commands.

Benefits:
- Infrastructure can be defined as code.
- Resources can be created consistently.
- Changes can be reviewed using Terraform plan.
- Infrastructure can be managed and destroyed easily.
- Configuration files can be stored in GitHub.

## How Terraform and Docker Work Together

Terraform does not directly create Docker containers by itself.

It uses a provider called the Docker provider to communicate with Docker.

The workflow is:

1. Terraform reads the main.tf configuration file.
2. The Docker provider connects Terraform to Docker.
3. Terraform checks the required resources.
4. Terraform downloads the Nginx image if needed.
5. Terraform creates the Docker container.
6. Docker runs the container.
7. Terraform maintains the resource information in its state file.

## Project Configuration

File: `main.tf`

```hcl
terraform {
  required_providers {
    docker = {
      source  = "kreuzwerker/docker"
      version = "~> 3.0"
    }
  }
}

provider "docker" {}

resource "docker_image" "nginx" {
  name         = "nginx:latest"
  keep_locally = true
}

resource "docker_container" "nginx_container" {
  name  = "terraform-nginx"
  image = docker_image.nginx.image_id

  ports {
    internal = 80
    external = 8081
  }
}
```

## Explanation of the Configuration

### 1. Terraform Block

The Terraform block specifies the required Docker provider and its version.

### 2. Provider Block

```hcl
provider "docker" {}
```

This tells Terraform to use the Docker provider to communicate with the local Docker environment.

### 3. Docker Image Resource

```hcl
resource "docker_image" "nginx"
```

This resource downloads and manages the Nginx Docker image.

- `name`: Specifies the Nginx image.
- `keep_locally = true`: Keeps the image on the local machine even after destroying the container.

### 4. Docker Container Resource

```hcl
resource "docker_container" "nginx_container"
```

This resource creates a Docker container named `terraform-nginx`.

- `name`: Container name.
- `image`: Uses the Nginx image downloaded by Terraform.
- `internal = 80`: Nginx listens on port 80 inside the container.
- `external = 8081`: The container is accessible through port 8081 on the host machine.

Therefore, the application can be accessed using:

`http://localhost:8081`

## Execution Steps

### Step 1: Check Installed Tools

```cmd
terraform -version
docker --version
```

Verified that Terraform and Docker were installed.

### Step 2: Initialize Terraform

```cmd
terraform init
```

This initializes the Terraform working directory and downloads the required Docker provider.

### Step 3: Check the Execution Plan

```cmd
terraform plan
```

This shows what Terraform plans to create or change before applying the configuration.

### Step 4: Create Infrastructure

```cmd
terraform apply
```

Terraform creates the Nginx Docker image and container based on the configuration.

Type `yes` when prompted for confirmation.

### Step 5: Verify the Docker Container

```cmd
docker ps
```

This command displays running containers.

Verified that the `terraform-nginx` container was running and port mapping was configured as:

`8081 -> 80`

### Step 6: Verify Docker Images

```cmd
docker images
```

This command displays the Docker images available locally.

Verified that the Nginx image was downloaded.

### Step 7: Access Nginx

Opened the following URL in the browser:

`http://localhost:8081`

Verified that the Nginx welcome page was displayed.

### Step 8: Check Terraform State

```cmd
terraform state list
```

This command displays the resources managed by Terraform.

Expected resources:

- `docker_container.nginx_container`
- `docker_image.nginx`

The state file helps Terraform track the infrastructure it manages.

### Step 9: Destroy Infrastructure

```cmd
terraform destroy
```

Type `yes` when prompted.

This removes the Terraform-managed Docker container and associated managed infrastructure.

Because `keep_locally = true` was configured, the Nginx image remains available locally.

## Issue Faced and Solution

### Issue: Port 8080 Was Not Available

During the initial Terraform apply, Docker returned a port binding error because port 8080 was not available for the container.

### Solution

Changed the external port in the `main.tf` configuration from 8080 to 8081.

```hcl
ports {
  internal = 80
  external = 8081
}
```

After making this change, Terraform successfully created the container.

## Final Outcome

Successfully provisioned a local Nginx Docker container using Terraform.

Verified the running container using Docker commands, accessed the Nginx welcome page through the browser, inspected Terraform state, and destroyed the infrastructure.

This task provided practical experience with Infrastructure as Code and Terraform-based Docker resource management.
