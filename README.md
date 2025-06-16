````markdown
# 🧠 Smart Interview Prep

AI-powered full-stack MERN app for personalized interview preparation.

---

## 🚀 Overview

Smart Interview Prep is a dynamic, intelligent prep tool built to help users master job interviews efficiently. Powered by **Google's Gemini API**, this app generates **custom job-specific questions and answers**, offers **AI explanations**, and provides space to **pin content** and **take notes** — all wrapped in a clean, responsive UI.

---

## 🎯 Features

- ✨ **AI-Generated Questions & Answers**  
  Personalized interview content using Gemini API.

- 📌 **Pin Key Content**  
  Save important Q&A or explanations for quick review.

- 📝 **Note Taking**  
  Write your own notes alongside AI content.

- 🔍 **Smart AI Explanations**  
  Get follow-up explanations or deeper dives instantly.

- 🔐 **JWT Authentication**  
  Secure login and session management.

- 🗃️ **MongoDB Storage**  
  Store user data, pinned items, and notes securely.

- 🌈 **TailwindCSS UI**  
  Beautiful, responsive UI with minimal effort.

- 🧑‍💻 **Role-Based Session Flows**  
  Admin/user logic built-in for scalable access control.

---

## 🛠️ Tech Stack

- **Frontend**: React, Tailwind CSS
- **Backend**: Node.js, Express.js
- **Database**: MongoDB
- **Authentication**: JWT (JSON Web Tokens)
- **AI**: Gemini API (by Google)

---

## 🚧 Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/anan328/smart-interview-prep.git
cd smart-interview-prep
````

### 2. Install dependencies

```bash
# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### 3. Environment variables

Create a `.env` file in both `/server` and `/client` directories with the following keys:

#### Server (`/server/.env`):

```
MONGODB_URI=your_mongo_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key
```

#### Client (`/client/.env`):

```
VITE_API_URL=http://localhost:5000
```

### 4. Run the app

```bash
# Start server
cd server
npm run dev

# Start client
cd ../client
npm run dev
```

---

## 📂 Folder Structure (Simplified)

```
smart-interview-prep/
├── client/        # React frontend
├── server/        # Express backend
└── README.md
```

---

## 💡 Future Ideas

* AI mock interviews (live)
* Export notes to PDF
* Resume analyzer + job matcher

---

## 🧑‍💻 Author

Built by [Anaan](https://github.com/anan328)
Pull requests, ideas, and feedback are welcome!

---