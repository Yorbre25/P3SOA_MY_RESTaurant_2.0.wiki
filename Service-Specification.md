# MY RESTaurant 2.0 Service Specifications

## Authentication Service

### Service Interface
**Endpoint**: `/api/auth`
- **POST /register**
  - **Description**: Register a new user.
  - **Input**: `email`, `password`, `confirmPassword`
  - **Output**: `userId`, `status`, `message`
- **POST /login**
  - **Description**: Authenticate a user.
  - **Input**: `email`, `password`
  - **Output**: `token`, `userId`, `role`
- **POST /reset-password**
  - **Description**: Send password reset link.
  - **Input**: `email`
  - **Output**: `status`, `message`

### Usage
- Manages user sessions and access control, interfacing with the front-end application.

### Dependencies
- **Database Service**: Stores user credentials and roles.
- **Email Service**: Sends password reset and confirmation emails.

## Reservation System

### Service Interface
**Endpoint**: `/api/reservations`
- **GET /all-reservations**
  - **Description**: Get all current reservations. 
  - **Output**: `reservations`
- **GET /reservations-for-user**
  - **Input**: `userId`
  - **Description**: Get all current reservations. 
  - **Output**: `reservations`
- **POST /reserve-function**
  - **Description**: Make a reservation.
  - **Input**: `userId`, `date`, `time`, `numberOfPeople`
  - **Output**: `reservationId`, `status`
- **POST /cancel-reservation**
  - **Description**: Cancel a reservation.
  - **Input**: `Id`
  - **Output**: `status`
- **DELETE /cancel**
  - **Description**: Cancel a reservation.
  - **Input**: `reservationId`
  - **Output**: `status`

### Usage
- Used by users to manage reservations and by admins to oversee all bookings.

### Dependencies
- **Authentication Service**: Verifies user identity.
- **Email Service**: Sends booking confirmations and cancellations.

## Menu Recommendation Service

### Service Interface
**Endpoint**: `/api/menu`
- **GET /recommendations**
  - **Description**: Provide meal recommendations based on user preferences.
  - **Input**: `userId`, `preferences`
  - **Output**: `dishes`

### Usage
- Offers personalized dish recommendations to enhance user experience during reservation.

### Dependencies
- **Database Service**: Accesses user preferences and historical order data.
- **Reservation System**: Utilizes reservation details for context-aware recommendations.

## Security and Performance Considerations

- **Security**: All services implement HTTPS to secure data transmission. Operations requiring access to sensitive information will require authentication tokens.
- **Performance Metrics**: Define SLAs for response times and availability. Include monitoring endpoints for health checks.
- **Documentation**: Utilize OpenAPI for comprehensive API documentation, ensuring clear integration guidelines for developers.
