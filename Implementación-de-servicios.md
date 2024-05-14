## Autentificación
Un servicio implementado como google cloud function, cuenta de cuatro endpoints
### LogIn
Sirve para iniciar sesión en el restaurante. Utiliza firebase auth para guardar los usuarios registrados.
#### Input

```
{
    "email": "email@gmail.com",
    "password": "123456"
}
```
#### Output
```
{
    "user": {
        "uid": ,
        "email": ,
        "emailVerified": ,
        "isAnonymous": ,
        "providerData": [
            {
                "providerId":,
                "uid":,
                "displayName":,
                "email":,
                "phoneNumber":,
                "photoURL":
            }
        ],
        "stsTokenManager": {
            "refreshToken":,
            "accessToken":,
            "expirationTime":
        },
        "createdAt":,
        "lastLoginAt": ,
        "apiKey": ,
        "appName": 
    },
    "isAdmin":
}
```
#### Error Messages
- Error code 401: Invalid credentials
- Error code 400: Invalid email
- Error code 500: Internal server error

### SignUp
Registra a un nuevo usuario utilizando firebase auth
#### Input

```
{
    "email": "email@gmail.com",
    "password": "123456"
}
```
#### Output
```
{
    "user": {
        "uid": ,
        "email": ,
        "emailVerified": ,
        "isAnonymous": ,
        "providerData": [
            {
                "providerId":,
                "uid":,
                "displayName":,
                "email":,
                "phoneNumber":,
                "photoURL":
            }
        ],
        "stsTokenManager": {
            "refreshToken":,
            "accessToken":,
            "expirationTime":
        },
        "createdAt":,
        "lastLoginAt": ,
        "apiKey": ,
        "appName": 
    },
    "isAdmin":
}
```
#### Error Messages
- Error code 409: Email already in use
- Error code 401: Invalid credentials
- Error code 400: Missing email / Missing password / Weak password
- Error code 500: Internal server error

### ResetPassword
Envía un correo al usuario para cambiar su contraseña. Utiliza las funciones de firebase Auth para esto.
#### Input

```
{
    "email": "email@gmail.com",
}
```
#### Output
```
{
 "message": "email sent"
}
```
#### Error Messages
- Error code 400: Invalid email/ Missing email
- Error code 500: Internal server error

### PromoteToAdmin
Convierte un usuario existente en admin
#### Input

```
{
    "email": "email@gmail.com",
}
```
#### Output
```
{
    "message": "User is now admin"
}
```
#### Error Messages
- Error code 404: User not found
- Error code 500: Internal server error


## updateReservation
Updates an existing reservation by sending updated reservation details to the backend API.

### Input

```
{
  "User_id": "string",
  "Id": "string",
  "Date": "string",
  "Time": "string",
  "Number_of_people": "number"
}
```

### Response
- Success: Returns a confirmation message or object indicating successful update.
- Error: Returns an error object detailing what went wrong during the request.

### loadReservations
Loads all reservations for admins.

## deleteReservation 
Deletes a specific reservation using its ID.

### Input
```
{
  "ID": reservationId
}
```
### Response
- Success: Returns a confirmation message or object indicating the reservation has been successfully deleted.
- Error: Returns an error object detailing what went wrong during the request.

## getReservationsFromUser
Description
Fetches reservations specific to a user using their unique identifier.

### Input 
```
{
  "User_id": userId
}
```
### Response
- Success: Returns a list of reservation objects specific to the user.
- Error: Returns an error object detailing what went wrong during the request.
