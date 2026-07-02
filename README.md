# 🚀 Jenkins Docker with Docker CLI

A production-ready **Jenkins Docker Image** with **Docker CLI**, **Git**, and **Docker Compose Plugin** pre-installed. This setup enables Jenkins to build, run, and manage Docker containers directly from CI/CD pipelines.

## 📌 Features

- ✅ Jenkins LTS
- ✅ Docker CLI installed
- ✅ Docker Compose Plugin
- ✅ Git pre-installed
- ✅ Persistent Jenkins data using Docker Volume
- ✅ Ready for CI/CD Pipelines
- ✅ Docker-in-Docker (Docker Socket) Support
- ✅ Easy to customize and extend

---

## 📂 Project Structure

```
jenkins-docker/
│── Dockerfile
│── docker-compose.yml
└── README.md
```

---

## 🛠️ Tech Stack

- Jenkins LTS
- Docker
- Docker Compose
- Git
- Debian Linux

---

## 📋 Prerequisites

Before getting started, make sure you have:

- Docker Desktop
- Docker Compose
- Windows 11 / Linux / macOS
- Git

Verify Docker installation:

```bash
docker --version
docker compose version
```

---

## 📥 Clone Repository

```bash
git clone https://github.com/rameshwar8767/Jenkins-Docker.git

cd jenkins-docker
```

---

## 🐳 Build Custom Jenkins Image

```bash
docker compose build
```

---

## ▶️ Start Jenkins

```bash
docker compose up -d
```

Verify:

```bash
docker ps
```

---

## 🌐 Access Jenkins

Open your browser:

```
http://localhost:8080
```

---

## 🔑 Get Initial Admin Password

```bash
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Copy the password and paste it into the Jenkins setup page.

---

## 📦 Verify Docker CLI

Enter the Jenkins container:

```bash
docker exec -it jenkins bash
```

Check Docker:

```bash
docker --version
```

Check Git:

```bash
git --version
```

---

## 📁 Persistent Storage

Jenkins configuration, plugins, and jobs are stored in the Docker volume:

```
jenkins_home
```

Even if the container is removed, your data remains safe.

---

## ⚙️ Docker Commands

### Stop Jenkins

```bash
docker compose down
```

### Start Jenkins

```bash
docker compose up -d
```

### Restart Jenkins

```bash
docker compose restart
```

### View Logs

```bash
docker compose logs -f
```

---

## 📜 Dockerfile

This project installs:

- Docker CLI
- Docker Compose Plugin
- Git
- Curl
- Certificates
- GPG

on top of the official Jenkins LTS image.

---

## 🔄 CI/CD Workflow

```
GitHub
   │
   ▼
Jenkins
   │
   ▼
Build
   │
   ▼
Test
   │
   ▼
Docker Build
   │
   ▼
Docker Hub
   │
   ▼
Deploy
```

---

## 🚀 Future Enhancements

- Jenkins Shared Libraries
- SonarQube Integration
- Trivy Security Scanning
- Nexus Repository
- Kubernetes Deployment
- ArgoCD
- Helm Charts
- AWS EC2 Deployment
- GitHub Webhooks
- Slack Notifications

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch

```bash
git checkout -b feature-name
```

3. Commit your changes

```bash
git commit -m "Add new feature"
```

4. Push the branch

```bash
git push origin feature-name
```

5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Rameshwar Mane**

- 💼 DevOps Engineer
- ☁️ AWS Certified Cloud Practitioner
- 💻 MERN Stack Developer
- 🚀 CI/CD | Docker | Jenkins | Kubernetes Enthusiast

### Connect with me

- LinkedIn: https://www.linkedin.com/in/rameshwarmane
- GitHub: https://github.com/rameshwar8767

---

⭐ If you found this project useful, don't forget to **Star** the repository!
