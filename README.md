# 🎓 Online Learning Management System (LMS) Backend

![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-626CD9?style=for-the-badge&logo=Stripe&logoColor=white)

A robust, production-ready Express.js REST API for an e-learning platform (similar to Udemy or Coursera). This backend powers the core features of an LMS, including user authentication, course management, secure video uploads, payment processing, and student progress tracking.

## 🚀 Features

- **Authentication & Authorization:** Secure JWT-based authentication stored in HTTP-only cookies. Role-Based Access Control (RBAC) separates `student` and `instructor` privileges.
- **Course Management:** Instructors can create, edit, and publish courses. Students can browse, search, filter (by category, level, price), and sort courses.
- **Media Uploads:** Seamless integration with **Cloudinary** (via Multer) for secure image (thumbnails) and video (lectures) uploads, complete with automatic cleanup of replaced files.
- **Payments & Enrollment:** Integrated with **Stripe** for checkout sessions. Secure webhook handling automatically grants course access to students upon successful payment.
- **Progress Tracking:** Students can track their learning journey, mark individual lectures as complete, and view their overall course completion percentage.
- **Resilient Infrastructure:** Features centralized error handling, request validation, and a resilient MongoDB connection strategy with auto-retries and graceful shutdown capabilities.

## 🛠️ Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Tokens (JWT) & bcryptjs
- **Media Storage:** Cloudinary
- **Payment Gateway:** Stripe
- **Validation:** express-validator

## 💻 Getting Started

### Prerequisites

- Node.js (v16+ recommended)
- MongoDB instance (local or Atlas)
- Cloudinary account
- Stripe account

### Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/professionaldev527/Backend-LMS-Payment-Integrator
   cd /Backend-LMS-Payment-Integrator
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Environment Variables Setup:**
   Create a `.env` file in the root directory and configure your credentials:

   ```bash
   PORT=8000
   NODE_ENV=development
   CLIENT_URL=http://localhost:5173
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_secret_key

   CLOUDINARY_CLOUD_NAME=your_cloudinary_name
   CLOUDINARY_API_KEY=your_cloudinary_api_key
   CLOUDINARY_API_SECRET=your_cloudinary_api_secret

   STRIPE_SECRET_KEY=your_stripe_secret_key
   STRIPE_WEBHOOK_SECRET=your_stripe_webhook_secret
   ```

4. **Run the server:**

   ```bash
   # Development mode
   npm run dev

   # Production mode
   npm start
   ```

## 📖 API Overview

The backend provides several modular RESTful endpoints:

### Users (`/api/v1/users`)

- `POST /signup` - Register a new account (`student` or `instructor`)
- `POST /signin` - Authenticate and receive a JWT cookie
- `GET /profile` - Retrieve current user profile and enrolled/created courses
- `PATCH /profile` - Update profile details and avatar
- `POST /forgot-password` & `POST /reset-password/:token` - Account recovery

### Courses (`/api/v1/courses`)

- `POST /` - Create a new course (Instructors only)
- `GET /search` - Search and filter published courses
- `GET /:courseId` - Get full course details
- `POST /:courseId/lectures` - Upload and append a new video lecture
- `GET /:courseId/lectures` - Get lectures (handles preview vs. full access)

### Payments (`/api/v1/payments`)

- `POST /create-checkout-session` - Initiate Stripe checkout for a course
- `POST /webhook` - Stripe webhook endpoint for asynchronous payment fulfillment
- `GET /purchased-courses` - Retrieve a user's purchased courses

### Progress (`/api/v1/progress`)

- `GET /:courseId` - Get a user's completion progress for a course
- `PATCH /:courseId/lectures/:lectureId` - Mark a specific lecture as completed
- `PATCH /:courseId/complete` - Mark the entire course as completed

## 📁 Project Structure

```text
├── controllers/        # Route logic and business operations
├── database/           # Database connection and retry logic
├── middleware/         # Custom Express middlewares (Auth, Errors, Validation)
├── models/             # Mongoose database schemas
├── routes/             # Express API route definitions
├── utils/              # Helper utilities (Cloudinary, Multer, JWT)
├── index.js            # Express app setup and entry point
└── .env                # Environment configuration
```

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.

## License

This project is MIT licensed.
