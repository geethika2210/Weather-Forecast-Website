# 🌦️ Weather Forecast App

A Full-Stack Weather Forecast Application built using **React (Frontend)** and **Node.js + Express (Backend)**.
This application allows users to search for real-time weather information for any city.

---

## 🚀 Features

* 🌍 Search weather by city name
* 🌡️ Displays temperature
* ☁️ Shows weather conditions
* 💨 Wind speed information
* 📡 Real-time API integration
* 🔐 Secure API key using environment variables

---

## 🛠️ Tech Stack

### Frontend

* React
* HTML
* CSS
* JavaScript

### Backend

* Node.js
* Express.js
* REST API Integration

---

## 📂 Project Structure

```
weather-forecast-app/
│
├── backend/
│   ├── server.js
│   ├── package.json
│   ├── package-lock.json
│   └── .env (not uploaded to GitHub)
│
├── frontend/
│   ├── public/
│   ├── src/
│   ├── package.json
│   ├── package-lock.json
│   └── README.md
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```
git clone https://github.com/your-username/weather-forecast-app.git
```

---

### 2️⃣ Backend Setup

```
cd backend
npm install
```

Create a `.env` file inside the backend folder and add:

```
API_KEY=your_api_key_here
```

Start the backend server:

```
node server.js
```

---

### 3️⃣ Frontend Setup

Open a new terminal:

```
cd frontend
npm install
npm start
```

The frontend will start at:

```
http://localhost:3000
```

---

## 🔐 Environment Variables

This project uses environment variables to securely store API keys.

Before running the backend:

* Create a `.env` file
* Add your API key inside it
* Make sure `.env` is included in `.gitignore`

---

## 📌 Future Improvements

* Add weather icons
* Add 5-day weather forecast
* Improve UI/UX design
* Add loading animations
* Deploy to cloud platform

---

