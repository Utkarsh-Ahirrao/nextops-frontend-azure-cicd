# 🚀 NextOps Frontend: Azure DevOps CI/CD Pipeline

> Build a Node.js frontend with **Azure Pipelines** and deploy it to an **Azure Linux VM** running **Nginx**, over **SSH**.

![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Pipelines-0078D7)
![Node.js](https://img.shields.io/badge/Node.js-22.x-339933)
![Nginx](https://img.shields.io/badge/Web%20Server-Nginx-009639)

---

## 🎬 Result

After a successful run, the **NextOps** app is served by Nginx on the Azure VM: a thermal power plant digital twin dashboard ⚡

![NextOps dashboard demo](assets/nextops-demo.gif)

▶️ [Watch the full quality video](assets/nextops-demo.mp4)

---

## 📌 Table of Contents
1. [The Flow](#-the-flow)
2. [Key Concepts](#-key-concepts)
3. [Prerequisites](#-prerequisites)
4. [SSH Service Connection](#-ssh-service-connection)
5. [CI Stage Explained](#-ci-stage-explained)
6. [CD Stage Explained](#-cd-stage-explained)
7. [How to Run](#%EF%B8%8F-how-to-run)
8. [Troubleshooting](#-troubleshooting)
9. [Future Improvements](#-future-improvements)
10. [Result](#-result)

---

## 🗺️ The Flow

```mermaid
flowchart TD
    A[👨‍💻 Source Code] --> B[🟢 Install Node.js 22]
    B --> C[📦 npm install]
    C --> D[🔨 npm run build]
    D --> E[📁 dist folder]
    E --> F[🎁 Publish artifact: nextops-frontend]
    F --> G[⬇️ Download artifact in CD stage]
    G --> H[🔐 SSH: fix folder ownership]
    H --> I[📤 Copy files to /var/www/html]
    I --> J[✅ Test and reload Nginx]
    J --> K[🌍 Users see the website]
```

**In one line:** code ➡️ build ➡️ package ➡️ ship ➡️ serve.

---

## 📚 Key Concepts

### 🟢 What is Node.js?
Node.js lets you run JavaScript **outside the browser**. Here it runs the tools that build the frontend. In this setup, the VM does **not** need Node.js, because it only serves ready-made files.

### 📦 What is npm?
npm (Node Package Manager) comes with Node.js. It downloads the libraries your project needs and runs project scripts.

| File / Folder | Purpose |
|---|---|
| `package.json` | Lists dependencies and scripts |
| `package-lock.json` | Locks the exact versions |
| `node_modules/` | Downloaded libraries (never commit this) |

### 🔨 What is a Build?
Developers write code that is easy to **read** (for example JSX or TypeScript). A build converts it into files the **browser** can run efficiently: compiled, bundled and usually minified.

`npm run build` runs the `build` script defined in `package.json`.

### 📁 What is the `dist` folder?
`dist` means **distribution**. It holds the final output of the build, the files you actually deploy. It is the default output folder of tools such as Vite.

```text
dist/
├── index.html
└── assets/
    ├── index-a1b2c3.js
    └── index-d4e5f6.css
```

> 💡 Some tools use another name (Create React App uses `build/`).

### 🎁 What is an Artifact?
An artifact is the **saved output of a pipeline run**. Each stage here runs as a separate job, so the CI stage stores `dist` as an artifact and the CD stage downloads it.

✅ Build once, deploy the same files
✅ Each run keeps its own copy, which helps with rollback

### 🔄 What is CI and CD?
| Term | Meaning | In this project |
|---|---|---|
| **CI** (Continuous Integration) | Build and verify the code | Install, build, publish artifact |
| **CD** (Continuous Delivery / Deployment) | Release the build | Download, copy to VM, reload Nginx |

### 🌐 What is Nginx?
A web server. It listens for browser requests and returns the files from `/var/www/html`.

---

## ✅ Prerequisites

- An **Azure DevOps** project with this repository
- An **agent pool** (this pipeline uses `JamesBond007`) with an online agent
- An **Azure Linux VM** (the commands below assume Ubuntu)
- Inbound ports: **80** for users, **22** for the pipeline agent (restrict 22 to the agent's IP in the NSG)
- Nginx installed on the VM:

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

- The SSH user must be able to run `sudo` **without a password**, because the pipeline uses `sudo -n`. Check with:

```bash
sudo -n true && echo "OK"
```

---

## 🔐 SSH Service Connection

### 🤔 What is it?
A service connection is a **saved, secured login** that Azure DevOps uses to reach an external system. The key or password stays out of your YAML and your GitHub repo.

### ⏰ When is it needed?
Only in the **CD stage**, when the pipeline talks to the VM:

| Task | Why it needs SSH |
|---|---|
| `SSH@0` | Run commands on the VM |
| `CopyFilesOverSSH@0` | Copy build files to the VM |

The CI stage does not need it, since it never touches the VM.

### 🛠️ How to create it
1. Open **Project Settings** ⚙️ ➡️ **Service connections**
2. Click **New service connection** ➡️ choose **SSH**
3. Fill in:

| Field | Value |
|---|---|
| Host name | VM public IP or DNS name (private IP if the agent is in the same network) |
| Port | `22` |
| Username | Your VM user |
| Password / Private key | Your password, or upload the private key file (recommended) |
| Service connection name | `NextOps-VM-SSH` |

4. Save, and allow the pipeline to use it (on first run, click **Permit** if asked)

> ⚠️ The name must match `sshEndpoint` in the YAML. **Never commit your `.pem` or private key to GitHub.**

---

## 🔨 CI Stage Explained

| Step | Task | What it does |
|---|---|---|
| 1 | `UseNode@1` | Makes Node.js `22.x` available on the agent |
| 2 | `Npm@1` `install` | Downloads dependencies into `node_modules` |
| 3 | `Npm@1` `run build` | Creates the `dist` folder |
| 4 | `PublishPipelineArtifact@1` | Saves `dist` as `nextops-frontend` |

📍 `$(Build.SourcesDirectory)` is the folder on the agent where the code is checked out.

---

## 🚢 CD Stage Explained

`dependsOn: Applicationpipeline` means CD waits for CI. If CI fails, CD does not run.

### 1️⃣ Download the artifact
`DownloadPipelineArtifact@2` fetches `nextops-frontend` from the current run into `$(Pipeline.Workspace)/nextops-frontend`.

### 2️⃣ Give the SSH user ownership of the web folder
```bash
sudo -n chown -R "$(whoami)":"$(id -gn)" /var/www/html
```
| Part | Meaning |
|---|---|
| `sudo -n` | Run as admin, and fail instead of asking for a password |
| `chown -R` | Change ownership of the folder and everything inside |
| `$(whoami)` | Current username |
| `$(id -gn)` | Current user's primary group |

Without this, the copy step can fail with **Permission denied**.

### 3️⃣ Copy the files
`CopyFilesOverSSH@0` copies everything (`**`) to `/var/www/html`.

### 4️⃣ Test and reload Nginx
```bash
sudo -n nginx -t && sudo -n systemctl reload nginx
```
- `nginx -t` checks the configuration
- `&&` reloads **only if** the check passes
- `reload` applies changes without stopping the server
- `failOnStdErr: false` is needed because `nginx -t` prints its success message to stderr

---

## ▶️ How to Run

`trigger: none` means a code push does **not** start the pipeline. Run it manually:

1. **Pipelines** ➡️ **New pipeline** ➡️ select **GitHub** and this repo
2. Choose **Existing Azure Pipelines YAML file** ➡️ `azure-pipelines.yml`
3. Click **Run**
4. Open `http://<VM-public-IP>` 🎉

---

## 🐞 Troubleshooting

| Problem | Check |
|---|---|
| SSH timeout | VM running? Port 22 allowed from the agent? Correct IP? |
| `sudo: a password is required` | Passwordless sudo is not set for the SSH user |
| `Permission denied` while copying | Did the `chown` step succeed? |
| Artifact path not found | Is the build output really `dist`? |
| Old page still showing | Hard refresh the browser |
| 404 on refreshing a page (single-page apps) | Add `try_files $uri $uri/ /index.html;` in the Nginx `location /` block |

---

## 🌱 Future Improvements

- Use `npm ci` instead of `npm install` for repeatable builds
- Clean old files before copying (old hashed assets otherwise pile up)
- Trigger automatically on pushes to `main`
- Add lint and test steps
- Use a `deployment` job with an **Environment** and manual approval
- Add HTTPS with a domain and certificate

---

## 🎬 Result

After a successful run, the **NextOps** app is served by Nginx on the Azure VM: a thermal power plant digital twin dashboard ⚡

![NextOps dashboard demo](assets/nextops-demo.gif)

▶️ [Watch the full quality video](assets/nextops-demo.mp4)
