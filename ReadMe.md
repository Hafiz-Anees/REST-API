# 🚀 how to create a Django REST API 

A full-stack backend project built using **Django REST Framework (DRF)** that provides a RESTful API for managing items. This project demonstrates how to build, test, and deploy APIs and connect them with a separate frontend.

---

## 📌 Project Overview

This project is a simple **Item Management System API** where users can:

- 📥 Add new items  
- 📤 Retrieve items  
- 🗄️ Store data in a database  
- 🌐 Access API endpoints publicly  

It follows a **modern architecture** where the backend (API) is completely separate from the frontend.

---

## 🧠 How It Works

Frontend (HTML/JS / Flutter / React)
↓
HTTP Request
↓
Django REST API (DRF)
↓
Database (SQLite)
↓
JSON Response
↑
Frontend displays data


---

## 🛠️ Technologies Used

- **Python**
- **Django**
- **Django REST Framework (DRF)**
- **SQLite**
- **django-cors-headers**
- **JavaScript (Fetch API)**

---

## ⚙️ Features

- ✅ REST API (GET, POST)
- ✅ JSON-based communication
- ✅ Serializer for data conversion
- ✅ Database integration
- ✅ CORS enabled (frontend-backend communication)
- ✅ Deployed on PythonAnywhere

---

## 🔗 Live API

👉 **API Endpoint:**

[https://yourusername.pythonanywhere.com/api/items/](https://yourusername.pythonanywhere.com/api/items/)



---

## 📦 API Usage

### 🔹 GET Request (Fetch Data)

```bash
GET /api/items/

{
  "name": "Django",
  "description": "Web framework"
}
```

### Testing the API using JavaScript Fetch:

```javascript
fetch('https://yourusername.pythonanywhere.com/api/items/')
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error('Error:', error));
```
