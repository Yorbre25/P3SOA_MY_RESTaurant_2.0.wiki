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
