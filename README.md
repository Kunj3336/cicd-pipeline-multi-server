# CI/CD Pipeline Implementation (Multi-Server Setup)

This project demonstrates a complete CI/CD pipeline implementation using a multi-server architecture to automate build, test, artifact management, and deployment processes.

## Architecture Overview
- Jenkins Server – CI/CD orchestration
- SonarQube Server – Code quality analysis
- Nexus Repository – Artifact storage
- Application Server – Apache Tomcat (WAR deployment)

## Pipeline Flow
1. Source code pulled from Git repository
2. Build and unit tests executed using Maven
3. Code quality analysis performed using SonarQube
4. Build artifacts uploaded to Nexus repository
5. Final WAR file deployed to Tomcat server via Jenkins pipeline

## Technologies Used
- Jenkins
- Git
- Maven
- SonarQube
- Nexus
- Apache Tomcat
- AWS EC2
- Linux

## Key Outcomes
- Automated end-to-end CI/CD workflow
- Reduced manual deployment effort
- Improved code quality through automated checks

## Note
This project was implemented using a multi-EC2 server setup to simulate a real-world CI/CD environment.
