# E-CommerceFit API


## Project Overview
I built a complete backend for an e-commerce store with the following features:
- User registration and authentication
- Product catalog management
- Shopping cart functionality
- Order processing system
- Secure API endpoints

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
  ```json
  // Request Body Example:
  { "name": "John Doe", "email": "johndoe@example.com", "password": "password123" }
  // Response (201 Created):
  { "success": true, "token": "eyJhbGciOiJIUzI1NiIsIn..." }
  ```
- `POST /api/auth/login` - User login
- `GET /api/auth/profile` - Get user profile

### Products
- `GET /api/products` - Get all products
- `GET /api/products/:id` - Get single product
- `POST /api/products` - Create product (admin)
- `PUT /api/products/:id` - Update product (admin)
- `DELETE /api/products/:id` - Delete product (admin)

### Cart
- `GET /api/cart` - Get user's cart
- `POST /api/cart` - Add item to cart
  ```json
  // Request Body Example:
  { "productId": "647e3a...", "quantity": 1 }
  // Response (200 OK): Updated Cart object 
  ```
- `DELETE /api/cart/:itemId` - Remove item from cart

### Orders
- `POST /api/orders` - Create new order
  ```json
  // Request Body Example:
  {
      "orderItems": [{"productId": "647e3a...", "quantity": 1}],
      "shippingAddress": { "address": "123 Main st", "city": "NYC", "postalCode": "10001", "country": "USA" },
      "totalPrice": 45.99
  }
  ```
- `GET /api/orders` - Get user's orders
- `GET /api/orders/:id` - Get order details

## What I Learned
- **Node.js & Express**: Building robust server-side applications.
- **REST API Design**: Creating clean, predictable, and scalable APIs.
- **Authentication**: Implementing secure stateless user login with JSON Web Tokens (JWT).
- **Database Operations**: Performing CRUD operations efficiently with MongoDB and Mongoose.
- **API Security**: Protecting endpoints from common vulnerabilities, handling errors, and verifying permissions.

## How to Run This Project
1. Clone the repository.
2. Run `npm install` to install dependencies.
3. Create a `.env` file with your database connection string and JWT secret (e.g., `MONGO_URI`, `JWT_SECRET`).
4. Run `npm run dev` to start the server.
5. Use Postman or curl to test the API endpoints.

## Code Structure
- **Models** (`src/models`): Defines database structure using Mongoose schemas.
- **Controllers** (`src/controllers`): Core endpoint logic handling database interaction and HTTP responses.
- **Routes** (`src/routes`): Directs HTTP requests to appropriate controllers.
- **Middleware** (`src/middleware`): Handles cross-cutting concerns like route protection and error checking.
- **Tests** (`tests/`): Houses test suites validating the application's behavior.

## Visual Documentation
*(Note: Please drop screenshots here demonstrating the API functionality such as Postman tests returning successful JSON responses for registration or checkout.)*
- `[PLACEHOLDER: POSTMAN LOGIN SCREENSHOT]`
- `[PLACEHOLDER: POSTMAN FETCH PRODUCTS SCREENSHOT]`

## Technical Details
- **Architecture**: A RESTful architecture separating models, views (JSON responses), and controllers.
- **Algorithms & Features**: The platform includes robust filtering, sorting, and pagination logic for fetching products, as well as an indexed full-text search capability configured on the Product schema.
- **Security**: Passwords are mathematically hashed using bcryptjs. User state and authorization are maintained statelessly using JSON Web Tokens (JWT).
- **Data Structures**: The application utilizes normalized MongoDB data models to handle entity relationships safely (e.g., Cart items store references to Products).

## Testing Evidence
The application includes automated unit and integration tests using **Jest** and **Supertest** ensuring robustness. Tests validate user authentications, product management rules, and cart validations.
**Example Test Case (`tests/auth.test.js`)**:
```javascript
it('should register a new user', async () => {
    const res = await request(app)
        .post('/api/auth/register')
        .send({
            name: 'Test User',
            email: 'testuser@example.com',
            password: 'password123'
        });
    
    expect(res.statusCode).toEqual(201);
    expect(res.body).toHaveProperty('success', true);
    expect(res.body).toHaveProperty('token');
});
```
*To run this validation suite locally, execute `npm test`.*
