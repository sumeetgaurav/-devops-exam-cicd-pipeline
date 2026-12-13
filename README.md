# DevOps Exam App — CI/CD on AWS EC2 (Ubuntu)

A Flask + MySQL online exam application, containerized with Docker and shipped through a Jenkins CI/CD pipeline (Trivy + Docker Scout scanning, Docker Hub push, Docker Compose deployment) running on a single AWS EC2 Ubuntu host.



---

## 1. Project Architecture

The application is a simple 2-tier web app: a Flask backend serving the frontend templates, backed by MySQL for persistence. Both run as containers on one EC2 host, orchestrated by Docker Compose.

```mermaid
flowchart LR
    U["User Browser"] -->|"HTTP :5000"| F["flask_app container<br/>Flask + Gunicorn"]
    F -->|"SQL :3306"| M[("mysql_db container<br/>MySQL 5.7")]
    T["./frontend (host)"] -.mounted as volume.-> F
    M --> V[("mysql_data<br/>named volume")]

    subgraph EC2["AWS EC2 — Ubuntu Host"]
        F
        M
        V
    end
```

**Components**

| Component | Technology | Notes |
|---|---|---|
| Frontend | HTML/CSS/JS (`frontend/*.html`) | Mounted into the Flask container at `/app/templates` |
| Backend | Python Flask (`backend/app.py`) | Exam logic, scoring, PDF certificate generation (`xhtml2pdf`) |
| Database | MySQL 5.7 | `results` table, schema in `db/init.sql`, auto-applied on first boot |
| Container runtime | Docker + Docker Compose | Defined in `docker-compose.yml`, two services: `flask`, `mysql` |
| CI/CD | Jenkins (installed directly on the EC2 host, not containerized) | Pipeline defined in `Jenkinsfile` |
| Security scanning | Trivy (filesystem scan) + Docker Scout (image scan) | Run as pipeline stages before deployment |
| Image registry | Docker Hub (`sumeetgaurav/devopsexamapp:latest`) | Built and pushed by Jenkins |

Why Jenkins runs **on the host** (not in a container): it needs access to the host's Docker socket (`/var/run/docker.sock`) to build/run images and to execute `docker compose` directly on the EC2 instance for deployment.

---

## 2. CI/CD Pipeline — Objective and Flow

**Objective of CI (Continuous Integration):** every push to the repository is automatically checked out, scanned for vulnerabilities, built into a Docker image, and pushed to Docker Hub — so the `main` branch always produces a verified, publishable image.

**Objective of CD (Continuous Deployment):** the freshly built image is automatically redeployed on the same EC2 host using Docker Compose, replacing the running containers with zero manual steps, and the deployment is verified with a health check before the pipeline reports success.

```mermaid
flowchart TD
    Dev["Developer"] -->|"git push"| GH["GitHub Repo<br/>-devops-exam-cicd-pipeline"]
    GH -->|"Build trigger"| J["Jenkins (on EC2)"]

    subgraph CI["CONTINUOUS INTEGRATION"]
        direction TB
        C1["Git Checkout"]
        C2["Trivy Filesystem Scan<br/>(vuln + config)"]
        C3["Verify Docker Compose installed"]
        C4["Build Docker Image<br/>(backend/Dockerfile)"]
        C5["Push image to Docker Hub"]
        C6["Docker Scout Image Analysis<br/>(CVEs + recommendations)"]
        C1 --> C2 --> C3 --> C4 --> C5 --> C6
    end

    subgraph CD["CONTINUOUS DEPLOYMENT"]
        direction TB
        D1["docker compose down --remove-orphans"]
        D2["docker compose up -d --build"]
        D3["Wait for MySQL healthcheck"]
        D4["Verify Flask endpoint (curl :5000)"]
        D1 --> D2 --> D3 --> D4
    end

    J --> CI
    C6 --> D1
    D4 --> Prod["App live at http://EC2-IP:5000"]
```

This maps directly to the stages in [`Jenkinsfile`](./Jenkinsfile):

1. `Git Checkout`
2. `File System Scan` (Trivy)
3. `Verify Docker Compose`
4. `Build Docker Image` + push to Docker Hub
5. `Docker Scout Image Analysis`
6. `Deploy with Docker Compose`
7. `Verify Deployment`

> Note: an extended version of this pipeline (see §7) can add a **SonarQube static code analysis** stage between steps 2 and 3. The current `Jenkinsfile` in this repo does not include it, but the setup steps are documented below in case you want to add it back.

---

## 3. End-to-End Implementation Steps (in order)

Everything below was done on a single **AWS EC2 Ubuntu** instance. Follow it top to bottom.

### Step 1 — Launch the EC2 instance

- AMI: **Ubuntu 24.04 LTS**
- Instance type: **t2.large** (Jenkins + SonarQube + Docker together need at least 2 vCPU / 8 GB RAM)
- Storage: **30 GB** gp3

**Security Group — inbound rules**

| Type | Protocol | Port range | Purpose |
|---|---|---|---|
| SSH | TCP | 22 | Remote login |
| HTTP | TCP | 80 | (reserved, optional reverse proxy) |
| HTTPS | TCP | 443 | (reserved, optional reverse proxy) |
| Custom TCP | TCP | 3000 | (reserved, e.g. Grafana if added) |
| Custom TCP | TCP | 8080 | Jenkins dashboard |
| Custom TCP | TCP | 8081 | (reserved / alt Jenkins) |
| Custom TCP | TCP | 6443 | (reserved, Kubernetes API if used) |
| Custom TCP | TCP | 5000 | Flask app (exposed by docker-compose) |
| Custom TCP | TCP | 9000 | SonarQube |
| All ICMP – IPv4 | ICMP | All | Ping/diagnostics |

> Tightening tip: `All TCP (0–65535)` from `0.0.0.0/0` is convenient for a lab/demo box but is **not** recommended for anything long-lived. Restrict to the specific ports above and to your own IP for SSH once setup is done.

### Step 2 — Connect to the VM and update packages

```bash
ssh -i <your-key>.pem ubuntu@<EC2-public-ip>
sudo su
sudo apt-get update -y
```

### Step 3 — Install Java and Jenkins

> **Issue found & fixed:** the originally documented script used the Jenkins signing key `jenkins.io-2023.key`. That key is no longer valid — using it makes the Jenkins package install **fail silently**, and `sudo systemctl status jenkins` returns `Unit jenkins.service could not be found` because the `jenkins` package was never actually installed (the repo's signature check failed during `apt-get update`, so apt just skipped it without a hard error). The corrected script below uses the current key (`jenkins.io-2026.key`), explicitly removes any stale key/repo file from a previous failed attempt, and uses `set -e` so the script stops on the first real error instead of continuing silently.

Create the script:

```bash
vi install-jenkins.sh
```

Paste:

```bash
#!/bin/bash
set -e   # stop immediately if any command fails

# Update package lists
sudo apt-get update -y

# Install Java 21 (Jenkins LTS requires Java 17 or 21) + fontconfig
sudo apt-get install -y fontconfig openjdk-21-jre-headless

# Remove any old Jenkins key/repo left over from a previous attempt
sudo rm -f /etc/apt/sources.list.d/jenkins.list /usr/share/keyrings/jenkins-keyring.asc

# Download the current Jenkins GPG key (2026) - the old 2023 key is expired/invalid
sudo wget -O /usr/share/keyrings/jenkins-keyring.asc \
  https://pkg.jenkins.io/debian-stable/jenkins.io-2026.key

# Add the Jenkins LTS repository
echo "deb [signed-by=/usr/share/keyrings/jenkins-keyring.asc] https://pkg.jenkins.io/debian-stable binary/" | \
  sudo tee /etc/apt/sources.list.d/jenkins.list > /dev/null

# Refresh package lists and install Jenkins
sudo apt-get update -y
sudo apt-get install -y jenkins

# Start Jenkins and enable it on boot
sudo systemctl enable --now jenkins

# Verify
java -version
sudo systemctl status jenkins --no-pager
```

Run it:

```bash
chmod +x install-jenkins.sh
./install-jenkins.sh
jenkins --version
```

Unlock Jenkins:

1. Open `http://<EC2-public-ip>:8080`
2. Get the initial admin password:
   ```bash
   sudo cat /var/lib/jenkins/secrets/initialAdminPassword
   ```
3. Paste it in, choose **Install suggested plugins**, and create the first admin user.

**Troubleshooting reference**

| Symptom | Cause | Fix |
|---|---|---|
| `Unit jenkins.service could not be found` | `jenkins` package never installed — usually the expired 2023 key | Re-run Step 3 with `jenkins.io-2026.key` |
| `GPG error` / `NO_PUBKEY` on `apt-get update` | Wrong or expired signing key | Re-download the current key (step above) |
| `Conflicting values set for option Signed-By` | Old Jenkins repo entry still present | `sudo rm /etc/apt/sources.list.d/jenkins.list` + old keyring, then redo the key/repo step |
| `Unable to locate package openjdk-21-jre-headless` | Ubuntu version older than 22.04 | Use Ubuntu 22.04/24.04+ |
| `$'\r': command not found` when running the script | Script was pasted from Windows and has CRLF line endings | `sed -i 's/\r$//' install-jenkins.sh` then re-run |
| `Could not get lock /var/lib/dpkg/lock` | Ubuntu's automatic unattended-upgrade is running on a fresh instance | Wait ~1 minute and retry |
| Browser can't reach port 8080 | Security group missing the rule | Add inbound TCP 8080 (see Step 1) |

Useful Jenkins service commands:

```bash
sudo systemctl restart jenkins      # restart
sudo systemctl stop jenkins         # stop
sudo journalctl -u jenkins -f       # live logs
jenkins --version                   # installed version
```

### Step 4 — Install Docker

```bash
vi docker.sh
```

Paste:

```bash
#!/bin/bash
set -e

# Update package manager repositories
sudo apt-get update -y

# Install necessary dependencies
sudo apt-get install -y ca-certificates curl

# Create directory for the Docker GPG key
sudo install -m 0755 -d /etc/apt/keyrings

# Download Docker's GPG key
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the Docker repository
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine, CLI, containerd, buildx and compose plugin
sudo apt-get update -y
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Run it:

```bash
chmod +x docker.sh
./docker.sh
docker --version
```

Sanity check:

```bash
docker pull hello-world
```

If that fails with a permission error on the socket:

```bash
sudo chmod 666 /var/run/docker.sock
docker pull hello-world
```

Give Jenkins access to Docker (required so the pipeline can run `docker build` / `docker compose`):

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
sudo -u jenkins docker ps          # should list containers without permission errors
```

Install Python tooling and confirm the Compose plugin (used by the pipeline's `docker compose` calls):

```bash
sudo apt-get update -y
sudo apt-get install -y python3-venv python3-pip
sudo apt-get install -y docker-compose-plugin
docker compose version
```

### Step 5 — Install Trivy (filesystem/vulnerability scanner)

```bash
vi trivy.sh
```

Paste:

```bash
#!/bin/bash
set -e
sudo apt-get install -y wget apt-transport-https gnupg
wget -qO - https://aquasecurity.github.io/trivy-repo/deb/public.key | gpg --dearmor | sudo tee /usr/share/keyrings/trivy.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/trivy.gpg] https://aquasecurity.github.io/trivy-repo/deb generic main" | sudo tee -a /etc/apt/sources.list.d/trivy.list
sudo apt-get update -y
sudo apt-get install -y trivy
```

Run it:

```bash
chmod +x trivy.sh
./trivy.sh
trivy --version
```

This powers the Jenkinsfile's `File System Scan` stage:
```bash
trivy fs --security-checks vuln,config --format table -o trivy-fs-report.html .
```

### Step 6 — Install Docker Scout (image scanner)

```bash
docker login -u <DockerHubUsername>      # enter password/token when prompted
curl -sSfL https://raw.githubusercontent.com/docker/scout-cli/main/install.sh | sh -s -- -b /usr/local/bin
sudo chmod 777 /var/run/docker.sock
```

This powers the Jenkinsfile's `Docker Scout Image Analysis` stage (`docker-scout quickview`, `cves`, `recommendations`).

### Step 7 — (Optional) Install SonarQube

Only needed if you re-add the static-analysis stage.

```bash
docker run -d --name sonar -p 9000:9000 sonarqube:lts-community
docker images
docker ps
```

Open port `9000`, browse to `http://<EC2-ip>:9000`, log in with `admin` / `admin`, and set a new password when prompted.

### Step 8 — Install Jenkins plugins

In Jenkins: **Manage Jenkins → Plugins → Available plugins**, install:

- SonarQube Scanner
- Docker, Docker Commons, Docker Pipeline, Docker API, docker-build-step
- Pipeline Stage View
- Email Extension Template
- Kubernetes, Kubernetes CLI, Kubernetes Client API, Kubernetes Credentials, Kubernetes Credentials Provider
- Config File Provider
- Prometheus metrics

Restart Jenkins after installation (check **"Restart Jenkins when installation is complete and no jobs are running"**) and log back in.

### Step 9 — Configure tools in Jenkins

**Manage Jenkins → Tools:**

- **SonarQube Scanner installations** → Add → Name: `sonar-scanner`, check *Install automatically*, pick the latest version.
- **Docker installations** → Add → Name: `docker`, check *Install automatically* → Add Installer → *Download from docker.com* → Version: `latest`.

Apply → Save.

### Step 10 — Add Docker Hub credentials

So the pipeline can push the built image:

**Manage Jenkins → Credentials → System → Global credentials → Add Credentials**

- Kind: *Username with password*
- Username: `<DockerHub username>`
- Password: `<DockerHub password/token>`
- ID: `docker`
- Description: `docker`

This matches the `credentialsId: 'docker'` used in `Jenkinsfile`.

### Step 11 — (Optional) Configure SonarQube in Jenkins

Only if you re-add the SonarQube stage.

1. In SonarQube: **Administration → Security → Users → Tokens** → generate a token (name: `token`, expiry: 90 days). Copy it.
2. In Jenkins: **Manage Jenkins → Credentials → Global → Add Credentials** → Kind: *Secret text*, ID: `sonar-token`, paste the token.
3. In SonarQube: **Administration → Configuration → Webhooks → Create** → Name: `jenkins`, URL: `http://<Jenkins-host>:8080/sonarqube-webhook/`.
4. In Jenkins: **Manage Jenkins → System → SonarQube servers → Add SonarQube** → Name: `sonar`, Server URL: `http://<sonar-host>:9000`, Authentication Token: select `sonar-token`.

### Step 12 — Create the Jenkins Pipeline job

1. **New Item → Pipeline**, name it (e.g. `devops-exam-app`).
2. Under **Pipeline**, either:
   - *Pipeline script from SCM* → Git → repo URL `https://github.com/sumeetgaurav/-devops-exam-cicd-pipeline.git`, branch `main`, script path `Jenkinsfile` — **or**
   - Paste the contents of [`Jenkinsfile`](./Jenkinsfile) directly as *Pipeline script*.
3. Save.

### Step 13 — Run the pipeline

**Build Now.** Jenkins will, in order: check out the repo → run the Trivy filesystem scan → verify Docker Compose is available → build the `backend/Dockerfile` image and push it to Docker Hub as `sumeetgaurav/devopsexamapp:latest` → run Docker Scout against the pushed image → bring the stack up with `docker compose up -d --build` → wait for MySQL's healthcheck → curl the Flask endpoint to confirm it's serving.

### Step 14 — Access the running application

```
http://<EC2-public-ip>:5000          # Exam app
http://<EC2-public-ip>:5000/admin    # Admin results view
```

---

## 4. Running it locally/manually (without Jenkins)

```bash
git clone https://github.com/sumeetgaurav/-devops-exam-cicd-pipeline.git
cd devops-exam-app
docker compose up -d --build
docker compose ps
```

Stop it:

```bash
docker compose down
```

---

## 5. Database access

```bash
# Connect to the MySQL container
docker exec -it mysql_db mysql -u root -p
# password: rootpass
```

```sql
SHOW DATABASES;
USE devops_exam;
SHOW TABLES;
DESCRIBE results;
SELECT * FROM results;
SELECT * FROM results ORDER BY score DESC;
SELECT AVG(score) FROM results;
SELECT COUNT(*) FROM results;
```

---

## 6. Repository layout

```
.
├── backend/
│   ├── app.py              # Flask app: exam flow, scoring, PDF certificate, admin view
│   ├── questions.py        # Exam question bank
│   ├── requirements.txt    # Python dependencies
│   └── Dockerfile          # Builds the Flask image
├── frontend/
│   ├── index.html          # Landing / registration page
│   ├── exam.html           # Exam question page
│   ├── result.html         # Score + certificate download
│   └── admin.html          # Results dashboard
├── db/
│   └── init.sql            # Schema, auto-loaded into MySQL on first start
├── docker-compose.yml       # flask + mysql services
├── Jenkinsfile               # CI/CD pipeline definition
└── README.md
```

`frontend/` is bind-mounted into the Flask container at `/app/templates` (see `docker-compose.yml`), so Flask's `render_template()` calls resolve to these files without rebuilding the image for frontend-only changes.

---

## 7. Extended pipeline reference (with SonarQube)

The original design for this project (see `DevOps Exam App - SG.txt`) included a SonarQube static-analysis stage between the filesystem scan and the Docker build:

```groovy
stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('sonar') {
            sh """
            ${SCANNER_HOME}/bin/sonar-scanner \
            -Dsonar.projectName=devops-exam-app \
            -Dsonar.projectKey=devops-exam-app \
            -Dsonar.sources=. \
            -Dsonar.language=py \
            -Dsonar.python.version=3 \
            -Dsonar.host.url=http://localhost:9000
            """
        }
    }
}
```

To re-enable it: complete Steps 7 and 11 above, then add this stage into `Jenkinsfile` between `File System Scan` and `Verify Docker Compose`, and add `SCANNER_HOME = tool 'sonar-scanner'` to the `environment {}` block.

---

## 8. Next steps

A follow-on challenge for this project is deploying the same stack to **Amazon EKS** (Kubernetes manifests for Deployment/Service/Ingress, Helm chart, HPA autoscaling, Prometheus + Grafana monitoring) — see `🚀 Challenge.txt` for the full brief.
