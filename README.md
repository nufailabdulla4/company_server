# Company Landing Page

A simple, responsive company website built with HTML and CSS.

## Files
- index.html - website content
- style.css - website design
- Dockerfile - builds the Docker image
- Jenkinsfile - pipeline steps
- README.md - project notes

## How Docker is used
The Dockerfile copies the website into an Nginx image. The container
listens on port 80, which is mapped to port 9090 on the server.

## Deployment process
1. The build server gets the code from GitHub.
2. It builds the Docker image and pushes it to Docker Hub.
3. The deployment server pulls the image.
4. It replaces the old container with a new one.
5. The pipeline checks that the website is running.
