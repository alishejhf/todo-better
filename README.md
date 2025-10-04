# Todo Application

A full-stack todo application built with Node.js, SQLite database, and JWT authentication.

## Features

- User authentication with JWT
- Todo CRUD operations
- SQLite database integration
- RESTful API endpoints

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: SQLite
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs

## Prerequisites

- Node.js (version 14 or higher)
- npm

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/alishejhf/todo.git
   cd todo
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Create a `.env` file in the root directory with your environment variables:
   ```
   JWT_SECRET=your_jwt_secret_here
   PORT=3000
   ```

## Running the Application

Start the development server:
```bash
npm run dev
```

The server will start on `http://localhost:3000` (or the port specified in your .env file).

## API Endpoints

The application provides RESTful API endpoints for todo management and user authentication. Check the `todo-app.rest` file for example requests.

## Project Structure

```
src/
├── db.js              # Database configuration
├── server.js          # Main server file
├── middleware/        # Custom middleware
└── routes/           # API routes
    ├── authRoutes.js # Authentication routes
    └── todoRoutes.js # Todo CRUD routes
```

## License

ISC
