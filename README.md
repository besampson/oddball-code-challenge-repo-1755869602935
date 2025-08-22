# oddball-code-challenge-repo-1755869602935

# Coding Challenge

## Problem Description
As a DevOps Engineer at Oddball, you will be responsible for automating the deployment of applications to AWS using CI/CD pipelines. Your task is to create a simple CI/CD pipeline that automates the deployment of a sample application to AWS ECS using GitHub Actions. The application is a simple web service that responds with "Hello, World!" when accessed.

## Requirements
1. **GitHub Actions CI/CD Pipeline**:
   - Create a `.github/workflows/deploy.yml` file that defines a CI/CD pipeline.
   - The pipeline should:
     - Build a Docker image of the application.
     - Push the Docker image to AWS ECR (Elastic Container Registry).
     - Deploy the Docker image to AWS ECS (Elastic Container Service).
   
2. **Infrastructure as Code**:
   - Use Terraform to define the necessary resources:
     - An ECS Cluster.
     - An ECS Task Definition.
     - An ECR Repository.
   - Create a `main.tf` file with the Terraform configuration.

3. **Ansible Playbook**:
   - Write an Ansible playbook to configure the environment. This should include tasks for installing necessary software on the EC2 instances if needed.

4. **Documentation**:
   - Include a `README.md` file that explains how to set up the environment, deploy the application, and any other relevant information.

## Technical Specifications
- The application should be a simple Node.js or Python web service that responds with "Hello, World!".
- Use Docker to containerize the application.
- Ensure that the CI/CD pipeline includes necessary steps for testing and validation.
- Ensure all Terraform scripts follow best practices and include comments for clarity.
- The Ansible playbook should be idempotent and include error handling.

## Evaluation Criteria
- **Functionality**: Does the CI/CD pipeline successfully build, test, and deploy the application?
- **Code Quality**: Is the code well-organized, readable, and follows best practices?
- **Documentation**: Is the documentation clear and comprehensive?
- **Use of Tools**: Demonstrates effective use of GitHub Actions, Terraform, and Ansible.
- **Security Considerations**: Are security best practices considered in the deployment process?

## Submission Instructions
1. Fork the provided starter code repository from GitHub.
2. Implement the required features as outlined in the requirements section.
3. Test the pipeline to ensure it works as intended.
4. Submit a pull request to the original repository with your implementation.
5. Include any additional notes or instructions in your pull request description.

## Starter Code Files

### 1. `Dockerfile`
```dockerfile
# Use the official Node.js image.
FROM node:14

# Set the working directory.
WORKDIR /usr/src/app

# Copy package.json and install dependencies.
COPY package*.json ./
RUN npm install

# Copy the rest of the application code.
COPY . .

# Expose the application port.
EXPOSE 8080

# Start the application.
CMD ["node", "index.js"]
```

### 2. `index.js`
```javascript
const http = require('http');

const hostname = '0.0.0.0';
const port = 8080;

const server = http.createServer((req, res) => {
    res.statusCode = 200;
    res.setHeader('Content-Type', 'text/plain');
    res.end('Hello, World!\n');
});

server.listen(port, hostname, () => {
    console.log(`Server running at http://${hostname}:${port}/`);
});
```

### 3. `main.tf`
```hcl
provider "aws" {
  region = "us-west-2"
}

resource "aws_ecr_repository" "my_ecr" {
  name = "my-app"
}

resource "aws_ecs_cluster" "my_cluster" {
  name = "my-cluster"
}

resource "aws_ecs_task_definition" "my_task" {
  family                   = "my-task"
  network_mode            = "awsvpc"
  requires_compatibilities = ["FARGATE"]
  execution_role_arn      = "arn:aws:iam::123456789012:role/ecsTaskExecutionRole"

  container_definitions = jsonencode([{
    name      = "my-app"
    image     = "${aws_ecr_repository.my_ecr.repository_url}:latest"
    cpu       = 256
    memory    = 512
    essential = true
    portMappings = [{
      containerPort = 8080
      hostPort      = 8080
      protocol      = "tcp"
    }]
  }])
}
```

### 4. `deploy.yml`
```yaml
name: CI/CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - name: Check out code
      uses: actions/checkout@v2

    - name: Log in to Amazon ECR
      run: |
        aws ecr get-login-password --region ${{ secrets.AWS_REGION }} | docker login --username AWS --password-stdin ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.${{ secrets.AWS_REGION }}.amazonaws.com

    - name: Build Docker image
      run: docker build -t my-app .

    - name: Tag Docker image
      run: docker tag my-app:latest ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.${{ secrets.AWS_REGION }}.amazonaws.com/my-app:latest

    - name: Push Docker image
      run: docker push ${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.${{ secrets.AWS_REGION }}.amazonaws.com/my-app:latest

    - name: Deploy to ECS
      run: |
        # Add deployment command here
``` 

### Important Notes
- This coding challenge is designed to test your skills in CI/CD, infrastructure as code, and configuration management.
- As you work through the challenge, be on the lookout for bugs in the starter code files that may prevent successful execution.