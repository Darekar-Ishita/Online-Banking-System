# Online Banking System

A full-stack web application that simulates essential digital banking operations through dedicated customer and employee interfaces. The platform enables customers to manage banking activities, perform transactions, and access account information, while employees can monitor customer details and transactions.

Built using React, Node.js, Express.js, and MySQL, the application demonstrates full-stack development, database integration, and banking workflow management.

## Key Features

### Customer Portal
- Secure customer registration and login.
- Interactive banking dashboard.
- Money transfers between accounts.
- Utility bill payments.
- Transaction history and PDF account statements.
- Card details management.
- Profile image upload.
- Transaction and account notifications.
- AI-powered banking chatbot.

### Employee Portal
- Dedicated employee login.
- View customer information.
- Access customer transaction records.
- Employee dashboard for customer and transaction management.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React (Vite), Tailwind CSS |
| Routing | React Router |
| API Communication | Axios |
| Backend | Node.js, Express.js |
| Database | MySQL |
| Password Security | bcrypt |
| File Handling | Multer |
| AI Integration | OpenAI API |
| Version Control | Git, GitHub |

## Project Structure

```text
Online-Banking-System/
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── routes/
│   └── uploads/
├── frontend/
│   └── banking-app/
│       ├── public/
│       └── src/
│           ├── assets/
│           ├── components/
│           └── pages/
└── README.md
```

## Application Overview

The system follows a client-server architecture. The React frontend provides customer and employee interfaces, while the Express backend processes application requests and interacts with the MySQL database.

The application brings together account management, transaction processing, customer administration, and AI-based banking assistance in one platform.

## Security

- Password hashing using bcrypt.
- Separate customer and employee access interfaces.
- Backend-managed application operations.
- Structured database integration.

## Future Scope

- Payment gateway integration.
- Enhanced transaction verification.
- Improved notification services.
- Additional banking and account management capabilities.

## Author

Developed as a full-stack web development project using modern frontend and backend technologies.
