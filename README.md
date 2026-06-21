# Task-3-Nosheen-Afzal

# Secure Authentication System

A secure authentication REST API built using Node.js, Express.js, MongoDB, bcryptjs, and JSON Web Tokens (JWT). This project demonstrates user registration, login authentication, password hashing, JWT generation, and protected routes.

## Features

* User Registration
* Password Hashing with bcryptjs
* User Login Authentication
* JWT Token Generation
* Protected Route Access
* MongoDB Database Integration
* RESTful API Design
* Structured JSON Responses

## Technologies Used

* Node.js
* Express.js
* MongoDB
* Mongoose
* bcryptjs
* jsonwebtoken (JWT)
* dotenv
* Postman

## Project Structure

```text
Task-3-Nosheen-Afzal/
│
├── controllers/
│   └── authController.js
│
├── middleware/
│   └── authMiddleware.js
│
├── models/
│   └── User.js
│
├── routes/
│   └── authRoutes.js
│
├── screenshots/
│
├── Backend-Task-3.pdf
│
├── .gitignore
├── package.json
├── package-lock.json
├── README.md
└── server.js
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Task-3-Nosheen-Afzal.git
```

Navigate to the project folder:

```bash
cd Task-3-Nosheen-Afzal
```

Install dependencies:

```bash
npm install
```

Create a `.env` file:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/authDB
JWT_SECRET=your_secret_key
```

Run the server:

```bash
npm run dev
```

## API Endpoints

### Register User

**POST**

```http
/api/auth/register
```

### Login User

**POST**

```http
/api/auth/login
```

### Protected Profile Route

**GET**

```http
/api/auth/profile
```

Requires:

```text
Authorization: Bearer <JWT_TOKEN>
```

## Testing

API endpoints were tested using Postman.

## Screenshots

Project screenshots are available in the `screenshots` folder.

## Documentation

Project documentation is included in the repository.

📄 [View Documentation](Backend-Task-3.pdf)

## Author

**Nosheen Afzal**

Backend Development Project 3 – DecodeLabs
