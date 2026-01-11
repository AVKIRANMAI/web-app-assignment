# Web Application Fundamentals – Assignment

## Q1. Role of Frontend (FE)

Frontend (FE) is the visible part of a web application that users interact with.

![Frontend vs Backend](frontend-backend.png)

### User Interface
Frontend is responsible for designing the layout of the website. It includes buttons, forms, colors, fonts, and overall appearance using HTML, CSS, and JavaScript.

### User Interaction
Frontend handles user actions like clicking, typing, scrolling, and navigation. It provides instant feedback such as alerts and validations.

### Communication with Backend
Frontend sends requests to the backend using APIs and displays the received data to users.

---

## Q2. Role of Backend (BE)

Backend (BE) works behind the scenes and manages application logic and data.

### Server-side Processing
Backend processes user requests and applies rules before sending a response.

### Database Handling
Backend stores and retrieves data such as user details, orders, and transactions from databases.

### Security and Authentication
Backend verifies users, manages login systems, and protects sensitive information.

---

## Q3. Business Logic

Business logic refers to rules that decide how an application behaves based on business requirements.

### Examples

1. **Online Shopping**
   - Discount applied only if total amount exceeds a limit.
   - Order allowed only if product is in stock.

2. **Banking Application**
   - Money transfer allowed only if balance is sufficient.
   - Daily transaction limits applied.

3. **Food Delivery App**
   - Restaurants shown only if they are open.
   - Delivery fee calculated based on distance.

---

## Q4. Client–Server Model

The Client–Server Model divides work between users and servers.

![Client Server Model](client-server.png)

### Client
Client is the user’s browser or device that sends requests and shows responses.

### Server
Server processes requests, runs backend code, and accesses databases.

### Communication
Client and server communicate using HTTP or HTTPS requests and responses.

---

## Q5. Three-Tier Architecture

Three-Tier Architecture separates a web application into three layers.

![Three Tier Architecture](three-tier.png)

### Presentation Layer
This is the frontend layer responsible for user interface.

### Application (Business) Layer
This layer contains business logic and processes data.

### Data Layer
This layer manages databases and stores application data.

### Why it is Used
- Better organization
- Easy maintenance
- Improved security
- Scalability

---

## Q6. JavaScript as a Backend Language

JavaScript is used as a backend language mainly through Node.js.

### Performance
JavaScript supports asynchronous processing, which helps handle many users efficiently.

### Ecosystem
JavaScript has a rich ecosystem with many libraries available through npm.

### Popular Backend Frameworks
- Express.js
- NestJS
- Fastify
