# Simple User Signup & Login Application

### Introduction

Welcome to this full-stack user authentication application. This project was built from the ground up to serve as a practical example of a secure, modern web application. It features a Python backend powered by the Flask framework and a dynamic, user-friendly frontend built with standard HTML, CSS, and JavaScript.

**Project created by Mohd Azam Uddin.**

---
## What is this App?

This application provides a fundamental user authentication system. Its core purpose is to allow new users to create a secure account and for existing users to sign in. It serves as a solid foundation for any web application that requires user management.

**Key Features:**
* Secure user registration with password hashing.
* User login and a personalized welcome dashboard.
* A clean, responsive user interface.

---
## How It Was Built - The Journey

This project started with a simple goal: create a functional signup system. The process evolved as we tackled common development challenges.

#### 1. The Initial Backend
The first version of the application was a simple **Flask** server, storing user data in a `users.json` file. This approach quickly led to an **"Internal Server Error"** due to file permission issues and the risk of data corruption.

#### 2. Upgrading to a Real Database
To fix the errors and make the application more stable, the backend was upgraded to use a proper **SQLite** database. The `Flask-SQLAlchemy` library was used to manage the database, which solved all the data storage problems.

#### 3. Building the Frontend
The user interface was built with standard **HTML**, **CSS**, and **vanilla JavaScript**. A simple **Node.js/Express** server is used to serve the `index.html` file and manage the local development environment.

---
## Containerization with Docker

To ensure the application runs reliably in any environment, it has been fully containerized using Docker.

#### What is Containerization?
Imagine a standardized shipping container that holds not just your application's code, but also the specific version of Python or Node.js it needs, all the required libraries, and the necessary system settings. This "box" can be run on any machine that has Docker installed, guaranteeing that the app will work the same way for a developer, a tester, or in a production environment. This solves the classic "it works on my machine" problem.

#### Creating the Dockerfiles
A `Dockerfile` is a blueprint for building a container image. This project uses two separate `Dockerfile`s.

* **Backend Dockerfile (`backend/Dockerfile`)**
  This file creates an optimized Python environment, installs the dependencies from `requirements.txt`, and configures the application to be run by a production-ready Gunicorn server.
  ```dockerfile
  FROM python:3.10-slim as builder
  WORKDIR /app
  RUN apt-get update && apt-get install -y build-essential
  COPY requirements.txt .
  RUN pip install --no-cache-dir -r requirements.txt
  FROM python:3.10-slim
  WORKDIR /app
  COPY --from=builder /usr/local/lib/python3.10/site-packages /usr/local/lib/python3.10/site-packages
  COPY . .
  CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
  ```

* **Frontend Dockerfile (`frontend/Dockerfile`)**
  This file creates a lightweight Node.js environment, installs the Express server dependency, and starts the server to serve the `index.html` file.
  ```dockerfile
  FROM node:18-alpine
  WORKDIR /app
  COPY package*.json ./
  RUN npm install
  COPY . .
  EXPOSE 3000
  CMD ["npm", "start"]
  ```

#### Running Locally with Docker Compose
To manage both the frontend and backend containers together, we use `docker-compose`. This tool reads a `docker-compose.yml` file to start, stop, and connect all the application's services with a single command.

* **Docker Compose Commands**
  * **Start the application:** This command builds the images if they don't exist and starts the containers.
    ```bash
    docker-compose up --build
    ```
  * **Stop the application:** This command stops and removes the containers and network.
    ```bash
    docker-compose down
    ```
  * **Check running containers:** This command lists all currently running containers.
    ```bash
    docker ps
    ```
  * **View logs:** This command shows the logs for a specific service (e.g., the backend).
    ```bash
    docker-compose logs -f backend
    ```

---
## Technologies & Dependencies Used

* **Backend**: Python, Flask, Flask-SQLAlchemy, Flask-CORS, Gunicorn
* **Frontend**: HTML5, CSS3, Vanilla JavaScript, Node.js, Express.js
* **Containerization**: Docker, Docker Compose

---
## How to Run Locally

The recommended way to run this application is with Docker Compose, as it handles both the frontend and backend setup automatically.

1.  Clone this repository.
2.  Ensure Docker and Docker Compose are installed and running.
3.  From the project's root directory, run the command:
    ```bash
    docker-compose up --build
    ```
4.  Access the application in your web browser at `http://localhost:3000`.

---
## Final Project Structure
```
.
├── backend/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
└── frontend/
    ├── index.html
    ├── server.js
    ├── package.json
    └── Dockerfile
├── docker-compose.yml
└── README.md
```