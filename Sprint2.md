# **Sprint 2 Report - Sportify**

## **Work Completed in Sprint 2**

During Sprint 2, our backend team focused on enhancing authentication, implementing profile management, improving API documentation, and ensuring better test coverage. Our frontend team worked on integrating the backend with the frontend and implemented unit and Cypress tests.

### **1. Backend Enhancements**

- **Implemented JWT-based authentication:** Users receive a JWT token upon signup/login, which is required for accessing protected endpoints.
- **Profile Management APIs:**
  - `POST /profile`: Creates a new user profile.
  - `GET /profile`: Fetches user profile with authentication.
  - `PUT /profile`: Allows updating user details securely.
- **API Documentation:** We integrated **Swagger UI** to document all backend endpoints for better usability.
- **Unit Testing:** Developed unit tests for authentication, profile management, and API responses.

### **2. Frontend Enhancements**

- **Integration with Backend:** The frontend now communicates with the backend over `localhost:8080`.
- **Login Process Demonstration:** The login form sends credentials to the backend, receives a JWT token, and stores it for authenticated API requests.
- **Testing Implementation:**
  - **Cypress Test:** A basic test that verifies UI elements and API interactions.
  - **Unit Tests:** Implemented unit tests with a 1:1 function-to-test ratio.

## **3. Unit Tests & Cypress Test**

### **Frontend Tests**

- **Cypress Test:**
  - A simple Cypress test that verifies login functionality.
- **Unit Tests:** Implemented tests for React components and API calls.

### **Backend Tests**

- **Authentication Tests:**
  - Ensured proper JWT generation and validation.
  - Tested login/signup error handling.
- **Profile API Tests:**
  - Verified POST, GET, and PUT operations for profile management.
  - Ensured unauthorized requests fail correctly.

## **4. API Documentation & Backend Endpoints**

We used **Swagger UI** to document all backend API endpoints. To access the Swagger UI and test all API calls, start the backend server using the `air` command and visit:  
`http://localhost:8080/v1/swagger/index.html#/`

### **Authentication APIs**

#### `POST /auth/signup`

- **Description:** Registers a user and returns a JWT token.
- **Required Body:**
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword"
  }
  ```
- **Success Response (201):**
  ```json
  {
    "token": "JWT_TOKEN_HERE"
  }
  ```
- **Error Responses:**
  - `400 Bad Request`: Missing fields or invalid data.
  - `500 Internal Server Error`: Server failure.

#### `POST /auth/login`

- **Description:** Logs in a user and returns a JWT token.
- **Required Body:**
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword"
  }
  ```
- **Success Response (200):**
  ```json
  {
    "token": "JWT_TOKEN_HERE"
  }
  ```
- **Error Responses:**
  - `400 Bad Request`: Missing fields or invalid format.
  - `401 Unauthorized`: Invalid credentials.
  - `500 Internal Server Error`: Server failure.

### **Profile Management APIs**

#### `POST /profile`

- **Description:** Creates a user profile.
- **Headers:**
  ```
  Authorization: Bearer JWT_TOKEN_HERE
  ```
- **Required Body:**
  ```json
  {
    "email": "user@example.com",
    "first_name": "John",
    "last_name": "Doe",
    "age": 25,
    "gender": "Male",
    "sport_preference": ["Football", "Tennis"]
  }
  ```
- **Success Response (201):**
  ```json
  {
    "data": {
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "age": 25,
      "gender": "Male",
      "sport_preference": ["Football", "Tennis"]
    }
  }
  ```
- **Error Responses:**
  - `400 Bad Request`: Missing fields or invalid data.
  - `401 Unauthorized`: Invalid or missing token.
  - `409 Conflict`: Profile already exists.
  - `500 Internal Server Error`: Server failure.

#### `GET /profile`

- **Description:** Fetches the authenticated user's profile.
- **Headers:**
  ```
  Authorization: Bearer JWT_TOKEN_HERE
  ```
- **Success Response (200):**
  ```json
  {
    "data": {
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "age": 25,
      "gender": "Male",
      "sport_preference": ["Football", "Tennis"]
    }
  }
  ```
- **Error Responses:**
  - `401 Unauthorized`: Invalid or missing token.
  - `500 Internal Server Error`: Server failure.

#### `PUT /profile`

- **Description:** Updates the authenticated user's profile.
- **Headers:**
  ```
  Authorization: Bearer JWT_TOKEN_HERE
  ```
- **Required Body:**
  ```json
  {
    "first_name": "John",
    "last_name": "Doe",
    "age": 26,
    "gender": "Male",
    "sport_preference": ["Football", "Tennis"]
  }
  ```
- **Success Response (200):**
  ```json
  {
    "data": {
      "email": "user@example.com",
      "first_name": "John",
      "last_name": "Doe",
      "age": 26,
      "gender": "Male",
      "sport_preference": ["Football", "Tennis"]
    }
  }
  ```
- **Error Responses:**
  - `400 Bad Request`: Missing fields or invalid data.
  - `401 Unauthorized`: Invalid or missing token.
  - `500 Internal Server Error`: Server failure.

---