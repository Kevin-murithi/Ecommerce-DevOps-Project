# MERN Ecommerce Application

A full-stack e-commerce application built with the MERN stack (MongoDB, Express.js, React, and Node.js).

## Overview

The application provides two main user functionalities:

- **Buyers:** Register, browse products, and interact with items across different categories.
- **Administrators:** Manage marketplace products and customer accounts.

The application is currently under development, with additional features and DevOps improvements planned.

## Technology Stack

- **Frontend:** React.js
- **Backend:** Node.js and Express.js
- **Database:** MongoDB
- **ODM:** Mongoose
- **Containerization:** Docker
- **CI/CD:** GitHub Actions
- **Container Registry:** Amazon Elastic Container Registry (ECR)

## Project Structure

```text
mern-ecommerce/
├── client/                 # React frontend
├── server/                 # Express backend
│   ├── config/
│   ├── controllers/
│   ├── middlewares/
│   ├── models/
│   ├── routes/
│   ├── server.js
│   └── .env
├── .github/
│   └── workflows/          # GitHub Actions workflows
├── README.md
└── LICENSE
```

## Local Development Setup

### Prerequisites

- Node.js and npm
- MongoDB database
- Git

### 1. Clone the repository

```bash
git clone <repository-url>
cd mern-ecommerce
```

### 2. Configure the backend

Create a `.env` file inside the `server` directory:

```env
NODE_ENV=development
PORT=5000
MONGO_URI=<your-mongodb-connection-string>
```

Use your own MongoDB connection string. Never commit your `.env` file or expose database credentials.

### 3. Install dependencies

Install frontend dependencies:

```bash
cd client
npm install
```

Install backend dependencies:

```bash
cd ../server
npm install
```

### 4. Run the application

Start the backend:

```bash
cd server
npm run dev
```

Start the frontend in a separate terminal:

```bash
cd client
npm start
```

The frontend and backend will run independently during local development.

## DevOps Implementation

This project is also being used to implement and understand a containerized CI/CD workflow, with the goal of preparing the application for deployment on AWS.

### 1. Continuous Integration (GitHub Actions)

GitHub Actions will automate application verification whenever changes are pushed to the repository or a pull request is created.

The CI pipeline is intended to:

- Install frontend and backend dependencies.
- Validate the backend code.
- Build the React frontend.
- Detect build and code-quality issues.
- Prevent unsuccessful verification from progressing through the pipeline.

### 2. Containerization (Docker)

Docker will be used to package the frontend and backend into separate container images.

The objectives are to:

- Create a Dockerfile for the React frontend.
- Create a Dockerfile for the Express backend.
- Build independent images for each application component.
- Use Docker Compose for local multi-container development and testing.
- Keep application configuration and sensitive environment variables outside the container images.

### 3. Container Image Publishing (Amazon ECR)

Amazon Elastic Container Registry (ECR) will serve as the remote registry for storing application images.

The planned workflow is to:

- Create separate ECR repositories for the frontend and backend.
- Build Docker images through GitHub Actions.
- Authenticate securely with AWS.
- Tag images using the corresponding Git commit SHA.
- Push successfully built images to ECR.

### 4. Future Deployment

Once the CI/CD and container publishing workflow is established, the next objective is to deploy the application on AWS.

The planned deployment direction is:

- Amazon ECS with AWS Fargate for running containers.
- Application Load Balancer for routing incoming traffic.
- AWS networking and security configuration.
- Environment-based application configuration.

## Project Objectives

The main objective is to develop a practical understanding of how a full-stack application moves from source code to a containerized, verified, and deployable application.

The project will progressively cover:

1. Application verification through CI.
2. Docker image creation and local container orchestration.
3. Automated image publishing to Amazon ECR.
4. Deployment and hosting on AWS.

