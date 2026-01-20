# 🌍 GlobalNexus Backend

GlobalNexus Backend is a secure and scalable REST API built with **Node.js, Express, MongoDB, and Firebase Admin SDK**.  
It powers the GlobalNexus platform, enabling users to manage exports, browse global products, and import products into their personal inventory with real-time updates and secure authentication.

---

## 🚀 Features

- 🔐 Firebase Authentication (JWT verification)
- 📦 Product Management (Exports & Imports)
- 🔎 Search products by name
- 🆕 Latest products feed
- 👤 User-based access control
- 🗄 MongoDB Atlas integration
- 🌐 CORS-enabled REST API
- ⚡ Fast and scalable Express server

---

## 🛠 Tech Stack

- Node.js
- Express.js
- MongoDB (Atlas)
- Firebase Admin SDK
- dotenv
- CORS

---


## 📁 Project Structure

```text
GlobalNexus-Backend/
│
├── index.js                # Entry point
├── package.json            # Dependencies and scripts
├── package-lock.json       # Dependency lock file
├── .env                    # Environment variables (Private)
├── .gitignore              # Ignored files
├── firebase-adminSdk.json  # Firebase credentials (❌ DO NOT COMMIT)
└── README.md               # Documentation

```

## 🔐 Environment Variables

Create a `.env` file in the root directory:

```env
DB_USER=your_mongodb_username
DB_PASSWORD=your_mongodb_password
PORT=5000
```
### ⚠️ Important:
Never commit ```firebase-adminSdk.json``` or ```.env```files to GitHub.

---

### 🔥 Firebase Setup
 1 . Go to Firebase Console

 2 . Create a project

 3 . Generate a Service Account Key
 
 4 . Save it as:

 ```
 firebase-adminSdk.json
 ```
5 . Add this file to .gitignore
 ```
firebase-adminSdk.json
.env
 ```

 ### 📦 Install Dependencies
 
 ```
 npm install

 ```
 Server will run on:
 ```
http://localhost:5000

 ```

 ### 🛡 Security

- Firebase ID tokens are verified using firebase-admin

- Email-based access validation

- MongoDB ObjectId protection

- Environment variables for secrets

### 📄 License

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)  
See the [LICENSE](LICENSE) file for details.

### 👨‍💻 Author

**MD. Reazul Hasan**  
[![GitHub](https://img.shields.io/badge/GitHub-%40Reazul87-black?logo=github)](https://github.com/Reazul87)
