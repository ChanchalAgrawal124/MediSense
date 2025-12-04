# Smart Emotion Analysis Web Platform for Healthcare & Education

A real-time **emotion detection and analytics platform** designed for **counselors, therapists, psychologists, teachers, and students**.  
Built using **React**, **Node.js**, **MongoDB**, and **Python (Flask)**, the system captures real-time emotions from webcam video with deep-learning models and provides detailed session analytics.

## ⭐ Key Features

### 👨‍⚕️ Doctor / Patient Module
Analyze patient emotions throughout consultations to better understand engagement and emotional reactions.

### 👩‍🏫 Teacher / Student Module
Monitor student attentiveness and emotional states during live classes.

### 🎥 Real-Time Emotion Detection
Processes webcam input using deep-learning models for instant emotion recognition.

### 📊 Interactive Analytics Dashboard
Displays emotion trends, engagement levels, and session insights with graphical visualizations.

### 🔐 Secure Authentication
Role-based login and registration for users such as doctors, patients, teachers, and students.

## 📂 Project Structure

```
backend/   → Node.js (Auth, DB, Session APIs)
frontend/  → React UI + Flask Server for Emotion Detection
```

## 🛠️ Prerequisites

Ensure the following are installed:

- **Node.js** (v16+ recommended)  
- **Python 3.8+**  
- **MongoDB** (local or cloud)

## 🚀 Getting Started

### 1. Clone the Repository
```bash
git clone <repo-url>
cd Advance-Emotion-Detection-WebApp-main
```

### 2. Install Dependencies

#### Backend (Node.js)
```bash
cd backend
npm install
```

#### Frontend (React + Flask)
```bash
cd ../frontend
npm install
pip install -r requirements.txt
```

## ⚙️ Environment Configuration

### Backend (`backend/.env`)
Set variables such as:
- MongoDB Connection URI  
- JWT Secret  
- Email service settings (if required)

### Frontend (`frontend/.env`)
Configure:
- API endpoints  
- Model paths (if applicable)

## ▶️ Run the Application

### 1. Start Node.js Backend (port 5000)
```bash
cd backend
npm start
```

### 2. Start Python Flask Server (port 5005)
```bash
cd ../frontend
python app.py
```

### 3. Start React Frontend (port 5173)
```bash
npm run dev
```

## 🌐 Access the Web App

Visit:

**http://localhost:5173**

## 🧩 How to Use

1. Register or log in using any available role.  
2. Start a live session with webcam access.  
3. View real-time emotion predictions.  
4. Browse detailed analytics on the dashboard.

## 🔎 Important Notes

- All three services (**Node.js**, **Flask**, **React**) must run simultaneously.  
- Flask handles real-time emotion detection—ensure it remains active.  
- MongoDB must be connected using the URI defined in `backend/.env`.
"# MediSense" 
