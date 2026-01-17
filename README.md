# Proctor Exam Platform 🛡️🎓

![Made with Node.js](https://img.shields.io/badge/Node.js-Backend-success)
![Made with React](https://img.shields.io/badge/React-Frontend-blue)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)
![Deploy](https://img.shields.io/badge/Demo-Vercel-black)

A full-stack **online examination platform** with **proctoring features** designed to conduct assessments securely.  
It supports exam creation and management, candidate test flow, and proctoring signals (camera/behavior checks) to reduce malpractice.

---

## ✨ Features

### Exam & User Flow
- Authentication with role-based access (Admin / Student)
- Create and manage exams (questions, timing, rules)
- Candidate test interface with timer and submission flow
- Admin dashboard for monitoring and reporting

### Proctoring Capabilities
- Webcam access checks and capture support
- Suspicious activity tracking (e.g., tab switch / focus loss)
- Evidence logging (snapshots/events)
- Session integrity signals

---

## 🧱 Tech Stack

**Frontend**
- React (Vite / CRA)
- Tailwind CSS / Bootstrap
- Axios / Fetch API

**Backend**
- Node.js + Express
- MongoDB (Mongoose)
- JWT Authentication

**Other**
- Socket.io / WebRTC
- Proctoring/media processing utilities

---

## 📁 Project Structure

```txt
proctor_exam_platform/
  client/        # Frontend (React)
  server/        # Backend (Node/Express)
  README.md
````

---

## ✅ Prerequisites

* Node.js (LTS recommended)
* MongoDB (local or Atlas)
* Git

---

## ⚙️ Installation & Setup

### 1) Clone the repository

```bash
git clone https://github.com/<your-username>/proctor_exam_platform.git
cd proctor_exam_platform
```

### 2) Install dependencies

#### Backend

```bash
cd server
npm install
```

#### Frontend

```bash
cd ../client
npm install
```

---

## 🔐 Environment Variables

Create a `.env` file inside `server/`:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

> Tip: Never commit `.env` to GitHub. Add it to `.gitignore`.

---

## ▶️ Running the Project

### Start Backend

```bash
cd server
npm run dev
# or
npm start
```

### Start Frontend

```bash
cd client
npm run dev
```

**Open in browser:**

* Frontend: `http://localhost:5173` (or `3000`)
* Backend: `http://localhost:5000`

---

## 🧪 Usage

### Admin

1. Log in as Admin
2. Create an exam → add questions → publish
3. Monitor candidates and proctoring logs
4. Review reports/evidence

### Student

1. Log in / Register
2. Join the exam
3. Allow webcam permissions
4. Attempt the test and submit

---

## 📸 Screenshots

> Add screenshots in an `assets/` folder and update the paths below.

![Dashboard](./assets/dashboard.png)
![Exam Screen](./assets/exam-screen.png)
![Proctoring Logs](./assets/proctoring-logs.png)

---

## 🌐 Live Demo

* Demo: [https://proctor-exam-platform.vercel.app](https://proctor-exam-platform.vercel.app)

---

## 🛠️ Troubleshooting

**Camera not working / permission blocked**

* Use HTTPS in production (browsers require HTTPS for camera access)
* Check browser permissions for camera/mic
* Prefer Chrome or Edge

**MongoDB connection error**

* Confirm `MONGO_URI` is correct
* If using MongoDB Atlas, allow your IP in Network Access

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a feature branch:

   ```bash
   git checkout -b feature/my-feature
   ```
3. Commit changes:

   ```bash
   git commit -m "Add: my feature"
   ```
4. Push your branch:

   ```bash
   git push origin feature/my-feature
   ```
5. Open a Pull Request

---

## 🙌 Acknowledgements

* Open-source libraries used in this project
* Contributors and testers

---

### ⭐ Support

If you find this project useful, consider starring the repo.
