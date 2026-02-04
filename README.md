# Azure DevOps Machine Learning Project

## Project Overview
This project demonstrates a complete Azure DevOps workflow for deploying a Python-based machine learning application using Continuous Integration and Continuous Delivery (CI/CD). The application trains and serves a machine learning model via an Azure App Service, returning predictions in JSON format.

The project integrates:
- Azure Cloud Shell
- GitHub Actions (CI)
- Azure Pipelines (CD)
- Azure App Service
- Azure CLI

---

## Architecture Diagram
![Architecture Diagram](./screenshots/architecture-diagram.png)

**Architecture Flow:**
1. Developer pushes code to GitHub
2. GitHub Actions runs tests and linting (CI)
3. Azure Pipelines deploys the application (CD)
4. Azure App Service hosts the ML application
5. Predictions are returned as JSON

---

## Project Instructions

### Prerequisites
- Azure account
- GitHub account
- Azure Cloud Shell
- Python 3.8+

### Running the Project Locally
```bash
git clone <your-repo-url>
cd <repo-name>
make setup
make install
make test
make lint
make all
