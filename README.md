# Screenova
 Digital wellness and social media addiction analyzer - Screen time tracker and detox manager
# 🌿 Screenova — Digital Wellness System

> **SE IT-B | Semester 4 Mini Project | AY 2025–26**
> Rajiv Gandhi Institute of Technology (RGIT), Mumbai

---

> ⚡ *Vibe coded for our college Sem 4 Mini Project — built as a group of four.*

---

## 👥 Team

| Name | Role |
|---|---|
| Shreeharsha Rumade | Developer |
| Janhavi Sonavane | Developer |
| Nikita Santra | Developer |
| Shravani Shirude | Developer |

---

## 📌 What is Screenova?

Screenova is a web-based digital wellness tracker built to help students become more aware of their screen habits. Users can log daily app usage, get an addiction severity rating, view a personalised digital health score, and set detox goals — all running on a lightweight Flask backend with zero external databases.

---

## 🛠️ Tech Stack

| Layer | Tool Used |
|---|---|
| Backend | Python (Flask) |
| Frontend | HTML5, CSS3, JavaScript |
| Templating | Jinja2 |
| Data Visualisation | Chart.js 4.4.1 |
| Storage | JSON flat files |
| Background Alerts | Service Worker (sw.js) |

---

## 🧠 Programming Approaches Used

**Procedural** — utility functions like `load_json()`, `save_json()`, `get_addiction_level()` and `get_health_score()` handle all core logic in a step-by-step flow.

**Object-Oriented** — Flask's `app` object and `@app.route` decorators structure the server; the `session` dictionary manages user state across requests.

**Event-Driven** — the frontend reacts to user actions via `onclick`, `oninput`, and `fetch()` AJAX calls; `setInterval()` keeps the UI live without page reloads.

---

## ✨ Key Features

- **Screen Time Logging** — manually track daily usage per app
- **Addiction Level Detection** — real-time severity rating as you type minutes
- **Digital Health Score** — a custom wellness score out of 100
- **Analytics Dashboard** — weekly trends visualised with Chart.js
- **Detox Mode** — set daily app limits and get alerts when you hit them
- **Wellness Chatbot** — personalised tips based on your actual usage data
- **Push Notifications** — background alerts via Service Worker even when the tab is closed

---

## ▶️ How to Run

```bash
# Step 1 — Clone this repo
git clone https://github.com/shreeharshavkrumade-ops/Screenova.git
cd Screenova

# Step 2 — Install Flask
pip install flask

# Step 3 — Start the app
python app.py

# Step 4 — Open in your browser
http://127.0.0.1:5000
```

> Make sure Python 3.x is installed before running.

---

## 📁 Project Structure
screenova_project/

├── app.py                  # Main Flask backend

├── users.json              # Registered user data

├── usage.json              # Daily screen time logs

├── detox_limits.json       # Per-user detox limits

├── static/

│   ├── style.css

│   ├── script.js

│   └── sw.js               # Service Worker for push notifications

└── templates/

├── home.html

├── login.html

├── register.html

├── dashboard.html

├── usage.html

├── analytics.html

├── detox.html

└── chatbot.html
