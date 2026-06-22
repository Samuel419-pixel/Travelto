# Travelto - Full Stack Travel Management Platform

## 🌍 Project Overview

Travelto is a modern, full-stack web application designed for travel booking and management with AI-powered customer support, secure authentication, and payment integration.

## 📋 Features

- ✅ Modern Landing Page
- ✅ Company About Page
- ✅ Services Page
- ✅ Contact Page
- ✅ AI Customer Support Chatbot
- ✅ User Registration/Login with Email OTP
- ✅ Email OTP Verification
- ✅ Forgot Password OTP
- ✅ User Dashboard
- ✅ Admin Dashboard
- ✅ Role Management (Admin/User)
- ✅ Payment Integration (Stripe, Paystack, Flutterwave)
- ✅ Notifications System
- ✅ Profile Management
- ✅ Analytics Dashboard
- ✅ Security Middleware
- ✅ JWT Authentication
- ✅ File Upload System
- ✅ Responsive Mobile Design
- ✅ Dark & Light Mode

## 📁 Project Structure

```
Travelto/
├── backend/                 # Node.js Express Backend
│   ├── config/             # Configuration files
│   ├── controllers/        # Route controllers
│   ├── middleware/         # Express middleware
│   ├── models/            # MongoDB models
│   ├── routes/            # API routes
│   ├── .env.example
│   ├── package.json
│   └── server.js
├── frontend/               # Next.js/React Frontend
│   ├── components/        # React components
│   ├── pages/            # Next.js pages
│   ├── styles/           # CSS files
│   ├── .env.example
│   ├── package.json
│   ├── next.config.js
│   └── tailwind.config.js
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### Backend Setup
```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your configuration
npm run dev
```

### Frontend Setup
```bash
cd frontend
npm install
cp .env.example .env.local
# Edit .env.local with your configuration
npm run dev
```

## 🔐 Security Features

- JWT Authentication
- Email OTP Verification
- Encrypted Passwords (bcryptjs)
- Rate Limiting
- CORS Protection
- Input Validation & Sanitization
- Secure Password Reset

## 💳 Payment Integration

- **Stripe** - Credit card payments
- **Paystack** - African payments
- **Flutterwave** - Multiple payment methods

## 📚 API Documentation

See `backend/API.md` for complete API documentation.

## 🛠 Tech Stack

**Backend:**
- Node.js
- Express.js
- MongoDB
- JWT
- Cloudinary (File Upload)

**Frontend:**
- Next.js
- React
- Tailwind CSS
- Axios
- React Hook Form

## 📧 Email Configuration

Configure Gmail or SendGrid in `.env`:
```
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_app_password
```

## 🎨 Customization

- All components are modular and easily customizable
- Folder structure organized for easy error fixes
- Each button has its own component file
- Payment integrations ready for activation

## 📞 Support

For issues and questions, please check the issues section or contact us.

## 👥 Team

Travelto - Making Travel Easy

---

**Created by:** Samuel419-pixel
**License:** MIT
