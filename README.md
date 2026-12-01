# 🚀 Node.js Application Deployment Using Jenkins CI/CD

## 📌 Project Overview

This project demonstrates the automation of a Node.js application deployment using Jenkins CI/CD Pipeline on AWS EC2.

The main objective is to automate the application build and deployment process using Jenkins, GitHub, and AWS EC2.

Whenever changes are pushed to the GitHub repository, Jenkins can be used to build and deploy the application automatically.

## 🎯 Project Objectives

- Automate application deployment using Jenkins.
- Integrate GitHub with Jenkins.
- Configure CI/CD Pipeline.
- Deploy a Node.js application on AWS EC2.
- Understand DevOps practices and automation.
- Reduce manual deployment efforts.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| AWS EC2 | Cloud server |
| Linux | Server operating system |
| Node.js | Application runtime |
| Git | Version control |
| GitHub | Source code repository |
| Jenkins | CI/CD automation |
| SSH | Secure server connection |


## ⚙️ Implementation Steps

### 1️⃣ AWS EC2 Instance Setup

- Created an AWS EC2 instance.
- Selected a Linux-based operating system.
- Configured security group rules.
- Connected to EC2 using SSH.

### 2️⃣ Jenkins Installation

- Installed Java as a Jenkins prerequisite.
- Installed Jenkins on the EC2 instance.
- Started and enabled the Jenkins service.
- Accessed Jenkins through its web interface.
- Completed the initial Jenkins configuration.

### 3️⃣ Jenkins Configuration

- Installed the required Jenkins plugins.
- Configured Jenkins tools.
- Installed and configured the SSH Agent plugin.
- Added SSH credentials for secure server communication.

### 4️⃣ GitHub Integration

- Created a GitHub repository.
- Uploaded the Node.js application source code.
- Connected the GitHub repository with Jenkins.
- Configured repository access.

### 5️⃣ CI/CD Pipeline Creation

- Created a new Jenkins Pipeline job.
- Configured the GitHub repository.
- Added the pipeline configuration.
- Configured build and deployment stages.
- Executed the pipeline.

### 6️⃣ Application Deployment

- Connected Jenkins with the AWS EC2 server.
- Configured SSH-based deployment.
- Transferred application files to the server.
- Executed the required deployment commands.
- Verified the application deployment.

### 7️⃣ Deployment Verification

- Checked Jenkins build status.
- Verified deployment execution.
- Checked the application on the EC2 server.
- Confirmed that the deployment process was working.

## Output
![](Screenshot%202026-08-15%20173813.png)


