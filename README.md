# 🏥 Aarogya MediLab & Drug Store

<div align="center">

![Aarogya MediLab Banner](https://placehold.co/1200x350/087E8B/FFFFFF?text=Aarogya+MediLab+%26+Drug+Store)

### Your Trusted Healthcare & Medical Partner

A web-based MediLab and Drug Store Information Management System designed to simplify healthcare service information and support digital management of medical laboratory and pharmacy operations.

[🌐 Live Demo](https://medi-lab-drug-store-information-sys.vercel.app/) · [📖 Documentation](#-project-overview) · [⚙️ Installation](#-installation-and-setup)

</div>

---

## 📌 Project Overview

Aarogya MediLab & Drug Store Information System (MLDIS) is a web-based healthcare management application developed to provide a digital platform for medical laboratory and pharmacy services.

The project combines a modern frontend with a Java-based backend architecture to support communication between users, application services, and a centralized database.

The primary objective is to improve accessibility, simplify information management, and provide an efficient digital experience for healthcare-related operations.

## ✨ Key Features

- User-friendly and responsive interface
- Medical laboratory information management
- Drug store and medicine-related information
- Organized navigation between application sections
- Java Spring Boot backend architecture
- REST API-based frontend and backend communication
- MySQL database integration
- Structured backend using layered architecture

**Note:** Add individual features such as authentication, inventory management, billing, and laboratory booking to this list only after confirming that they are implemented and working.

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | Existing web application (Vite / TypeScript) |
| Backend | Java 21 |
| Backend Framework | Spring Boot |
| Build Tool | Maven |
| API Architecture | REST API |
| Database | MySQL |
| ORM | Spring Data JPA / Hibernate |
| Validation | Jakarta Validation |
| Version Control | Git & GitHub |
| Frontend Deployment | Vercel |
| Backend Deployment | To be configured |

## 🏗️ System Architecture

The application follows a client-server architecture.

1. The frontend provides the user interface.
2. REST APIs handle communication between the frontend and backend.
3. Java Spring Boot processes incoming requests.
4. The service layer handles application business logic.
5. The repository layer communicates with the MySQL database.
6. The backend returns responses to the frontend.

## 🔄 System Workflow Diagram

The following diagram illustrates the proposed full-stack architecture and request-processing workflow.

```mermaid
flowchart TD
    A([User]) --> B[Frontend Application]
    B --> C[React / TypeScript / Vite]
    C --> D[REST API Request]
    D --> E[Java Spring Boot Backend]

    E --> F[Controller Layer]
    F --> G[Service Layer]
    G --> H[Repository Layer]
    H --> I[(MySQL Database)]

    I --> H
    H --> G
    G --> F
    F --> J[JSON Response]
    J --> C
    C --> K[Display Result to User]

    style A fill:#087E8B,color:#fff
    style E fill:#287A45,color:#fff
    style I fill:#D18A24,color:#fff
```

### Backend Layer Architecture

```mermaid
flowchart TD
    A[Client Request] --> B[Controller]
    B --> C[Service]
    C --> D[Repository]
    D --> E[(MySQL Database)]

    E --> D
    D --> C
    C --> B
    B --> F[Client Response]

    subgraph Java Spring Boot
        B
        C
        D
    end
```

## 📂 Project Structure

The expected project structure is:

```text
Aarogya-MediLab-Drug-Store/
│
├── src/                         # Frontend source code
│   ├── components/
│   ├── pages/
│   └── assets/
│
├── public/
│
├── medilab-backend/             # Java Spring Boot backend
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── com/medilab/backend/
│   │       │       ├── controller/
│   │       │       ├── service/
│   │       │       ├── repository/
│   │       │       ├── entity/
│   │       │       ├── dto/
│   │       │       └── config/
│   │       │
│   │       └── resources/
│   │           └── application.properties
│   │
│   ├── pom.xml
│   └── mvnw
│
├── package.json
├── server.ts
├── vite.config.ts
├── index.html
└── README.md
```

*Note: The structure above is a reference. Adjust it to match your actual repository and Java package names.*

## 💻 Installation and Setup

Follow these steps to run the application locally.

### Prerequisites

Install the following software:

- Java Development Kit (JDK 21)
- IntelliJ IDEA or another Java IDE
- Apache Maven (or the included Maven wrapper)
- MySQL Server
- Node.js and npm
- Git

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### 2. Navigate to the project directory

```bash
cd Aarogya-MediLab-Drug-Store
```

### 3. Setup the frontend

Install frontend dependencies:

```bash
npm install
```

Start the frontend development server:

```bash
npm run dev
```

Open the local URL displayed in the terminal.

### 4. Setup the MySQL database

Start MySQL and create the project database:

```sql
CREATE DATABASE medilab_db;
```

Configure your database credentials in the backend environment or `application.properties`.

Example configuration:

```properties
server.port=8080

spring.datasource.url=${DB_URL:jdbc:mysql://localhost:3306/medilab_db}
spring.datasource.username=${DB_USERNAME:root}
spring.datasource.password=${DB_PASSWORD}

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Use your own MySQL password. Do not commit actual database credentials to GitHub.

### 5. Run the Java backend

Navigate to the backend directory:

```bash
cd medilab-backend
```

Run using Maven:

```bash
mvn spring-boot:run
```

Alternatively, on Windows:

```bash
mvnw.cmd spring-boot:run
```

The backend will run at:

```text
http://localhost:8080
```

### 6. Frontend and Backend Integration

The frontend communicates with the Java backend through REST API endpoints.

Example API base URL:

```text
http://localhost:8080/api
```

Make sure that CORS is configured correctly and that the frontend uses the actual backend API URL.

## 🔌 Backend API Modules

The following modules represent the intended backend scope. Update this section with the endpoints and modules actually completed in your implementation.

| Module | Description |
|---|---|
| Authentication | User login and access management |
| Medicine Management | Medicine information and stock |
| Patient Management | Patient information |
| Laboratory Management | Laboratory services and test records |
| Prescription Management | Prescription information |
| Billing Management | Sales and billing records |

## 🎯 Project Objectives

- Digitize medical laboratory and drug store information.
- Make healthcare-related information more accessible.
- Provide an organized and user-friendly platform.
- Develop a Java-based backend for application operations.
- Integrate a relational database for persistent data storage.
- Establish reliable communication between frontend and backend.

## 🔮 Future Enhancements

- Secure role-based authentication
- Online medicine ordering
- Advanced medicine inventory management
- Online appointment booking
- Laboratory test booking and reporting
- Admin dashboard and analytics
- Online payment integration
- PDF report and invoice generation
- Cloud deployment and backup

## 🚀 Live Application

Visit the deployed frontend application:

https://medi-lab-drug-store-information-sys.vercel.app/

*The live frontend URL does not necessarily mean that the separate Java backend is deployed or connected to the production application.*

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Commit your changes.
5. Submit a pull request.

## 📄 License

This project is developed for educational and academic purposes.

Add an appropriate open-source license if you intend to distribute the project under an open-source license.

---

<div align="center">

### ❤️ Aarogya MediLab & Drug Store

**Developed with dedication to digital healthcare management.**

</div>
