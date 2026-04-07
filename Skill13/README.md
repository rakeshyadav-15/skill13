# Skill 13 - Deployment of Full-Stack Application

## Overview
This document covers deploying the Student Management System (Skill 12):
- **Backend**: Spring Boot packaged as a JAR file
- **Frontend**: React production build served via Spring Boot static folder or Nginx

---

## TASK 1: Generate React Production Build

Open CMD in the `frontend` folder and run:

```bash
npm run build
```

This creates a `build/` folder with optimized production files:
```
frontend/build/
  index.html
  static/
    css/  main.css
    js/   main.js
```

The build is minified, compressed, and optimized for production.

---

## TASK 2: Package Spring Boot as a JAR File

Open CMD in the `backend` folder and run:

```bash
mvn clean package -DskipTests
```

This creates a JAR file in the `target/` folder:
```
backend/target/StudentBackend-1.0-SNAPSHOT.jar
```

---

## TASK 3: Configure Environment Variables in React

Create a `.env` file in the frontend root:

```
REACT_APP_API_URL=http://localhost:8084
REACT_APP_NAME=Student Management System
```

In your React components, use:
```javascript
const API = process.env.REACT_APP_API_URL + '/students';
```

This allows switching from development to production URLs without code changes.

---

## TASK 4: Run the Backend JAR

```bash
cd backend/target
java -jar StudentBackend-1.0-SNAPSHOT.jar
```

Verify APIs are available:
- GET http://localhost:8084/students → should return JSON

---

## TASK 5: Deploy React Build

### Option A: Copy to Spring Boot Static Folder

Copy contents of `frontend/build/` to:
```
backend/src/main/resources/static/
```

Then rebuild and run the JAR. Spring Boot will serve the React app at:
```
http://localhost:8084
```

### Option B: Serve via Nginx

Install Nginx and copy build files:
```bash
# Copy build files to Nginx web root
xcopy /E /I frontend\build C:\nginx\html

# Start Nginx
cd C:\nginx
nginx
```

App accessible at: http://localhost:80

---

## TASK 6: Test the Deployed Application

Open browser and test:
```
http://localhost:8084         → React app served by Spring Boot
http://localhost:8084/students → Backend API returns JSON
```

Verify all operations work:
- ✅ Load student list
- ✅ Add new student
- ✅ Edit student
- ✅ Delete student

---

## Deployment Architecture

```
Browser (localhost:80 or 8084)
       |
       ↓
  Nginx / Spring Boot (serves React build)
       |
       ↓
  Spring Boot REST API (port 8084)
       |
       ↓
  H2 In-Memory Database
```
