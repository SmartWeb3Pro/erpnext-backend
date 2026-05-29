

````md
<div align="center">
  <img src="docs/public/frappe-docker.png" alt="ERPNext Backend" width="90" />
  <h1>ERPNext Backend (Docker + REST API)</h1>
  <p>Backend infrastructure for ERPNext used with external frontend applications (React / Next.js / Vue)</p>
</div>

---

## 🧠 What is this?

This repository provides a **ready-to-use backend system** based on:

- ERPNext (Full ERP system)
- Frappe Framework (Backend engine)
- MariaDB (Database)
- Redis (Queue & caching)
- REST API (Frontend integration)

👉 This project is ONLY backend.  
👉 Frontend must be built separately (React / Next.js / Vue).

---

## ⚙️ Architecture

```text
Frontend (React / Next.js / Vue)
        ↓
REST API (HTTP Requests)
        ↓
ERPNext Backend (this repo)
        ↓
MariaDB + Redis
````

---

## 🌐 Base URL

```text
http://localhost:8080
```

---

## 🚀 Quick Start

### 1. Clone repository

```bash
git clone https://github.com/your-repo/frappe_docker
cd frappe_docker
```

---

### 2. Start backend

```bash
docker compose -f pwd.yml up -d
```

---

### 3. Open system

```text
http://localhost:8080
```

Login:

* Username: Administrator
* Password: admin

---

## 🔐 Authentication (VERY IMPORTANT)

ERPNext uses API Key authentication for external apps.

### Format:

```http
Authorization: token API_KEY:API_SECRET
```

### Generate API Key:

Inside ERPNext:

```
User → Administrator → Settings → API Access
```

---

## 📡 API Endpoints

All data is accessed via REST API:

### Base pattern:

```text
/api/resource/<DocType>
```

---

### Examples:

#### Projects

```text
GET /api/resource/Project
```

#### Customers

```text
GET /api/resource/Customer
```

#### Items

```text
GET /api/resource/Item
```

#### Create Project

```text
POST /api/resource/Project
```

---

## 🧪 Example Frontend Integration

```js
const BASE_URL = "http://localhost:8080";

fetch(`${BASE_URL}/api/resource/Project`, {
  method: "GET",
  headers: {
    "Authorization": "token API_KEY:API_SECRET"
  }
})
  .then(res => res.json())
  .then(data => console.log(data));
```

---

## 📦 Main Features

* Full ERP backend system
* Ready REST API for frontend apps
* Docker-based deployment
* Scalable architecture
* Multi-service setup (DB + Redis + workers)

---

## 📁 Project Structure

```bash
frappe_docker/
├── compose.yaml
├── pwd.yml
├── docker-bake.hcl
├── development/
├── overrides/
├── docs/
├── resources/
├── images/
└── README.md
```

---

## ⚠️ Important Notes

* This repo contains ONLY backend infrastructure
* No frontend included
* No production data included
* Each deployment must create its own ERPNext site
* Do NOT commit database volumes or secrets

---

## 🧩 How Frontend Connects

Frontend must:

1. Send HTTP requests to API
2. Use API Key authentication
3. Consume JSON responses
4. Handle CORS if needed

---

## 🔥 Example Flow

```text
User clicks button (Frontend)
        ↓
Frontend sends API request
        ↓
ERPNext processes request
        ↓
Database returns data
        ↓
Frontend displays result
```

---

## 🔗 Useful API Patterns

```text
/api/resource/Project
/api/resource/Task
/api/resource/Customer
/api/resource/Sales Invoice
/api/method/login
```

---

## 👨‍💻 Intended Use

This backend is designed for:

* SaaS platforms
* ERP systems
* Custom dashboards
* Business automation tools
* External frontend applications

---

## 🔗 Related Projects

* [https://github.com/frappe/frappe](https://github.com/frappe/frappe)
* [https://github.com/frappe/erpnext](https://github.com/frappe/erpnext)
* [https://github.com/frappe/bench](https://github.com/frappe/bench)

---

## 📄 License

MIT License

```


