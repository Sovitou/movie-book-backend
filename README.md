# Movie Ticket Booking Backend

This document outlines the requirements and design for a simple movie ticket booking backend system using Nest.js. The system emphasizes modular architecture, robust authentication, data validation, and clean code practices.

## 🎯 Objectives

- Develop a backend API for managing essential entities: movies, theaters, showtimes, and bookings.
- Implement JWT-based authentication with role-based access control (USER and ADMIN).
- Apply core Nest.js patterns: Modules, Controllers, Services, DTOs, Guards, Pipes, and Interceptors.
- Ensure a clean, maintainable code structure adhering to the principle of separation of concerns.

## 🏗️ Core Modules

### 1. AuthModule

- **Functionality**:
  - User registration.
  - User login, returning a JSON Web Token (JWT).
  - Secure storage of passwords using bcrypt.
  - Support for `USER` (default) and `ADMIN` roles.

### 2. UserModule

- **Functionality**:
  - Retrieve the current user's profile (`/users/me`).
  - Update the current user's profile.
  - (Admin only) List all registered users.

### 3. MovieModule

- **Functionality**:
  - **Admin**: Create, update, and delete movie entries.
  - **Public**: List all movies and view individual movie details.
- **Movie Fields**:
  - `title`
  - `description`
  - `duration` (minutes)
  - `genre`
  - `releaseDate`

### 4. TheaterModule

- **Functionality**:
  - **Admin**: Manage theater information.
  - **Public**: List all theaters and view individual theater details.
- **Theater Fields**:
  - `name`
  - `location`
  - `seats` (total number of seats)

### 5. ShowtimeModule

- **Functionality**:
  - **Admin**: Schedule movies at specific theaters with defined start times and ticket prices.
  - **Public**: List showtimes, with filtering options by movie or theater.
- **Showtime Fields**:
  - `movieId`
  - `theaterId`
  - `startTime`
  - `price` (ticket price)

### 6. BookingModule

- **Functionality**:
  - **User**: View available seats for a specific showtime.
  - **User**: Book one or more selected seats for a showtime.
- **Rules**:
  - A seat cannot be double-booked for the same showtime.
- **Booking Fields**:
  - `userId`
  - `showtimeId`
  - `seats` (e.g., "A1,A2")
  - `totalPrice`

## 📌 API Endpoints

### Auth

- `POST /auth/register` → Register a new user.
- `POST /auth/login` → Log in and return a JWT.

### Users

- `GET /users/me` → Get the current authenticated user's profile.
- `PATCH /users/me` → Update the current authenticated user's profile.
- `GET /users` → (Admin only) List all users.

### Movies

- `POST /movies` → (Admin only) Add a new movie.
- `GET /movies` → List all movies.
- `GET /movies/:id` → Get details for a specific movie.
- `PATCH /movies/:id` → (Admin only) Update an existing movie.
- `DELETE /movies/:id` → (Admin only) Delete a movie.

### Theaters

- `POST /theaters` → (Admin only) Add a new theater.
- `GET /theaters` → List all theaters.
- `GET /theaters/:id` → Get details for a specific theater.

### Showtimes

- `POST /showtimes` → (Admin only) Create a new showtime.
- `GET /showtimes` → List showtimes (supports `movieId` and `theaterId` query filters).

### Bookings

- `POST /bookings` → Book tickets for a specific showtime and seats.
- `GET /bookings/me` → View bookings made by the current authenticated user.
- `GET /bookings/:id` → Get details for a specific booking.

## 🗄️ Database Schema (Suggested Prisma/SQL-like)

```typescript
// User Model
model User {
  id        Int      @id @default(autoincrement())
  name      String
  email     String   @unique
  password  String
  role      String   // 'USER' | 'ADMIN'
  bookings  Booking[]
}

// Movie Model
model Movie {
  id          Int      @id @default(autoincrement())
  title       String
  description String
  duration    Int
  genre       String
  releaseDate DateTime
  showtimes   Showtime[]
}

// Theater Model
model Theater {
  id       Int      @id @default(autoincrement())
  name     String
  location String
  seats    Int      // Total number of seats
  showtimes Showtime[]
}

// Showtime Model
model Showtime {
  id        Int      @id @default(autoincrement())
  movieId   Int
  movie     Movie    @relation(fields: [movieId], references: [id])
  theaterId Int
  theater   Theater  @relation(fields: [theaterId], references: [id])
  startTime DateTime
  price     Int
  bookings  Booking[]

  @@unique([movieId, theaterId, startTime]) // Prevent duplicate showtimes
}

// Booking Model
model Booking {
  id         Int      @id @default(autoincrement())
  userId     Int
  user       User     @relation(fields: [userId], references: [id])
  showtimeId Int
  showtime   Showtime @relation(fields: [showtimeId], references: [id])
  seats      String   // Comma-separated string of seat identifiers (e.g., "A1,A2,A3")
  totalPrice Int

  @@unique([showtimeId, seats]) // Ensure unique booking for showtime and specific seats.
                                // Note: More robust seat management might use a separate Seat model                       // or handle individual seat booking statuses within the application logic.
}
```

## ✅ Acceptance Criteria

- Users must be able to register, log in, and manage their personal profiles.
- Administrators must have full management capabilities over movies, theaters, and showtimes.
- All users must be able to view lists of movies, theaters, and showtimes.
- Users must be able to successfully book available seats for a chosen showtime.
- The system must prevent any attempt at double-booking the same seat for the same showtime.
- All API endpoints must utilize Data Transfer Objects (DTOs) in conjunction with Nest.js's `ValidationPipe` for input validation.
- Authentication and role-based authorization must be enforced using Nest.js Guards.
- All errors within the API should be handled gracefully using Nest.js Exception Filters, providing consistent and informative responses.
