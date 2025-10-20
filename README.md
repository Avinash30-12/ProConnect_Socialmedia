# 🧑‍💼 LinkedIn Clone – Full Stack Web Application

A full-stack **LinkedIn-like social networking platform** built with **Next.js**, **Node.js**, **Express.js**, and **MongoDB**.  
It allows users to create profiles, share posts, like, comment, connect with others, and export their profiles as PDFs.

---

## 🚀 Features

- 🔐 **User Authentication & Security**
  - Secure sign-up and login using **Crypto** for password encryption.
  - Session-based access protection and validation.

- 🧑‍💻 **User Profile Management**
  - Update user details, bio, and professional info.
  - Upload and update **profile pictures** using **Multer**.
  - Generate and download **profile PDFs** via **PDFKit**.

- 💬 **Post Interactions**
  - Create, edit, and delete posts.
  - Like, comment, and share posts in real time.
  - Dynamic feed updates for a smooth user experience.

- 🤝 **Connections**
  - Send, accept, or remove connection requests.
  - View connected users and their profiles.

- 🖥️ **Modern UI**
  - Responsive and fast **Next.js frontend**.
  - Clean, intuitive interface inspired by LinkedIn.

---

## 🧩 Tech Stack

**Frontend:** Next.js, React, CSS / Tailwind  
**Backend:** Node.js, Express.js  
**Database:** MongoDB  
**Authentication:** Crypto (password hashing & validation)  
**File Uploads:** Multer  
**PDF Generation:** PDFKit  
**Version Control:** Git & GitHub  

---

## ⚙️ Installation & Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/<your-username>/linkedin-clone.git
   cd linkedin-clone
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory and add:
   ```env
   MONGO_URI=your_mongodb_connection_string
   PORT=5000
   JWT_SECRET=your_secret_key
   ```

4. **Run the backend**
   ```bash
   npm run server
   ```

5. **Run the frontend**
   ```bash
   npm run dev
   ```

6. Visit the app at:
   ```
   http://localhost:3000
   ```

---

## 🧠 Project Structure

```
linkedin-clone/
│
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   └── server.js
│
├── frontend/
│   ├── pages/
│   ├── components/
│   ├── styles/
│   └── utils/
│
├── uploads/             # Profile pictures
├── package.json
└── README.md
```

---

## 🪄 Highlights

- Real-time interactions for a smooth user experience.
- Scalable REST API architecture following MVC pattern.
- Clean, modular codebase for easy maintenance and extension.
- Fully responsive UI that adapts across all devices.

---

## 📦 Future Enhancements

- Add chat or messaging feature using Socket.IO  
- Enable post image uploads  
- Add notifications and job posting modules  
- Improve feed algorithm  

---

## 🧑‍💻 Author

**Avinash Jha**  
