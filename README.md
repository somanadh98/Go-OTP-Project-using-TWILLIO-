# Go OTP Verification with Twilio

A simple RESTful API service built with Go and Gin to demonstrate OTP (One-Time Password) generation and verification using the Twilio Verify API.

## Overview

This project provides a backend service with two main endpoints:
-   `/otp`: To send an OTP to a user's phone number.
-   `/verifyOTP`: To verify the OTP submitted by the user.

It's a demonstration of integrating a third-party service (Twilio) into a Go application, handling API requests, validating input, and managing configuration securely.

## Features

-   Send OTP via SMS to any phone number.
-   Verify user-provided OTP.
-   JSON-based request and response format.
-   Secure handling of credentials using environment variables.
-   Input validation for API requests.

## Technologies Used

-   **Language:** [Go](https://golang.org/) (v1.20)
-   **Web Framework:** [Gin](https://github.com/gin-gonic/gin)
-   **Third-Party Service:** [Twilio Verify API](https://www.twilio.com/docs/verify/api)
-   **Environment Variables:** [godotenv](https://github.com/joho/godotenv)
-   **Validation:** [go-playground/validator](https://github.com/go-playground/validator)

## Project Structure

The project is structured to separate concerns:

```
.
├── api/              # Handles API logic, routing, and services
│   ├── config.go     # Environment variable handling
│   ├── handler.go    # Gin handlers for API endpoints
│   ├── helper.go     # JSON response and validation helpers
│   ├── route.go      # API route definitions
│   └── service.go    # Logic for interacting with the Twilio API
├── cmd/              # Main application entry point
│   └── main.go
├── data/             # Data models/structs
├── go.mod            # Go module dependencies
├── go.sum
└── .env              # Local environment variables (not committed)
```

5. Install dependencies

```bash
go mod download
```

6. Run the server

```bash
go run cmd/main.go
```

## API Documentation
---
### Send OTP

Send a POST request to the /otp endpoint with the following body to send an OTP to a user's phone number

POST /otp

Request Body

```json
{
  "phoneNumber": "<phone-number-with-country-code>"
}
```

```bash
curl -H "Content-Type: application/json" -X POST -d '{"phoneNumber": "+917420840576"}' http://localhost:8000/otp
```

_Be sure to include the country code in the phone number_

Response

```json
{
  "status": 202,
  "message": "success",
  "data": "OTP sent successfully"
}
```
---
### Verify OTP

Verify a user's OTP by sending a POST request to the /verify endpoint with the following body that contains the phone number and the OTP code received by the user

POST /verifyOTP

Request Body

```json
{
  "user": {
    "phoneNumber": "<phone-number-with-country-code>"
  },
  "code": "<code here>"
}
```

```bash
curl -H "Content-Type: application/json" -X POST -d '{"user": {"phoneNumber": "+917420840576"}, "code":"795279"}' http://localhost:8000/verifyOTP
```

Response

```json
{
  "status": 202,
  "message": "success",
  "data": "OTP verified successfully"
}
```
---