# Forgot Password — Full Stack App

**Stack:** Node.js · Express · MongoDB · React 18 · React Router v6

---

## Folder Structure

```
forgot-password-app/
│
├── backend/
│   ├── controllers/
│   │   ├── auth.controller.js       ← register & login
│   │   └── password.controller.js  ← forgot / verify-token / reset / generate
│   ├── middleware/
│   │   └── validate.js             ← express-validator rules
│   ├── models/
│   │   └── User.model.js           ← Mongoose schema
│   ├── routes/
│   │   ├── auth.routes.js
│   │   └── password.routes.js
│   ├── utils/
│   │   ├── emailService.js         ← Nodemailer + Twilio SMS stub
│   │   └── passwordGenerator.js   ← letters-only generator
│   ├── .env.example
│   ├── package.json
│   └── server.js
│
└── frontend/
    ├── public/
    │   └── index.html
    ├── src/
    │   ├── components/
    │   │   ├── Alert.js            ← warn / success / danger banner
    │   │   └── PasswordGenerator.js← generate, copy, apply
    │   ├── pages/
    │   │   ├── LoginPage.js        ← /login
    │   │   ├── ForgotPasswordPage.js ← /forgot-password  ★
    │   │   └── ResetPasswordPage.js  ← /reset-password?token=...
    │   ├── utils/
    │   │   ├── api.js              ← Axios instance
    │   │   └── passwordGenerator.js← client-side generator
    │   ├── App.js
    │   ├── index.js
    │   └── index.css
    └── package.json
```

---

## Quick Start

```bash
# 1. Backend
cd backend
npm install
cp .env.example .env        # fill in your values
npm run dev                 # http://localhost:5000

# 2. Frontend (new terminal)
cd frontend
npm install
npm start                   # http://localhost:3000
```

> In development, emails are printed to the terminal — no SMTP needed.
> Copy the token from the console and visit http://localhost:3000/reset-password?token=YOUR_TOKEN

---

## API Reference

| Method | Endpoint                          | Description                       |
|--------|-----------------------------------|-----------------------------------|
| POST   | /api/auth/register                | Create account                    |
| POST   | /api/auth/login                   | Sign in, receive JWT              |
| POST   | /api/password/forgot              | Request reset (email or phone)    |
| GET    | /api/password/verify-token/:token | Validate reset token              |
| POST   | /api/password/reset               | Set new password with token       |
| GET    | /api/password/generate?length=14  | Generate a letters-only password  |

---

## Key Features

| Feature | How it works |
|---|---|
| **One reset per day** | `User.lastResetRequestDate` (YYYY-MM-DD) checked on every `/forgot` request. Returns HTTP 429 with `DAILY_LIMIT_REACHED`. Frontend also guards with `localStorage`. |
| **Email or Phone** | Tab switcher on the form. Email → Nodemailer. Phone → Twilio stub (real in prod). |
| **Secure tokens** | SHA-256 hashed before DB storage. Raw token only sent via email/SMS. Expires in 1 hour. |
| **Password Generator** | Only `A–Z` and `a–z`. No numbers, no symbols. Guaranteed mix of upper+lowercase. |
| **User enumeration guard** | `/forgot` always returns the same message whether the user exists or not. |
