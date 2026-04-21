# 🚀 OpnHire - Modern Job Searching Platform

[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.4-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Java](https://img.shields.io/badge/Java-17-orange.svg)](https://www.oracle.com/java/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-latest-blue.svg)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

OpnHire is a comprehensive, full-stack job searching platform designed to bridge the gap between talented job seekers and industry-leading recruiters. Built with a robust Java backend and a dynamic frontend, it offers seamless communication, secure authentication, and efficient job management.

---

## ✨ Key Features

- 🔐 **Secure Authentication**: Robust login and registration system using Spring Security and JWT.
- 👤 **Dual Profiles**: Dedicated interfaces and functionalities for both **Recruiters** and **Job Seekers**.
- 💼 **Job Management**: Recruiters can post, update, and manage job listings with ease.
- 📝 **Smart Applications**: Job seekers can apply to multiple jobs and track their application status.
- 💬 **Real-time Chat**: Integrated WebSocket-based messaging system for instant seeker-recruiter communication.
- 📁 **Cloud Storage**: Resume and document management powered by **AWS S3**.
- 📧 **Mail Service**: Automated email notifications for registrations and application updates.

---

## 🛠️ Tech Stack

### Backend
- **Framework**: Spring Boot 3.2.4
- **Language**: Java 17
- **Security**: Spring Security & JWT (Json Web Token)
- **Database**: JPA / Hibernate with MySQL (Local) & PostgreSQL (Production)
- **Messaging**: WebSockets (STOMP & SockJS)
- **File Storage**: Amazon S3 (AWS SDK v2)
- **Build Tool**: Maven

### Frontend
- **Template Engine**: Thymeleaf
- **Styling**: CSS3 (Responsive Design)
- **Real-time**: SockJS Client

---

## 🚀 Quick Start (Local Development)

### Prerequisites
- JDK 17 or higher
- MySQL Database
- Maven 3.x

### Setup Steps
1. **Clone the repository**
   ```bash
   git clone https://github.com/sardarbikram07/OpnHire_FullStack-job-searching-platform-.git
   cd OpnHire_FullStack
   ```

2. **Configure Database**
   Update `src/main/resources/application.properties` with your MySQL credentials:
   ```properties
   spring.datasource.url=jdbc:mysql://localhost:3000/opnhire
   spring.datasource.username=your_username
   spring.datasource.password=your_password
   ```

3. **Run the Application**
   ```bash
   ./mvnw spring-boot:run
   ```
   Access the app at: `http://localhost:8081`

---

## 🌐 Deployment (Render + AWS)

This project is configured for automated deployment on **Render**.

### Step 1: Database Setup
1. Create a PostgreSQL instance on Render.
2. Note the internal/external database URL.

### Step 2: AWS S3 Configuration
1. Create an S3 bucket (e.g., `opnhire-uploads`).
2. Generate IAM credentials (Access Key & Secret Key) with S3 Put/Get permissions.

### Step 3: Environment Variables
Configure the following in the Render dashboard:
- `SPRING_PROFILES_ACTIVE`: `prod`
- `JDBC_DATABASE_URL`: Your Render DB URL
- `AWS_ACCESS_KEY_ID`: Your AWS Key
- `AWS_SECRET_KEY`: Your AWS Secret
- `JWT_SECRET`: Random secure string
- `MAIL_USERNAME` / `MAIL_PASSWORD`: For notification services

---

## 📂 Project Structure

```text
OpnHire_FullStack/
├── src/
│   ├── main/
│   │   ├── java/com/opnhire/   # Backend Logic
│   │   └── resources/
│   │       ├── templates/      # Thymeleaf UI
│   │       └── static/         # CSS/JS Assets
├── Dockerfile                  # Containerization
├── pom.xml                     # Dependencies
└── render.yaml                 # Infrastructure as Code
```

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<p align="center">Made with ❤️ by <a href="https://github.com/sardarbikram07">Bikram Sardar</a></p>