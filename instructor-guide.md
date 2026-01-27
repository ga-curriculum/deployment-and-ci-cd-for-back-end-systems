# Instructor Guide: Deployment and CI/CD for Back-End Systems

## Module Overview
In this module, learners transition from local development to the cloud by deploying Node.js applications using cloud hosting platforms and integrating CI/CD pipelines for continuous delivery. The session focuses on automating the deployment lifecycle, ensuring that code is tested and delivered reliably through GitHub Actions and containerization concepts.

## Learning Objectives
By the end of this session, students will be able to:
* **Deploy** back-end applications to the cloud and configure CI/CD pipelines for automated deployment.
* **Utilize** GitHub Actions to automate the build, test, and deploy workflow.
* **Implement** basic containerization concepts using Docker to ensure environment parity.

## Session Pacing Guide (120 Minutes total)

| Duration | Segment | Instructor Action |
| :--- | :--- | :--- |
| **30 min** | **Cloud Hosting & Deployment** | Compare PaaS (Render, Heroku) vs. IaaS (AWS, GCP). Discuss the importance of environment parity. |
| **30 min** | **CI/CD Fundamentals** | Define Continuous Integration and Continuous Delivery. Visualize the automated pipeline from push to production. |
| **15 min** | **Introduction to Containerization** | Explain the "It works on my machine" problem and how Docker containers solve it. |
| **45 min** | **Lab: Automated Deployment** | Facilitate the lab: Deploying an Express API to Render with GitHub Actions. |

---

## Delivery Notes & Teaching Tips

### 1. The Deployment Lifecycle
* **Manual vs. Automated**: Contrast the risks of manual "drag-and-drop" deployment with the reliability of a code-driven pipeline.
* **Environment Parity**: Emphasize that the production environment should mirror the local environment as closely as possible to avoid runtime errors.
* **Concept Check**: Ask: "If a test fails in the CI pipeline, should the code still be deployed to the cloud?" Use this to reinforce the "fail-fast" principle.

### 2. CI/CD with GitHub Actions
* **The Workflow File**: Explain that `.github/workflows/` is where the "instructions" for the automation live.
* **Secrets Management**: Reiterate the importance of storing API keys and database strings in GitHub Secrets rather than the workflow file itself.


### 3. Containerization (Docker)
* **The Shipping Container Analogy**: Just as a standard shipping container can be moved by any ship, truck, or crane because it is a standard size, a Docker container can run on any server because it includes everything the app needs to run.
* **Lightweight vs. Virtual Machines**: Briefly explain that containers share the host OS, making them faster and smaller than traditional VMs.

---

## Lab Guide: Deployment and Automation
**Lab Objective:** Deploy an Express API to Render and set up GitHub Actions for continuous deployment.

### Setup
* **Tools required**: GitHub Actions, Render, Docker, Postman.
* **Accounts**: Ensure students have active GitHub and Render accounts.

### Lab Steps
1.  **Prepare for Deployment**: Add a `start` script to `package.json` and ensure the port is dynamically assigned via `process.env.PORT`.
2.  **Render Configuration**: Create a new Web Service on Render and connect it to the GitHub repository.
3.  **CI Pipeline**: Create a GitHub Actions workflow that runs `npm install` and `npm test` on every push to the `main` branch.
4.  **Continuous Deployment**: Configure Render to automatically deploy the application only after the GitHub Actions "Test" job passes.
5.  **Verification**: Push a change to GitHub, watch the CI/CD pipeline execute, and verify the live URL in Postman.

### Common Student Issues & Solutions
* **Issue**: "Deployment failed on Render: Port already in use or not found."
    * *Solution*: Remind students that Render (and most cloud providers) injects a `PORT` environment variable that the app must listen on.
* **Issue**: "GitHub Actions failed: Secret not found."
    * *Solution*: Check that the secret names in the YAML file exactly match the keys stored in the GitHub repository settings.
* **Issue**: "The app runs locally but crashes on Render."
    * *Solution*: Check for missing environment variables in the Render dashboard that exist in the local `.env` file.

---

## Resources for the Instructor
* **Reference**: [GitHub Actions Documentation: Quickstart](https://docs.github.com/en/actions/quickstart) 
* **Reference**: [Render: Deploying a Node.js App](https://render.com/docs/node-aps) 
* **AI Prompt Bank**:
    * *"Generate a Dockerfile for a standard Node.js Express application."*
    * *"Explain the difference between Continuous Delivery and Continuous Deployment."*

**Would you like me to generate the next instructor guide for the "Capstone Project: Full-Stack Back-End Application" or perhaps a deployment checklist for students?**