# Todo Application

A full-stack todo application built with Node.js, PostgreSQL database, Prisma ORM, and JWT authentication. Fully containerized with Docker.

## Features

- User authentication with JWT
- Todo CRUD operations
- PostgreSQL database with Prisma ORM
- RESTful API endpoints
- Docker containerization for easy deployment
- Automatic database migrations

## Tech Stack

- **Backend**: Node.js, Express.js
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Authentication**: JWT (JSON Web Tokens)
- **Password Hashing**: bcryptjs
- **Containerization**: Docker, Docker Compose

## Prerequisites

- Docker and Docker Compose
- (Optional) Node.js (version 22 or higher) for local development

## Running with Docker (Recommended)

1. Clone the repository:
   ```bash
   git clone git@github.com:alishejhf/todo-better.git
   cd todo-better
   ```

2. Start the application with Docker Compose:
   ```bash
   docker-compose up --build
   ```

3. The application will be available at `http://localhost:5003`

### Docker Commands

- **Start containers**: `docker-compose up -d`
- **Stop containers**: `docker-compose down`
- **View logs**: `docker-compose logs -f app`
- **Rebuild containers**: `docker-compose up --build`
- **Stop and remove volumes**: `docker-compose down -v`

## Running Locally (Without Docker)

1. Install dependencies:
   ```bash
   npm install
   ```

2. Create a `.env` file in the root directory:
   ```env
   DATABASE_URL=postgresql://postgres:postgres@localhost:5432/todoapp
   JWT_SECRET=your_jwt_secret_key
   PORT=5003
   NODE_ENV=development
   ```

3. Start PostgreSQL database (ensure it's running on port 5432)

4. Run Prisma migrations:
   ```bash
   npx prisma migrate deploy
   npx prisma generate
   ```

5. Start the development server:
   ```bash
   npm run dev
   ```

The server will start on `http://localhost:5003`

## API Endpoints

The application provides RESTful API endpoints for todo management and user authentication. Check the `todo-app.rest` file for example requests.

## Project Structure

```
todo-app/
├── prisma/
│   ├── schema.prisma           # Prisma schema definition
│   └── migrations/             # Database migrations
├── src/
│   ├── server.js               # Main server file
│   ├── prismaClient.js         # Prisma client instance
│   ├── middleware/             # Custom middleware
│   │   └── authMiddleware.js   # JWT authentication middleware
│   └── routes/                 # API routes
│       ├── authRoutes.js       # Authentication routes (register/login)
│       └── todoRoutes.js       # Todo CRUD routes
├── public/                     # Frontend static files
│   ├── index.html              # Main HTML file
│   ├── styles.css              # Custom styles
│   └── fanta.css               # Additional styles
├── Dockerfile                  # Docker container configuration
├── docker-compose.yaml         # Docker Compose orchestration
├── .dockerignore               # Docker ignore patterns
└── package.json                # Node.js dependencies
```

## Environment Variables

The application uses the following environment variables (configured in `docker-compose.yaml` for Docker):

- `DATABASE_URL` - PostgreSQL connection string
- `JWT_SECRET` - Secret key for JWT token generation
- `PORT` - Server port (default: 5003)
- `NODE_ENV` - Environment (development/production)

## License

ISC
