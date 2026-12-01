# CCWA Release Pipeline – Assignment 2

## Project Overview

This project implements a simple release pipeline for the CCWA application using Docker and Jenkins. The pipeline automates the release preparation process, application deployment, parallel validation, and manual approval before proceeding to the next phase.

The project uses Ubuntu 24.04 with Apache2 as the web server and Jenkins Pipeline to automate the stages of the release process.

## Technologies Used

- Docker
- Ubuntu 24.04
- Apache2
- Jenkins
- GitHub
- Jenkins Pipeline (Groovy)

## Pipeline Stages

The pipeline consists of five stages:

### STG1 – Release Environment Preparation
Prepares the release environment and confirms that it is ready for the CCWA release process.

### STG2 – Application Deployment
Removes the previous application container if it exists and starts a new Docker container using the custom Ubuntu image with Apache2. The application is accessible through port **33100**.

### STG3 – Parallel Validation
Runs three validation branches in parallel:

- **Scope 1** – Scope 1 validation status
- **Scope 2** – Scope 2 validation status
- **Scope 3** – Scope 3 validation status

### STG4 – Manual Approval
Provides a manual decision point where the release can either proceed or be aborted.

### STG5 – Next Phase Preparation
Continues to the next phase of the release process after approval.

## Docker Image

The custom Docker image is built using Ubuntu 24.04 with Apache2 installed.

The temporary container used during image preparation is removed after the image is created. The custom image is retained and used by Jenkins during application deployment.

## Application Access

After the application container is started successfully, access the Apache web server using:

`http://localhost:33100`

| Setting
