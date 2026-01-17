# Proctor Exam Platform 🛡️🎓

![Made with Node.js](https://img.shields.io/badge/Node.js-Backend-success)
![Made with React](https://img.shields.io/badge/React-Frontend-blue)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

A full-stack **online examination platform** with **proctoring features** designed to help conduct assessments securely.  
It includes exam creation/management, candidate test flow, and proctoring signals (camera/behavior checks) to reduce malpractice.

> If you’re building a cheating-resistant exam system (college/placement/mock tests), this project is a strong starting point.

---

## ✨ Features

### Exam & User Flow
- User authentication (Admin / Student)
- Create & manage exams (questions, timing, rules)
- Candidate test interface (timer, submission, result)
- Dashboard for monitoring & reporting

### Proctoring (typical capabilities)
- Webcam capture / camera access checks
- Suspicious activity logging (e.g., tab switch / focus loss)
- Snapshot/event evidence generation
- Session integrity signals

> Note: Exact proctoring checks depend on your implementation. Update this list according to your code.

---

## 🧱 Tech Stack

**Frontend**
- React (Vite / CRA)
- Tailwind CSS / Bootstrap *(update based on your project)*
- Axios / Fetch API

**Backend**
- Node.js + Express
- MongoDB (Mongoose)
- JWT Authentication

**Other**
- Socket.io / WebRTC 
- Media processing / Proctoring library 

---

## 📁 Project Structure (example)

```txt
proctor_exam_platform/
  client/        # Frontend (React)
  server/        # Backend (Express/Node)
  README.md
````

> Adjust this section if your folder names differ.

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

Create a `.env` file inside `server/` (or wherever your backend config reads env variables):

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key
CLIENT_URL=http://localhost:5173
```

> Add/remove variables based on your actual code (mail, cloud storage, socket, etc.).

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

Now open:

* Frontend: `http://localhost:5173` (or `3000`)
* Backend: `http://localhost:5000`

---

## 🧪 Usage Examples

### Admin

1. Login as Admin
2. Create an exam → add questions → publish
3. Monitor candidates & proctoring logs
4. Review report/evidence

### Student

1. Login/Register
2. Join exam
3. Allow webcam permissions
4. Attempt test and submit

---

## 📸 Screenshots / Demo

Add screenshots here (recommended):

```md
![Dashboard](./assets/dashboard.png)
![Exam Screen](./assets/exam-screen.png)
![Proctoring Logs](./assets/proctoring-logs.png)
```

Live demo (optional):

* Demo URL: `<add-link-here>`

---

## 🛠️ Troubleshooting

**Camera not working / permission blocked**

* Use HTTPS for deployment (required by most browsers for camera access)
* Ensure browser permissions allow camera/mic
* Try Chrome/Edge

**MongoDB connection error**

* Verify `MONGO_URI` is correct
* Ensure IP is allowed in MongoDB Atlas network settings

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repo
2. Create a branch:

   ```bash
   git checkout -b feature/my-feature
   ```
3. Commit changes:

   ```bash
   git commit -m "Add: my feature"
   ```
4. Push to your fork:

   ```bash
   git push origin feature/my-feature
   ```
5. Create a Pull Request

Please keep PRs small and include clear descriptions/screenshots when applicable.

---

## 🙌 Acknowledgements

* Open source libraries used in the project
* Contributors & testers

---

### ⭐ If you find this useful

Consider starring the repo to support the project.

