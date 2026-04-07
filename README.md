# 🚀 MERN App Deployment Guide (Vercel + Backend)

This guide explains how to deploy a MERN (MongoDB, Express, React, Node.js) app using Vercel for frontend and a separate service for backend.

---

## 📌 Project Structure

/project-root
  ├── client   # React frontend
  ├── server   # Node/Express backend
  └── README.md

---

## ⚙️ Prerequisites

- Node.js installed
- MongoDB Atlas database
- GitHub repository
- Vercel account

---

## 🔥 Step 1: Deploy Backend

Vercel does NOT support full Express servers, so deploy backend separately.

Use:
- Render (recommended)
- Railway
- Cyclic

### Setup

Create `.env` in `/server`:

PORT=5000  
MONGO_URI=your_mongodb_connection  
JWT_SECRET=your_secret  

Enable CORS:

```js
app.use(cors({
  origin: "https://your-frontend.vercel.app",
  credentials: true
}));
