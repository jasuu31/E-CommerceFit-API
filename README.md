# E-commerce Backend API

## Project Overview
I built a complete backend for an e-commerce store with the following features:
- User registration and authentication
- Product catalog management
- Shopping cart functionality
- Order processing system
- Secure API endpoints

## Setup Instructions
1. Clone the repository
2. Run `npm install` to install dependencies
3. Create a `.env` file with your database connection string and JWT secret (e.g., `MONGO_URI`, `JWT_SECRET`).
4. Run `npm run dev` to start the server
5. Use Postman or curl to test the API endpoints

## Code Structure
- **`src/models/`**: Mongoose schemas and data models defining the database structure (e.g., User, Product, Cart, Order).
- **`src/controllers/`**: Core endpoint logic (e.g., `productController.js` handles CRUD functions for products including search, pagination, sorting).
- **`src/routes/`**: Express routers connecting frontend paths to respective controller functions.
- **`src/middleware/`**: Reusable functions across routes, such as authentication checks and error handling.
- **`docs/`**: Additional documentation, including detailed API endpoints.
- **`tests/`**: Test suites (Jest/Supertest) for core functionalities.

## Visual Documentation
*(Please add screenshots here demonstrating the functionality, e.g., Postman output for login or fetching products)*
- `![API Request Example](docs/example-screenshot.png)`

## Technical Details
This API is built using Node.js, Express.js, and MongoDB with Mongoose. 
- **Architecture**: A RESTful architecture separating models, views (JSON responses), and controllers.
- **Algorithms & Features**: The platform includes robust filtering, sorting, and pagination logic for fetching products, as well as an indexed full-text search capability configured on the Product schema.
- **Security**: Passwords are mathematically hashed using bcryptjs. User state and authorization are maintained statelessly using JSON Web Tokens (JWT).
- **Data Structures**: The application utilizes normalized MongoDB data models to handle entity relationships safely (e.g., Cart items store references to Products).

## Testing Evidence
The application includes automated unit/integration tests using Jest and Supertest. Examples of test cases covered in the `tests/` folder include:
- **Auth Tests** (`auth.test.js`): Validating successful and failed user logins and registrations.
- **Product Tests** (`products.test.js`): Verifying products can be fetched, created, updated, and deleted securely by administrative roles.
- **Cart & Order Tests** (`cart.test.js`, `order.test.js`): Ensuring users can correctly calculate total costs, manage their cart, and checkout successfully.
To run validation tests locally:
```bash
npm test
```

## API Documentation
Please read the [API Documentation](docs/api-documentation.md) for full endpoint specifications, complete with request/response examples for Auth, Products, Cart, and Orders.
