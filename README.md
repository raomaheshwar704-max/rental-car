# Car Rental Application

A full-stack web application for managing car rentals with user authentication, car management, and booking functionality.

## Project Overview

This is a modern car rental management system built with:
- **Backend**: Spring Boot 3.5.12 with Java 17
- **Frontend**: React with Vite
- **Database**: MySQL 8.0
- **Authentication**: JWT-based security

## Features

### User Features
- User registration and login
- Browse available cars
- Create and manage bookings
- View booking history
- User profile management

### Admin Features
- Manage car inventory
- View all bookings
- Update booking status
- User management

## Technology Stack

### Backend
- Spring Boot 3.5.12
- Spring Data JPA
- Spring Security with JWT
- MySQL Driver
- Lombok
- Maven

### Frontend
- React 18
- Vite 5.4
- Axios for API calls
- CSS for styling

## Project Structure

```
car-rental/
├── backend/
│   ├── src/main/java/com/rental/car/
│   │   ├── CarApplication.java
│   │   ├── config/
│   │   │   ├── DataInitializer.java
│   │   │   └── SecurityConfig.java
│   │   ├── controller/
│   │   │   ├── AuthController.java
│   │   │   ├── BookingController.java
│   │   │   ├── CarController.java
│   │   │   └── GlobalExceptionHandler.java
│   │   ├── dto/
│   │   │   ├── AuthRequest.java
│   │   │   ├── AuthResponse.java
│   │   │   ├── BookingRequest.java
│   │   │   ├── BookingStatusUpdateRequest.java
│   │   │   └── RegisterRequest.java
│   │   ├── entity/
│   │   │   ├── Booking.java
│   │   │   ├── BookingStatus.java
│   │   │   ├── Car.java
│   │   │   ├── User.java
│   │   │   └── UserRole.java
│   │   ├── repository/
│   │   │   ├── BookingRepository.java
│   │   │   ├── CarRepository.java
│   │   │   └── UserRepository.java
│   │   └── service/
│   │       ├── BookingService.java
│   │       ├── CarService.java
│   │       └── UserService.java
│   ├── src/main/resources/
│   │   └── application.properties
│   └── pom.xml
├── frontend/
│   ├── src/
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   ├── api.js
│   │   ├── styles.css
│   │   └── components/
│   │       ├── Auth.jsx
│   │       ├── Cars.jsx
│   │       ├── Bookings.jsx
│   │       └── AdminBookings.jsx
│   ├── index.html
│   ├── vite.config.js
│   ├── package.json
│   └── package-lock.json
├── pom.xml
├── mvnw
├── mvnw.cmd
└── README.md
```

## Prerequisites

- Java 17 or higher
- Node.js 16+ with npm
- MySQL 8.0
- Maven (included via Maven Wrapper)

## Installation

### 1. Clone the Repository

```bash
git clone <repository-url>
cd car
```

### 2. Database Setup

Create a MySQL database and configure the connection in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/car_rental
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
```

### 3. Backend Setup

```bash
# Navigate to the project root
cd car

# Build the project
./mvnw clean install

# Run the application
./mvnw spring-boot:run
```

The backend will start on `http://localhost:8080`

### 4. Frontend Setup

```bash
# Navigate to frontend directory
cd frontend

# Install dependencies
npm install

# Start the development server
npm run dev
```

The frontend will start on `http://localhost:3000`

## API Endpoints

### Authentication
```
POST /api/auth/register      - Register a new user
POST /api/auth/login         - Login and get JWT token
```

### Cars
```
GET  /api/cars               - Get all cars
GET  /api/cars/{id}          - Get car by ID
POST /api/cars               - Create a new car (Admin only)
PUT  /api/cars/{id}          - Update car (Admin only)
DELETE /api/cars/{id}        - Delete car (Admin only)
```

### Bookings
```
GET  /api/bookings           - Get all bookings (Admin) / User bookings
POST /api/bookings           - Create a new booking
GET  /api/bookings/{id}      - Get booking by ID
PUT  /api/bookings/{id}      - Update booking status (Admin only)
```

## Authentication

The application uses JWT (JSON Web Token) for authentication:

1. **Register**: POST to `/api/auth/register` with user details
2. **Login**: POST to `/api/auth/login` with credentials
3. **Token Usage**: Include JWT token in Authorization header:
   ```
   Authorization: Bearer <token>
   ```

## Default Users

The application initializes with sample data:

### Admin User
- Email: `admin@example.com`
- Password: `admin123`
- Role: ADMIN

### Regular User
- Email: `user@example.com`
- Password: `user123`
- Role: USER

## Running the Application

### Start Everything Simultaneously

**Terminal 1: Backend**
```bash
cd car
./mvnw spring-boot:run
```

**Terminal 2: Frontend**
```bash
cd car/frontend
npm run dev
```

Then open `http://localhost:3000` in your browser.

## Building for Production

### Backend
```bash
./mvnw clean package
java -jar target/car-0.0.1-SNAPSHOT.jar
```

### Frontend
```bash
cd frontend
npm run build
```

The built files will be in `frontend/dist/`

## Database Schema

The application uses the following main entities:

### User
- id (PK)
- email (unique)
- name
- password
- role (ADMIN, USER)

### Car
- id (PK)
- brand
- model
- licensePlate (unique)
- dailyRate
- available (boolean)

### Booking
- id (PK)
- userId (FK)
- carId (FK)
- startDate
- endDate
- status (PENDING, CONFIRMED, CANCELLED)
- totalCost

## Troubleshooting

### Port Already in Use
If port 8080 or 3000 is already in use:
- **Backend**: Change port in `application.properties`: `server.port=8081`
- **Frontend**: Run with custom port: `npm run dev -- --port 3001`

### Database Connection Error
- Ensure MySQL is running
- Check username and password in `application.properties`
- Verify database name matches

### CORS Issues
CORS is configured in `SecurityConfig.java`. If you encounter CORS errors, check the allowed origins configuration.

## Development

### Backend Development
- Use Spring Boot DevTools for hot reload
- Check logs in console for debugging
- API can be tested with Postman using `postman_collection.json`

### Frontend Development
- Vite provides hot module replacement
- Check browser console for errors
- Use React Developer Tools browser extension

## Security Notes

- Passwords are hashed using bcrypt
- JWT tokens expire after a configured duration
- Admin endpoints are protected with role-based access control
- CORS is configured to allow frontend requests

## License

This project is provided as part of HCL training.

## Support

For issues or questions, please contact the development team.
