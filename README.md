<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:0ea5e9&height=180&section=header&text=devtalkers&fontSize=42&fontColor=ffffff&animation=fadeIn" alt="devtalkers Banner" /></p>

<div align="center">

# 🚀 devtalkers

A full-stack Q&A platform for developers to ask, share, and discuss technical questions.

</div>

<div align="center">

## 🛠️ Tech Stack & Repo Stats

<div style="display: inline-flex; gap: 10px; flex-wrap: wrap; justify-content: center;">
  <img src="https://img.shields.io/github/languages/top/xn-coder/devtalkers?style=for-the-badge&color=1e3a8a" alt="Top Language">
  <img src="https://img.shields.io/github/languages/count/xn-coder/devtalkers?style=for-the-badge&color=0ea5e9" alt="Language Count">
  <img src="https://img.shields.io/github/license/xn-coder/devtalkers?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/github/stars/xn-coder/devtalkers?style=for-the-badge" alt="Stars">
  <img src="https://img.shields.io/github/forks/xn-coder/devtalkers?style=for-the-badge" alt="Forks">
</div>

</div>

<br>

<div align="center">

## 📖 Overview

**DevTalkers** is a full-stack Question & Answer web platform where users can ask technical questions, provide answers, browse topics by tags, and manage their profiles. The system follows a classic CRUD architecture with authentication, authorization, and AI chat integration.

The repository contains a **TypeScript/Angular frontend** and a **Java/Spring Boot backend**, communicating via a secured REST API.

</div>

<br>

<div align="center">

## 🏗️ Architecture & API Routes

### Project Structure

<div style="display:inline-block; max-width:600px;">

**Frontend (`src/`)** – Angular 17 standalone components, Bootstrap 5 styling, RxJS state management, and HttpClient with JWT interceptors.

```mermaid
graph TD
    subgraph Frontend
        A[App Component] -->|Routes| B[Nav-Bar]
        A -->|Routes| C[Home]
        A -->|Routes| D[Questions]
        A -->|Routes| E[Profile]
        A -->|Routes| F[AI Chat]
        A -->|Routes| G[Login/Signup]
    end

    subgraph Backend
        H[Spring Boot] -->|REST API| I[MySQL]
        H -->|JWT Auth| G
    end

    C -->|HttpClient| H
    D -->|HttpClient| H
    E -->|HttpClient| H
    F -->|HttpClient| H
```

</div>

### Key API Routes (18 Routes)

| Route | Auth | Description |
|-------|------|-------------|
| `/login` | No | User login |
| `/signup` | No | Register new account |
| `/home` | Yes | Dashboard |
| `/questions` | Yes | Browse all questions |
| `/question/:id` | Yes | View single question |
| `/ask-question` | Yes | Post new question |
| `/tags` | Yes | Browse tags |
| `/profile/:id` | Yes | User profile |
| `/users` | Yes | User list |
| `/aichat` | Yes | AI chat integration |
| `/aichat/:id` | Yes | AI chat by ID |
| `/add-tag` | Yes | Add new tag |
| `/search/:query` | Yes | Search questions |
| `/saves` | Yes | Saved questions |
| `/temp` | No | Temporary page |

</div>

<br>

<div align="center">

## 📦 Installation & Setup

### Prerequisites

- **Node.js** (compatible with Angular 17) + npm
- **Java JDK 17** + Maven
- **MySQL** database server
- **Git**

### Frontend Setup

```bash
# 1. Clone the repository
git clone https://github.com/xn-coder/devtalkers.git
cd devtalkers

# 2. Install dependencies
npm install

# 3. Start development server (port 4200)
npm start
```

### Backend Setup

```bash
# 1. Navigate to backend
cd backend

# 2. Run with Maven wrapper
./mvnw spring-boot:run

# Alternative: Run via Docker
docker build -t devtalker .
docker run -p 8080:8080 devtalker
```

### Environment Configuration

**Backend** (`backend/.env`):
- Database connection URL, username, password
- JWT secret key
- Server port configuration

**Frontend** (`src/environments/`):
- `environment.ts`: `apiUrl: 'http://localhost:8080/api/'` (development)
- `environment.prod.ts`: `apiUrl: 'https://xncoder.onrender.com/api/'` (production)

**Frontend Dotenv Loading**:
- `src/load-env.js` reads `.env` file at runtime and injects vars into `process.env`

</div>

<br>

<div align="center">

## 🛠️ Available Scripts

| Operation | Frontend Command | Backend Command |
|-----------|-----------------|-----------------|
| Install deps | `npm install` | `./mvnw install` |
| Development server | `npm start` | `./mvnw spring-boot:run` |
| Production build | `npm run build` | `./mvnw package` |
| Unit tests | `npm test` | `./mvnw test` |
| Docker build | N/A | `docker build -t devtalker .` |
| Docker run | N/A | `docker run -p 8080:8080 devtalker` |

</div>

<br>

<div align="center">

## 📸 Screenshots & Previews

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; max-width: 800px; justify-content: center;">

  ![Preview](src/assets/pixelcut-export.jpeg)
  ![Preview](src/assets/profile.png)
  ![Preview](src/assets/bronze.png)
  ![Preview](src/assets/silver.png)
  ![Preview](src/assets/gold.png)

</div>

</div>

<br>

<div align="center">

## 📂 Directory Overview

### Frontend Structure (`src/`)

```mermaid
treegraph TB
    src
        app
            components
                add-tags
                aichat
                ask-questions
                home
                login
                nav-bar
                popup
                profile-activity
                profile-body
                profile-info
                profile-saves
                profile-settings
                profile
                question-answer
                questions
                saves
            app.module.ts
            app-routing.module.ts
            app.component.ts
            environments
                env.ts
                env.prod.ts
            styles.css
            index.html
            main.ts
        angular.json
        package.json
        tsconfig.json
        tsconfig.app.json
        tsconfig.spec.json
        .editorconfig
        .gitignore
```

### Backend Structure (`backend/`)

```mermaid
treegraph TB
    backend
        src
            main
                java
                    com.xncoder.devtalker
                        Controllers
                            AuthenticationController.java
                            AnswerController.java
                            ChatController.java
                            QuestionsController.java
                            TagController.java
                            UserController.java
                        Models
                            Answer.java
                            Question.java
                            Tag.java
                            User.java
                        DTO
                            AllQuestionDTO.java
                            AnswerDTO.java
                            QuestionDTO.java
                            TagDTO.java
                        Repositories
                            AnswerRepo.java
                            AuthenticationRepo.java
                            QuestionsRepo.java
                            TagRepo.java
                            UserRepo.java
                        SecurityConfig.java
                        JwtSecurity.java
                        AccessCorsFilter.java
                        DevtalkerApplication.java
                resources
                    application.properties
                    image.txt
        pom.xml
        Dockerfile
        .env
        .gitattributes
        .gitignore
        .mvn/wrapper/maven-wrapper.properties
        mvnw
        mvnw.cmd
```

</div>

<br>

<div align="center">

## 🔐 Authentication & Security

- **JWT Tokens**: `io.jsonwebtoken:jjwt:0.9.1` for secure stateless authentication
- **Spring Security**: Filter-based security chain with CORS configuration
- **Password Encoding**: BCryptPasswordEncoder for secure password storage
- **CORS**: Configured to allow frontend origin during development

## 🐳 Docker Deployment

Multi-stage build using Maven and OpenJDK 17 slim:

```bash
docker build -t devtalker .
docker run -p 8080:8080 devtalker
```

Production API URL: `https://xncoder.onrender.com`

</div>

<br>

<div align="center">

## 📄 License

This project is licensed under the **MIT License**.

</div>

<br>

<div align="center">

**💡 Made with ❤️ by the devtalkers community**

</div>

<!-- readme-builder:fingerprint=810a2f83053a3f57 -->
