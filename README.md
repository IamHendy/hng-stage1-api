# Stage 1 DevOps API

## 📌 Project Description

This project is a simple REST API built using Node.js and Express, deployed on a Linux VPS with Nginx acting as a reverse proxy.

It demonstrates how a backend service is deployed in a production-like environment using:

* Node.js for API development
* PM2 for process management
* Nginx for reverse proxy
* Ubuntu VPS for hosting

---

## 🚀 How to Run Locally

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPO.git
cd YOUR_REPO
```

### 2. Install dependencies

```bash
npm install
```

### 3. Start the server

```bash
node server.js
```

The server will run on:

```
http://localhost:3000
```

---

## 📡 API Endpoints

### 1. GET /

Returns:

```json
{
  "message": "API is running"
}
```

---

### 2. GET /health

Returns:

```json
{
  "message": "healthy"
}
```

---

### 3. GET /me

Returns:

```json
{
  "name": "Hendrica Nasiminyu Ogema",
  "email": "puchhendy@gmail.com",
  "github": "https://github.com/IamHendy"
}
```

---

## 🌍 Live Deployment

Base URL:

```
https://hendyogema.mooo.com
```

Test endpoints:

* [https://hendyogema.mooo.com/](https://hendyogema.mooo.com/)
* [https://hendyogema.mooo.com/health](https://hendyogema.mooo.com/health)
* [https://hendyogema.mooo.com/me](https://hendyogema.mooo.com/me)

---

## ⚙️ Tech Stack

* Node.js
* Express.js
* Nginx (Reverse Proxy)
* Ubuntu Server
* PM2 Process Manager

---

## 📦 Notes

* Ensure the API runs on port 3000 internally
* Nginx must proxy requests to localhost:3000
* PM2 should be used to keep the service running
* All endpoints must return JSON with HTTP 200 status code
