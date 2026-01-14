# Docker Learning Project

A simple Node.js Express application containerized with Docker for learning Docker basics.

## Project Structure

```
docker-basic/
├── Dockerfile              # Docker configuration file
├── readme.md              # This file
├── app.mjs                # Main Express application
├── helper.mjs             # Database connection helper
└── package.json           # Node.js dependencies
```

## Prerequisites

- Docker installed on your machine
- Basic knowledge of Node.js and Express

## Application Overview

This is a simple Express.js application that:
- Runs a web server on port 3000
- Serves a "Hello, World!" message at the root endpoint
- Simulates a database connection using a helper function

## Docker Configuration

The `Dockerfile` uses:
- **Base Image**: Node.js 14
- **Working Directory**: `/app`
- **Exposed Port**: 3000
- **Entry Point**: `node app.mjs`

## Getting Started

### Building the Docker Image

```bash
docker build -t docker-basic-app .
```

### Running the Container

```bash
docker run -p 3000:3000 docker-basic-app
```

The application will be accessible at `http://localhost:3000`

### Running in Detached Mode

```bash
docker run -d -p 3000:3000 --name my-app docker-basic-app
```

### Stopping the Container

```bash
docker stop my-app
```

### Removing the Container

```bash
docker rm my-app
```

## Useful Docker Commands

### View Running Containers
```bash
docker ps
```

### View All Containers (including stopped)
```bash
docker ps -a
```

### View Docker Images
```bash
docker images
```

### Remove an Image
```bash
docker rmi docker-basic-app
```

### View Container Logs
```bash
docker logs my-app
```

### Execute Commands in Running Container
```bash
docker exec -it my-app sh
```

## Learning Objectives

This project helps you understand:
- Creating a Dockerfile
- Building Docker images
- Running containers
- Port mapping
- Basic Docker commands
- Containerizing Node.js applications

## Next Steps

- Add environment variables
- Connect to a real database
- Use Docker Compose for multi-container setups
- Implement volume mounting for development
- Add Docker ignore file

## License

This is a learning project for educational purposes.
