# Docker Nginx Static Website

## Project Overview
This project demonstrates how to deploy a static website using Docker and Nginx.

## Tools Used
- Docker
- Nginx
- HTML
- CSS

## Project Files
- index.html
- style.css
- Dockerfile
- README.md

## Build Docker Image
docker build -t my-static-site .

## Run Docker Container
docker run -d -p 8080:80 my-static-site

## Output
Website is accessible at:
http://localhost:8080

## Learning Outcome
- Learned how to create a Dockerfile
- Understood containerization basics
- Deployed a static website using Nginx
