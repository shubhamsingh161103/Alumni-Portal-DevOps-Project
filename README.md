# Alumni Portal – DevOps CI/CD Project

A Django-based Alumni Network and Career Portal deployed on AWS EC2 using DevOps tools and practices. The project integrates Jenkins CI/CD automation, Docker containerization, persistent storage, and infrastructure monitoring using Prometheus, Node Exporter, and Grafana.

---

## 1. Project Overview

The Alumni Portal is a web-based platform designed to connect alumni, share job opportunities, and manage job applications.

The application provides user registration, email OTP verification, alumni job postings, application management, and an administrative dashboard.

From a DevOps perspective, the application is deployed on an AWS EC2 Ubuntu instance using Docker. Jenkins automates the build and deployment process, while Prometheus and Grafana provide infrastructure monitoring.

### Project Objectives

- Develop an alumni networking and career portal.
- Implement automated application deployment using Jenkins.
- Containerize the application using Docker.
- Host the application on AWS EC2.
- Maintain application data using Docker persistent volumes.
- Monitor server performance using Prometheus and Grafana.

---

## 2. Key Features

### User Management
- User registration and authentication.
- Email-based OTP verification.
- User profile management.
- Password-protected login.
- Protection against repeated incorrect OTP attempts.

### Job Management
- Users can post job openings.
- Users can manage their own job postings.
- Job applications can be submitted through the Job Board.
- Users can view applicants for their own job openings.
- Job postings follow an approval workflow.

### Admin Dashboard
- Separate administrator login.
- Unique username and access code for each administrator.
- Manage registered users.
- Review job openings.
- Approve or reject job submissions.
- View application details.

### Job Approval and Expiry Workflow

1. **Job Posting:** Users submit job openings, which are initially marked as Pending Review.
2. **Admin Review:** Administrators review submitted job openings.
3. **Publishing:** Approved job openings become visible on the public Job Board.
4. **Applying:** Logged-in users can view job details and submit applications.
5. **Applicant Management:** Job posters can view applicants for their openings.
6. **Expiry:** Expired job openings are hidden from the public board and eventually deleted through the cleanup command.

---

## 3. Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Web Framework | Django |
| Database | SQLite / PostgreSQL |
| Cloud Platform | AWS |
| Cloud Service | EC2 |
| Operating System | Ubuntu Linux |
| Version Control | Git and GitHub |
| CI/CD | Jenkins |
| Containerization | Docker |
| Monitoring | Prometheus |
| Server Monitoring | Node Exporter |
| Visualization | Grafana |

---

## 4. Application Requirements

Before running the application locally, make sure the following are installed:

- Python 3.10 or above
- pip
- Git
- PostgreSQL (optional if using SQLite)
- Virtual environment support

The deployed application uses Docker on AWS EC2.

---

## 5. Local Installation and Setup

### Step 1: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Alumni-Protal-Devops
```

Replace the repository URL with your actual GitHub repository URL.

### Step 2: Create a Virtual Environment

```bash
python -m venv venv
```

Activate it on Linux/macOS:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Configure Environment Variables

Copy the example environment file:

Linux/macOS:

```bash
cp .env.example .env
```

Windows:

```bash
copy .env.example .env
```

Update the `.env` file with the required application configuration.

### Step 5: Configure the Database

Choose PostgreSQL or SQLite according to the configuration instructions below.

### Step 6: Apply Database Migrations

```bash
python manage.py migrate
```

### Step 7: Start the Development Server

```bash
python manage.py runserver
```

Open:

```text
http://127.0.0.1:8000
```

---

## 6. Database Configuration

The application supports PostgreSQL and SQLite.

### PostgreSQL Configuration

The PostgreSQL configuration uses the following environment variables:

| Variable | Default Value |
|---|---|
| DB_NAME | alumni_portal_db |
| DB_USER | postgres |
| DB_PASSWORD | password |
| DB_HOST | localhost |
| DB_PORT | 5432 |

Create the database:

```bash
createdb alumni_portal_db
```

Alternatively, configure the variables in `.env` to connect to an existing PostgreSQL database.

### SQLite Configuration

For local testing without PostgreSQL, configure:

```env
USE_SQLITE=True
```

Then run:

```bash
python manage.py migrate
```

Django creates the SQLite database file automatically.

### Deployed Database Configuration

The AWS EC2 deployment uses SQLite with Docker persistent storage.

The database is stored inside the container at:

```text
/data/db.sqlite3
```

A Docker named volume named `alumni-data` is mounted at `/data`.

This allows database data to remain available when Jenkins replaces the application container.

---

## 7. Email and OTP Verification

New users must verify their email address using a six-digit OTP before logging in.

### Email Configuration

The application supports:

- Console email backend for local testing.
- SMTP email delivery for actual email verification.

SMTP configuration is maintained through environment variables in `.env`.

Use the email address configured in your current environment. Never publish SMTP passwords or application credentials in GitHub.

### OTP Security Features

- Six-digit OTP verification.
- OTP expiration (default: 10 minutes).
- Maximum incorrect attempts (default: 5).
- Resend cooldown (default: 30 seconds).
- Automatic replacement of abandoned unverified registration attempts.
- Handling of SMTP failures without exposing Django error pages.
- Automatic OTP resend when an unverified user attempts to log in.

### Cleanup of Unverified Accounts

The application provides a management command to remove abandoned unverified accounts.

```bash
python manage.py purge_unverified_accounts --hours 24
```

Use `--dry-run` first to preview the records that would be deleted.

---

## 8. Admin Account Management

Administrators cannot register through the public website.

They are created using a Django management command.

```bash
python manage.py create_admin \
  --username <ADMIN_USERNAME> \
  --name "<ADMIN_NAME>" \
  --email <ADMIN_EMAIL>
```

A secure random access code is generated automatically if `--code` is not provided.

Alternatively:

```bash
python manage.py create_admin \
  --username <ADMIN_USERNAME> \
  --name "<ADMIN_NAME>" \
  --email <ADMIN_EMAIL> \
  --code <ADMIN_ACCESS_CODE>
```

Each administrator has a unique access code stored in their AdminProfile.

Administrators access the separate admin login page:

```text
/accounts/admin-login/
```

The email field is maintained for record-keeping and is not used for administrator authentication.

---

## 9. Job Board – Approval and Expiry Workflow

The Job Board follows a controlled publishing process.

### Workflow

**1. Posting**

Users submit job openings through the dashboard. New submissions are saved with Pending Review status.

**2. Admin Review**

Administrators review job submissions through the admin dashboard and can publish or reject them.

**3. Publishing**

Approved job openings appear on the public Job Board.

**4. Applying**

Logged-in users can view job details and submit applications using their saved job-seeking profile.

**5. Reviewing Applicants**

The job poster can view the profiles of applicants who applied to their opening.

**6. Expiry and Cleanup**

Once the application deadline passes, the job opening is hidden from the public Job Board.

Expired postings remain visible to their poster and administrators for five days before permanent deletion.

Run the cleanup command:

```bash
python manage.py cleanup_jobs
```

For scheduled execution on Linux, a daily cron job can be configured:

```bash
0 1 * * * cd /path/to/project && venv/bin/python manage.py cleanup_jobs
```

---

## 10. Project Structure

```text
Alumni-Protal-Devops/
│
├── accounts/
│   └── management/
│       └── commands/
│           ├── create_admin.py
│           └── purge_unverified_accounts.py
│
├── jobs/
│
├── alumni_portal_config/
│
├── templates/
│   └── accounts/
│       └── email/
│
├── static/
│
├── media/
│
├── Dockerfile
├── Jenkinsfile
├── requirements.txt
├── manage.py
├── .env.example
├── .gitignore
└── README.md
```

---

# DEVOPS IMPLEMENTATION

## 11. DevOps Architecture

The application is deployed using an automated CI/CD workflow.

### Deployment Architecture

```mermaid
flowchart TD
    A[Developer] --> B[GitHub Repository]
    B --> C[Jenkins CI/CD]
    C --> D[Checkout]
    D --> E[Docker Build]
    E --> F[Docker Image]
    F --> G[AWS EC2 Ubuntu]
    G --> H[Docker Container]
    H --> I[Alumni Portal - Port 8000]
    H --> J[Persistent Docker Volume]
    G --> K[Node Exporter]
    K --> L[Prometheus]
    L --> M[Grafana Dashboard]
```

### Workflow Explanation

1. Source code is maintained in GitHub.
2. Jenkins checks out the repository.
3. Jenkins builds the Docker image.
4. The deployment stage replaces the existing application container.
5. The new container runs on AWS EC2.
6. Docker volumes maintain persistent database storage.
7. Node Exporter collects server metrics.
8. Prometheus collects monitoring metrics.
9. Grafana visualizes server performance.

---

## 12. AWS EC2 Deployment

The Django application is deployed on an Ubuntu EC2 instance.

### Deployment Environment

| Component | Configuration |
|---|---|
| Cloud Provider | AWS |
| Service | EC2 |
| Operating System | Ubuntu |
| Application Framework | Django |
| Container Runtime | Docker |
| Container Name | alumni-portal |
| Docker Image | alumniconnect:1.0 |
| Application Port | 8000 |
| Persistent Volume | alumni-data |
| Database | SQLite |

### Step 1: Launch an EC2 Instance

- Launch an Ubuntu EC2 instance.
- Configure the security group.
- Connect to the instance using SSH.

### Step 2: Install Required Tools

Install and configure:

- Git
- Docker
- Jenkins
- Java 21

### Step 3: Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Alumni-Protal-Devops
```

### Step 4: Configure Environment Variables

Create the `.env` file on the EC2 instance.

Configure the required Django, database, and SMTP environment variables.

The actual `.env` file is kept outside GitHub and supplied to the container during deployment.

### Step 5: Build Docker Image

```bash
docker build -t alumniconnect:1.0 .
```

### Step 6: Deploy the Docker Container

The Jenkins deployment stage performs the following operations:

```bash
docker stop alumni-portal || true
docker rm alumni-portal || true
```

Run the new container:

```bash
docker run -d \
  --name alumni-portal \
  --restart unless-stopped \
  -p 8000:8000 \
  --env-file /home/ubuntu/Alumni-Protal-Devops/.env \
  -v alumni-data:/data \
  alumniconnect:1.0
```

### Step 7: Verify the Deployment

Check running containers:

```bash
docker ps
```

View application logs:

```bash
docker logs alumni-portal
```

Inspect container configuration:

```bash
docker inspect alumni-portal
```

### Step 8: Access the Application

```text
http://<EC2-PUBLIC-IP>:8000
```

Replace the placeholder with the current public IP address of your EC2 instance.

---

## 13. Jenkins CI/CD Pipeline

Jenkins is used to automate the application's build and deployment process.

### Pipeline Stages

| Stage | Description |
|---|---|
| Checkout | Retrieves application source code from GitHub |
| Build | Builds the Docker image |
| Deploy | Replaces the previous container and deploys the latest image |

### Jenkins Pipeline Workflow

```text
GitHub Repository
       |
       v
Jenkins Pipeline
       |
       v
Checkout Source Code
       |
       v
Build Docker Image
       |
       v
Deploy Container
       |
       v
Application Running on AWS EC2
```

### Docker Image

```bash
docker build -t alumniconnect:1.0 .
```

### Deployment Configuration

The Jenkins pipeline uses Docker commands to:

- Stop the previous application container.
- Remove the previous container.
- Run the newly built Docker image.
- Map application port 8000.
- Attach the persistent Docker volume.
- Load environment variables from the server-side `.env` file.

---

## 14. Docker Containerization and Persistent Storage

Docker is used to package and run the Django application in an isolated container.

### Docker Configuration

| Item | Value |
|---|---|
| Docker Image | alumniconnect:1.0 |
| Container Name | alumni-portal |
| Host Port | 8000 |
| Container Port | 8000 |
| Volume Name | alumni-data |
| Database Location | /data/db.sqlite3 |

### Useful Docker Commands

Check running containers:

```bash
docker ps
```

View all containers:

```bash
docker ps -a
```

View images:

```bash
docker images
```

View application logs:

```bash
docker logs alumni-portal
```

Inspect container details:

```bash
docker inspect alumni-portal
```

Check Docker volumes:

```bash
docker volume ls
```

Inspect the persistent volume:

```bash
docker volume inspect alumni-data
```

### Persistent Storage

The application uses a named Docker volume:

```bash
-v alumni-data:/data
```

This keeps the SQLite database outside the replaceable container filesystem.

When Jenkins deploys a new container, the same named volume is attached to retain the application's database data.

---

## 15. Monitoring and Observability

Prometheus, Node Exporter, and Grafana are configured to monitor the AWS EC2 Ubuntu instance.

### Monitoring Architecture

```text
AWS EC2 Ubuntu Server
          |
          v
    Node Exporter
          |
          v
      Prometheus
          |
          v
       Grafana
          |
          v
   Monitoring Dashboard
```

### Node Exporter

- Collects Linux system metrics.
- Provides CPU, memory, disk, and system information.
- Default port: 9100.

### Prometheus

- Collects metrics from Node Exporter.
- Stores monitoring time-series data.
- Default port: 9090.

### Grafana

- Connects to Prometheus as a data source.
- Displays server metrics through dashboards.
- Helps visualize server performance.
- Default port: 3000.

### Monitoring Endpoints

| Service | Port | Purpose |
|---|---:|---|
| Node Exporter | 9100 | Server metrics |
| Prometheus | 9090 | Metrics collection |
| Grafana | 3000 | Monitoring dashboards |

---

## 16. Important Ports

The following are the default ports used by the services in this project.

| Service | Default Port | Purpose |
|---|---:|---|
| SSH | 22 | Remote server connection |
| Jenkins | 8080 | CI/CD dashboard |
| Django Application | 8000 | Web application |
| Prometheus | 9090 | Metrics collection |
| Grafana | 3000 | Monitoring visualization |
| Node Exporter | 9100 | Linux system metrics |
| PostgreSQL | 5432 | Database connection |

Only expose the necessary ports through AWS security groups. Restrict SSH and monitoring access to trusted IP addresses wherever possible.

---

## 17. Security and Configuration

- Sensitive credentials are maintained in `.env`.
- `.env` is excluded from GitHub using `.gitignore`.
- `.env.example` provides a sample configuration without actual credentials.
- Environment variables are passed to the Docker container during deployment.
- Docker persistent volumes protect database data during container replacement.
- AWS security groups control inbound network traffic.

### Production Considerations

For a production environment:

- Set `DEBUG=False`.
- Configure a secure Django `SECRET_KEY`.
- Set the correct `ALLOWED_HOSTS`.
- Configure HTTPS.
- Use a production-grade database where appropriate.
- Use a reliable transactional email service.
- Restrict access to Jenkins and monitoring dashboards.
- Schedule periodic cleanup tasks.

---

## 18. Learning Outcomes

Through this project, I gained practical experience in:

- Deploying Django applications on AWS EC2.
- Managing source code using Git and GitHub.
- Building automated CI/CD pipelines using Jenkins.
- Containerizing applications using Docker.
- Deploying Docker containers on Ubuntu servers.
- Managing persistent application data using Docker volumes.
- Configuring Linux-based cloud environments.
- Monitoring infrastructure using Prometheus.
- Visualizing server performance using Grafana.
- Understanding application deployment and monitoring workflows.

---

## 19. Live Application

**Application URL:**

```text
http://<EC2-PUBLIC-IP>:8000
```

Update the URL with the current EC2 public IP address when the application is running.

---

## 20. Author

**Shubham Kumar Singh**

B.Tech – Information Technology (2022–2026)

GitHub: [shubhamsingh161103](https://github.com/shubhamsingh161103)

Project: Alumni Portal – DevOps CI/CD Deployment
