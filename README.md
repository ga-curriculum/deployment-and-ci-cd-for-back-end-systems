# Deployment and CI/CD for Back-End Systems

**Session Time:** 120 minutes

-----

## Table of Contents

1.  Introduction to Deployment and Cloud Hosting
2.  Containerization with Docker
3.  Continuous Integration & Continuous Deployment (CI/CD)
4.  Automating Workflows with GitHub Actions
5.  Lab: Deploy an Express API to Render with CI/CD
6.  Wrap-Up and Reflection

-----

## Learning Objectives

Upon completion of this session, participants will be able to:

* **Explain** the difference between local development and a production environment.
* **Containerize** a Node.js application using Docker to ensure consistency across environments.
* **Configure** a Continuous Deployment pipeline using GitHub Actions.
* **Deploy** a live back-end API to a cloud platform (Render).

-----

## Session Breakdown

| Segment | Topic | Duration (minutes) |
| :--- | :--- | :--- |
| **Concept I** | Cloud Hosting & Docker Containers | 45 |
| **Concept II** | CI/CD Pipelines & GitHub Actions | 30 |
| **Practical Lab** | Lab: Deploying to Render | 45 |
| **Total** | | **120 minutes** |

-----

## 1\. Introduction to Deployment and Cloud Hosting

**Learning Objective:** Explain the difference between local development and a production environment.

**Deployment** is the process of moving your application from your local machine (localhost) to a publicly accessible server.

### Local vs. Production
* **Local:** Optimized for debugging (hot-reloading, detailed error logs, insecure config).
* **Production:** Optimized for performance and security (minified code, hidden errors, secure environment variables).

### Types of Hosting
1.  **IaaS (Infrastructure as a Service):** You rent a raw virtual machine (e.g., AWS EC2, DigitalOcean Droplet). You must install the OS, Node.js, and security updates yourself.
2.  **PaaS (Platform as a Service):** You upload code, and the platform handles the infrastructure (e.g., **Render**, Heroku). This is ideal for beginners and rapid development.



-----

## 2\. Containerization with Docker

**Learning Objective:** Containerize a Node.js application using Docker.

A common problem in deployment is: *"It works on my machine, but it breaks on the server."* This happens because of version mismatches (e.g., you have Node 18, the server has Node 14).

**Docker** solves this by packaging your application and **all** its dependencies (OS libraries, Node version, environment config) into a lightweight "Container."

### The Dockerfile
A `Dockerfile` is a recipe card that tells Docker how to build your app.

```dockerfile
# 1. Start with a base OS image containing Node.js
FROM node:18-alpine

# 2. Create a working directory inside the container
WORKDIR /app

# 3. Copy package files first (for caching)
COPY package*.json ./

# 4. Install dependencies
RUN npm install --production

# 5. Copy the rest of the application code
COPY . .

# 6. Expose the port the app runs on
EXPOSE 3000

# 7. Command to start the app
CMD ["node", "server.js"]

```

### Diagram: Container Architecture

```mermaid
graph TD
    subgraph Server_Infrastructure
    OS[Host Operating System]
    Docker[Docker Engine]
    end
    
    subgraph Container_1
    App1[Node.js App]
    Libs1[Dependencies]
    end
    
    subgraph Container_2
    App2[Postgres DB]
    Libs2[Dependencies]
    end
    
    OS --> Docker
    Docker --> Container_1
    Docker --> Container_2

```

---

## 3. Continuous Integration & Continuous Deployment (CI/CD)

**Learning Objective:** Configure a Continuous Deployment pipeline.

**CI/CD** is the practice of automating the software release process.

* **Continuous Integration (CI):** Every time you push code, an automated script runs your tests. If tests fail, the code is rejected.
* **Continuous Deployment (CD):** If the tests pass, the code is automatically pushed to the production server and the live site is updated.

### The Workflow

1. **Code:** Developer pushes to GitHub.
2. **Test (CI):** GitHub Actions installs dependencies and runs `npm test`.
3. **Deploy (CD):** If successful, Render pulls the new code and restarts the server.

---

## 4. Automating Workflows with GitHub Actions

**Learning Objective:** Automate deployment workflows using GitHub Actions.

In the "Testing" module, we used GitHub Actions for CI. Now we extend it for CD.

We can configure Render to deploy automatically whenever a push is made to the `main` branch, but *only* if the CI tests pass.

### Deployment Hooks

Many PaaS providers (like Render) offer "Deploy Hooks"—a secret URL. If you send a POST request to that URL, Render triggers a re-deployment.

We can add a step in our GitHub Action to call this URL only after tests pass.

```yaml
    - name: Trigger Render Deploy
      # Only run this if previous steps (tests) passed
      if: success() 
      run: curl -X POST ${{ secrets.RENDER_DEPLOY_HOOK }}

```

---

## 5. Lab: Deploy an Express API to Render with CI/CD

**Objective:** Deploy an Express API to Render and set up GitHub Actions for continuous deployment.

**Scenario:** You have a working API. You want to make it live so your frontend team can use it. You also want to ensure that bad code never breaks the live site.

### Tools Needed

* GitHub Account.
* Render Account (Sign up at render.com).
* Your Express project from the previous lab.

### Step 1: Prepare the Project

1. Ensure your `package.json` has a `start` script: `"start": "node server.js"`.
2. Ensure your app listens on the correct port: `const PORT = process.env.PORT || 3000;`.
3. Create a `.gitignore` file and include `node_modules` and `.env`.
4. Push your code to a new GitHub repository.

### Step 2: Setup Render

1. Log in to Render. Click **New +** -> **Web Service**.
2. Connect your GitHub repository.
3. **Runtime:** Node.
4. **Build Command:** `npm install`.
5. **Start Command:** `npm start`.
6. **Environment Variables:** Add any keys from your `.env` file here.
7. Click **Create Web Service**. Wait for the deploy to finish.
8. **Test:** Visit the URL provided by Render (e.g., `https://my-api.onrender.com/`).

### Step 3: Configure CI/CD

1. In your GitHub Repo, create `.github/workflows/deploy.yml`.
2. Add a workflow that runs `npm install` and `npm test`.
3. Go to Render -> Settings -> **Deploy Hook**. Copy the URL.
4. Go to GitHub -> Settings -> Secrets and Variables -> Actions -> **New Repository Secret**.
* Name: `RENDER_DEPLOY_HOOK`
* Value: (Paste the URL).


5. Update your YAML file to call the hook on success (as shown in Section 4).

### Diagram: The Final Pipeline

```mermaid
sequenceDiagram
    participant Dev as Developer
    participant GH as GitHub Repo
    participant Action as GitHub Actions
    participant Render as Render Cloud
    
    Dev->>GH: Push Code
    GH->>Action: Trigger Workflow
    Action->>Action: Run Tests (npm test)
    
    alt Tests Fail
        Action-->>Dev: Email Alert (Fix it!)
    else Tests Pass
        Action->>Render: Trigger Deploy Hook (curl)
        Render->>GH: Pull Latest Code
        Render->>Render: Build & Restart
        Render-->>Dev: App is Live!
    end

```

### Deliverable

1. The URL of your live, working API.
2. A screenshot of a successful GitHub Action run.

---

## 6. Wrap-Up and Reflection

**Discussion Questions:**

1. Why do we use `process.env.PORT` instead of hardcoding port `3000` when deploying?
2. If you accidentally push a `.env` file with your database password to GitHub, what should you do immediately? (Revoke the password, delete the repo history/file, generate a new password).
3. How does Docker help when a team member is working on Windows while another is on Mac?

**Resources:**

* [Render Documentation: Node.js](https://www.google.com/search?q=https://render.com/docs/node)
* [Docker for Beginners](https://docker-curriculum.com/)
* [GitHub Actions Documentation](https://docs.github.com/en/actions)

