# CrisisSync Backend

Backend service for **CrisisSync** – an AI-powered emergency response platform designed to help hotels respond quickly to guest emergencies.

---

## 🚀 Overview

The backend is responsible for:

- Handling REST API requests from the frontend
- Processing emergency (SOS) requests
- Managing user authentication with Firebase
- Validating incoming data
- Connecting AI services
- Returning JSON responses to the frontend

---

## 🛠 Tech Stack

- Node.js
- Express.js
- Firebase Authentication
- Firebase Firestore / Realtime Database
- REST APIs
- JavaScript
- Git & GitHub

---

## ⚙ Features

- Secure REST API endpoints
- Firebase Authentication
- SOS request processing
- Real-time emergency updates
- AI integration support
- JSON-based request & response handling
- Error handling and validation

---

## 📂 Project Structure

```
backend/
│── routes/
│── controllers/
│── middleware/
│── config/
│── services/
│── app.js
│── package.json
```

---

## 🔄 API Workflow

```
Guest presses SOS
        │
        ▼
Frontend (React / Next.js)
        │
        ▼
POST /api/sos
        │
        ▼
Express Backend
        │
        ▼
Validate Request
        │
        ▼
Firebase Authentication
        │
        ▼
Store Emergency Data
        │
        ▼
Return JSON Response
```

---

## 👨‍💻 My Contribution

My primary responsibilities included:

- Designing and implementing backend REST APIs
- Building API routes using Express.js
- Integrating Firebase Authentication
- Handling request validation
- Connecting frontend requests with backend services
- Returning structured JSON responses
- Debugging backend issues and API integrations
- Collaborating on AI integration with Gemini

---

## 📚 What I Learned

Through this project I gained practical experience in:

- Backend Development
- REST API Design
- Express.js
- Firebase Authentication
- API Integration
- Client-Server Communication
- Debugging
- Git Workflow

---

## 🎯 Future Improvements

- Role-based authentication
- Push notifications
- Better logging & monitoring
- Dashboard analytics
- Database optimisation
- Unit & integration testing

---

Developed as part of the **CrisisSync** project.
