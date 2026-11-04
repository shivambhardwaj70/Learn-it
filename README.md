# 🎓 LEARN-IT — Online Learning & Course Management Platform

**Learn. Grow. Achieve.**

LEARN-IT is a backend-driven online learning platform that provides the core infrastructure for managing online courses, user accounts, video lectures, and paid subscriptions.

Built with **Node.js, Express.js, and MongoDB**, the platform offers secure authentication, role-based access control, cloud-based media management, integrated Razorpay payments, and administrative analytics.

The project focuses on building reliable REST APIs and implementing real-world backend workflows required by a modern e-learning platform.

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [Technology Stack](#-technology-stack)
- [System Architecture](#-system-architecture)
- [Project Structure](#-project-structure)
- [API Reference](#-api-reference)
- [Environment Configuration](#-environment-configuration)
- [Installation & Setup](#-installation--setup)
- [Core Workflows](#-core-workflows)
- [Security](#-security)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 🚀 Overview

LEARN-IT is designed to simplify online education by providing a centralized platform for course discovery, content delivery, user management, and subscription-based access.

The backend is organized into modular controllers, routes, middleware, models, and utility functions to keep business logic structured and maintainable.

### What the platform offers

- User registration and authentication.
- Course creation and management.
- Video lecture uploads and content delivery.
- Course search and category-based filtering.
- Personalized course playlists.
- Subscription-based access using Razorpay.
- Cloud-based image and video storage.
- Administrative controls and analytics.
- Email-based password recovery.

---

## ✨ Key Features

### 1. Authentication & User Management

A complete authentication and account-management workflow.

- User registration and login.
- JWT-based authentication.
- HTTP cookie-based token management.
- Protected routes using authentication middleware.
- Password hashing and verification.
- Change password functionality.
- Forgot password and reset password workflows.
- Profile information and profile picture management.
- Role-based authorization for administrative operations.

### 2. Course Management

Course-related operations are handled through dedicated REST APIs.

- Create and publish courses.
- Retrieve all available courses.
- Search courses using keywords.
- Filter courses by category.
- Upload course thumbnails.
- Retrieve course lectures.
- Add new video lectures.
- Delete individual lectures.
- Delete courses along with their associated cloud media.

### 3. Video & Media Management

Cloudinary integration provides centralized media storage.

- Upload course posters and thumbnails.
- Upload video lectures.
- Upload and update user profile pictures.
- Store media URLs and public identifiers.
- Remove associated media when courses or lectures are deleted.

### 4. Subscription & Payment Integration

Razorpay integration enables subscription-based course access.

- Create subscription orders.
- Generate Razorpay subscription details.
- Verify payment signatures using cryptographic hashing.
- Activate subscriptions after successful payment verification.
- Cancel existing subscriptions.
- Handle subscription-related refund eligibility.
- Maintain payment records in MongoDB.

### 5. Personalized Learning

Features that help users organize their learning experience.

- Add courses to a personal playlist.
- Remove courses from the playlist.
- Retrieve course information.
- Track course views.

### 6. Admin Dashboard & Analytics

Administrative APIs provide control over platform operations.

- Retrieve registered users.
- Update user roles.
- Delete user accounts.
- Manage courses and lectures.
- Retrieve dashboard statistics.
- Track total course views.
- Monitor user registrations and active subscriptions.

### 7. Email Notifications & Password Recovery

- Email-based password reset functionality.
- Secure reset-token generation.
- Token expiration handling.
- SMTP integration using Nodemailer.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Runtime | Node.js |
| Backend Framework | Express.js |
| Database | MongoDB |
| ODM | Mongoose |
| Authentication | JSON Web Tokens (JWT) |
| Password Security | Bcrypt |
| Media Storage | Cloudinary |
| File Uploads | Multer |
| Payment Gateway | Razorpay |
| Email Service | Nodemailer |
| Scheduled Tasks | Node-Cron |
| Validation | Express Validator |
| Configuration | Dotenv |
| Middleware | Cookie Parser, CORS |

---

## 🏗️ System Architecture

The application follows a modular client-server architecture.

```text
                  CLIENT APPLICATION
                         |
                         |
                    HTTP Requests
                         |
                         v
                 EXPRESS.JS SERVER
                         |
                         v
                   ROUTE HANDLERS
                         |
                         v
                    MIDDLEWARE
                         |
              +----------+----------+
              |          |          |
              v          v          v
        Authentication  Upload   Validation
              |          |          |
              +----------+----------+
                         |
                         v
                    CONTROLLERS
                         |
              +----------+----------+
              |          |          |
              v          v          v
           MongoDB   Cloudinary  Razorpay
              |                     |
              v                     v
          Data Storage        Payment Services
```

### Architectural Components

| Component | Responsibility |
|---|---|
| Routes | Define API endpoints and HTTP methods |
| Controllers | Implement application business logic |
| Models | Define MongoDB schemas and data relationships |
| Middleware | Handle authentication, authorization, uploads, and errors |
| Config | Manage database and environment configuration |
| Utils | Reusable helpers for email, file handling, and authentication |

---

## 📂 Project Structure

```text
LEARN-IT/
│
├── config/
│   ├── Database.js
│   └── config.env
│
├── controllers/
│   ├── courseController.js
│   ├── userController.js
│   ├── paymentController.js
│   └── otherController.js
│
├── middlewares/
│   ├── auth.js
│   ├── Error.js
│   ├── multer.js
│   └── catchAsyncError.js
│
├── models/
│   ├── User.js
│   ├── Course.js
│   ├── Payment.js
│   └── Stats.js
│
├── routes/
│   ├── userRoutes.js
│   ├── courseRoutes.js
│   ├── paymentRoutes.js
│   └── otherRoutes.js
│
├── utils/
│   ├── dataUri.js
│   ├── errorHandler.js
│   ├── sendEmail.js
│   └── sendToken.js
│
├── app.js
├── server.js
├── package.json
├── package-lock.json
└── README.md
```

---

## 🔌 API Reference

All API endpoints are organized under the base prefix:

```text
/api/v1
```

### Authentication & User APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a new user |
| POST | `/login` | Authenticate a user |
| POST | `/logout` | Log out the current user |
| GET | `/me` | Retrieve current user profile |
| DELETE | `/me` | Delete current user account |
| PUT | `/changepassword` | Change account password |
| PUT | `/updateprofile` | Update user profile |
| PUT | `/updateprofilepicture` | Update profile picture |
| POST | `/forgetpassword` | Request password reset |
| PUT | `/resetpassword/:token` | Reset account password |
| POST | `/addtoplaylist` | Add course to playlist |
| DELETE | `/removefromplaylist` | Remove course from playlist |

### Course APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/courses` | Retrieve courses with search and filtering |
| POST | `/createcourse` | Create a new course |
| GET | `/course/:id` | Retrieve course lectures |
| POST | `/course/:id` | Add a lecture to a course |
| DELETE | `/course/:id` | Delete a course |
| DELETE | `/lecture` | Delete a course lecture |

### Payment APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/subscribe` | Create a subscription |
| POST | `/paymentverification` | Verify payment |
| GET | `/razorpaykey` | Retrieve Razorpay public key |
| DELETE | `/subscribe/cancel` | Cancel subscription |

### Admin APIs

| Method | Endpoint | Description |
|---|---|---|
| GET | `/admin/users` | Retrieve all users |
| PUT | `/admin/users/:id` | Update user role |
| DELETE | `/admin/users/:id` | Delete a user |
| GET | `/admin/stats` | Retrieve dashboard statistics |

### Additional APIs

| Method | Endpoint | Description |
|---|---|---|
| POST | `/contact` | Submit a contact request |
| POST | `/courserequest` | Submit a course request |

*Note: Endpoints requiring authentication or administrator privileges are protected by middleware.*

---

## ⚙️ Environment Configuration

Create a file named `config.env` inside the `config` directory.

```env
# Server Configuration
PORT=5000
FRONTEND_URL=http://localhost:3000

# Database
MONGO_URI=your_mongodb_connection_string

# Cloudinary Configuration
CLOUDINARY_CLIENT_NAME=your_cloudinary_cloud_name
CLOUDINARY_CLIENT_API=your_cloudinary_api_key
CLOUDINARY_CLIENT_SECRET=your_cloudinary_api_secret

# Razorpay Configuration
RAZORPAY_API_KEY=your_razorpay_key
RAZORPAY_API_SECRET=your_razorpay_secret
PLAN_ID=your_razorpay_plan_id
REFUND_DAYS=7

# SMTP Configuration
SMTP_HOST=your_smtp_host
SMTP_PORT=your_smtp_port
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
```

**Important:**
- Replace all placeholder values with your actual credentials.
- The values above are configuration examples; use the ports and URLs matching your local setup.
- Never commit real API keys, database credentials, SMTP passwords, or payment secrets to GitHub.
- Keep `config.env` excluded through `.gitignore`.

---

## 💻 Installation & Setup

### Prerequisites

Make sure you have the following installed:

- Node.js (LTS recommended)
- npm
- MongoDB or a MongoDB Atlas account
- Cloudinary account
- Razorpay account
- SMTP credentials for email functionality

### 1. Clone the Repository

```bash
git clone https://github.com/shivambhardwaj70/LEARN-IT.git

cd LEARN-IT
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create:

```text
config/config.env
```

Add the required configuration variables described above.

### 4. Start the Development Server

```bash
npm run dev
```

### 5. Start the Production Server

```bash
npm start
```

The backend starts on the port configured in your environment file.

---

## 🔄 Core Application Workflows

### User Registration & Authentication

1. A user submits registration details.
2. The backend validates the required information.
3. The profile image is uploaded to Cloudinary.
4. The user account is created in MongoDB.
5. A JWT authentication token is generated.
6. The token is sent through an HTTP cookie.

### Course Creation & Lecture Upload

1. An authorized administrator creates a course.
2. Course information is validated.
3. The course poster is uploaded to Cloudinary.
4. Course information is saved in MongoDB.
5. The administrator adds video lectures.
6. Lecture videos are uploaded to Cloudinary and associated with the course.

### Subscription & Payment Verification

1. An authenticated user initiates a subscription.
2. The backend creates a Razorpay subscription.
3. The payment gateway processes the transaction.
4. The backend verifies the payment signature.
5. A successful payment is recorded in MongoDB.
6. The user's subscription status is updated.

### Password Recovery

1. The user requests a password reset.
2. A secure reset token is generated.
3. The token is stored in hashed form with an expiration time.
4. A reset link is sent through email.
5. The token is verified when the user submits a new password.
6. The password is updated and reset-token information is cleared.

---

## 🔐 Security & Reliability

The project incorporates several backend security practices:

- JWT-based user authentication.
- Protected API endpoints.
- Role-based access control.
- Password hashing using Bcrypt.
- Secure password-reset token handling.
- Razorpay payment signature verification.
- Environment-based secret management.
- Centralized error-handling middleware.
- Asynchronous error-handling utilities.

---

## 🚧 Future Improvements

Potential enhancements to extend the platform:

- Build and integrate a responsive React frontend.
- Add course progress tracking.
- Implement lecture completion tracking.
- Introduce course ratings and reviews.
- Add course recommendations.
- Improve API documentation with Swagger/OpenAPI.
- Add automated testing with Jest or another testing framework.
- Introduce caching and performance optimizations.
- Add deployment pipelines and production monitoring.

---

## 👨‍💻 Author

**Shivam Bhardwaj**

Software Development | Full-Stack Development | Problem Solving

- GitHub: [@shivambhardwaj70](https://github.com/shivambhardwaj70)
- Repository: [LEARN-IT](https://github.com/shivambhardwaj70/LEARN-IT)

---

## ⭐ Support

If you find this project interesting, consider giving the repository a ⭐ on GitHub.

Feedback, suggestions, and contributions are always welcome!

---

**LEARN-IT — Empowering learning through technology.**
