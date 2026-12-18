## Project Overview

This project demonstrates an automated application deployment process using AWS services and GitHub.

The main objective is to automate application deployment whenever changes are pushed to a GitHub repository, while implementing a manual approval process before the final deployment.

I created an application using HTML and deployed it using AWS Elastic Beanstalk. After successfully testing the manual deployment process, I integrated GitHub with AWS CodePipeline to automate the deployment workflow.

I also implemented a manual approval stage to control the final deployment.

## Technologies and AWS Services Used

- **GitHub:** Source code management and version control.
- **AWS Elastic Beanstalk:** Application deployment and environment management.
- **AWS CodePipeline:** Automated CI/CD pipeline.
- **AWS IAM:** Identity and access management.
- **Manual Approval:** Deployment approval before final deployment.
- **HTML:** Frontend application.

## Project Architecture

GitHub Repository  
↓  
AWS CodePipeline  
↓  
Source Stage  
↓  
Deploy Stage (First Elastic Beanstalk Environment)  
↓  
Manual Approval Stage  
↓  
Final Deployment Stage (Second Elastic Beanstalk Environment)

## Project Implementation

### Step 1: Create an Application

- Created an HTML application named `index.html`.
- Created a GitHub repository named `aws-project`.
- Uploaded the application source code to GitHub.
- Verified that the source code was available in the repository.

### Step 2: Create an Elastic Beanstalk Environment

- Opened AWS Management Console.
- Navigated to AWS Elastic Beanstalk.
- Created an application environment.
- Configured the required environment settings.
- Initially deployed the application manually to understand and test the deployment process.

### Step 3: Integrate GitHub with AWS CodePipeline

- Opened AWS CodePipeline.
- Created a new pipeline named `class-27-pipeline`.
- Connected the GitHub repository using GitHub App integration.
- Configured the Source stage to retrieve application code from GitHub.

### Step 4: Configure Automated Deployment

- Added an AWS Elastic Beanstalk deployment action.
- Selected the first Elastic Beanstalk environment.
- Configured the pipeline to deploy the application automatically.
- Verified that the deployment was successful.

### Step 5: Configure Manual Approval

- Added a Manual Approval stage after the initial deployment stage.
- Configured the approval action.
- This stage pauses the pipeline until an authorized person approves or rejects the deployment.

### Step 6: Create a Second Elastic Beanstalk Environment

- Created another Elastic Beanstalk environment.
- Configured the final deployment action in CodePipeline.
- Connected the final deployment stage to the second Elastic Beanstalk environment.

### Step 7: Configure IAM Permissions

- Worked with AWS IAM permissions for the deployment process.
- Configured permissions required for the Elastic Beanstalk deployment workflow.

**Security note:** Production environments should use least-privilege IAM permissions instead of unrestricted administrator access.

### Step 8: Test the Complete CI/CD Pipeline

- Updated the `index.html` file in GitHub.
- Pushed the changes to the repository.
- CodePipeline automatically detected the changes.
- The Source stage retrieved the updated code.
- The first Elastic Beanstalk environment received the deployment.
- The pipeline paused at the Manual Approval stage.
- After approval, the pipeline continued to the final deployment stage.
- The second Elastic Beanstalk environment received the deployment.

## Pipeline Stages

| Stage | Purpose |
|---|---|
| Source | Fetch code from GitHub |
| Deploy | Deploy to first Elastic Beanstalk environment |
| Manual Approval | Wait for deployment approval |
| Final Deployment | Deploy to second Elastic Beanstalk environment |



## Key Learning Outcomes

- Understanding AWS Elastic Beanstalk.
- Creating and configuring application environments.
- Integrating GitHub with AWS CodePipeline.
- Implementing automated application deployment.
- Configuring manual approval in CI/CD pipelines.
- Understanding IAM permissions for AWS deployment.
- Working with multiple deployment environments.
- Understanding the CI/CD workflow.

## Conclusion

Successfully implemented an automated CI/CD deployment workflow using GitHub and AWS services.

The project demonstrates how application changes can be automatically detected and deployed through AWS CodePipeline, with an additional manual approval step before the final deployment.

This approach helps introduce deployment control and reduces the need for manual deployment operations.
