# Campus Pay 💳

[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black?style=for-the-badge&logo=vercel)](https://campus-pay-omega.vercel.app)
[![React](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-blue?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js%20%2B%20Express-green?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)

**Campus Pay** is a sophisticated, full-stack digital payment and management ecosystem designed for modern educational institutions. It streamlines transactions, role-based access control, and campus-wide financial tracking into a single, seamless platform.

---

## 🚀 Live Demo
*   **Web Application**: [https://campus-pay-omega.vercel.app](https://campus-pay-omega.vercel.app)
*   **Backend API**: [https://campus-pay-backend.onrender.com](https://campus-pay-backend.onrender.com)

---

## ✨ Key Features

### 🏦 Financial Ecosystem
*   **QR-Based Transactions**: Secure and instant payments within the campus using dynamic QR code generation and scanning.
*   **Role-Based Dashboards**: Tailored experiences for Students, Faculty, and Admin.
*   **Real-time Analytics**: Interactive charts and data visualization for tracking expenditures and balances.

### 🛡️ Security & Authentication
*   **Multi-Auth System**: Support for traditional Email/Password and Google OAuth integration.
*   **FIDO2 Support**: Implementation for modern, passwordless biometric authentication.
*   **JWT Protection**: Secure session management with JSON Web Tokens.

### 🎨 Premium User Experience
*   **Glassmorphic Design**: A modern, sleek UI with smooth transitions using Framer Motion.
*   **Interactivity**: Integrated 3D elements (Three.js) and Lottie animations for a high-end feel.
*   **Fully Responsive**: Optimized for both desktop and mobile devices.

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: React 19 (Vite)
- **Styling**: Vanilla CSS (Premium Micro-interactions)
- **Animations**: Framer Motion, React Spring, Lottie
- **Visualization**: Recharts, Three.js (Fiber/Drei)
- **Utilities**: Lucide React, Axios, Dayjs

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB (Mongoose ODM)
- **Services**: Cloudinary (Image storage), SendGrid/Nodemailer (Notifications)
- **Security**: Passport.js, FIDO2, JWT

---

## 📦 Installation & Setup

### Prerequisites
- Node.js (v18+)
- MongoDB Atlas account
- Git

### 1. Clone the Repository
```bash
git clone https://github.com/rbsrujan/campus-pay.git
cd campus-pay
```

### 2. Backend Setup
```bash
cd backend
npm install
```
Create a `.env` file in the `backend` directory and add:
```env
PORT=5000
MONGO_URI=your_mongodb_uri
JWT_SECRET=your_secret_key
CLOUDINARY_URL=your_cloudinary_url
SENDGRID_API_KEY=your_api_key
```
Run the server:
```bash
npm run dev
```

### 3. Frontend Setup
```bash
cd ../my-react-app
npm install
```
Create a `.env.development` file in the `my-react-app` directory:
```env
VITE_API_BASE_URL=http://localhost:5000
VITE_GOOGLE_CLIENT_ID=your_google_id
```
Run the application:
```bash
npm run dev
```

---

## 🤝 Contribution
Developed as a collaborative project for enhancing campus financial logistics. 

---

## 📄 License
This project is licensed under the MIT License.
