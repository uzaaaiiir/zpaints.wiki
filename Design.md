# System Architecture Design
## Frontend
- **Technology**: React - Component-based architecture allows for efficient updates and rendering of dynamic data.
- **Integration**: Frontend will make HTTP requests to the backend for data retrieval and processing. `Fetch` API can be used to handle these requests. 

## Backend
- **Framework**: Given we are using a monolithic architecture, _Node.js with Express.js_ will be used. Express.js simplifies the creation of web servers and API endpoints, making it easier to handle requests and responses. 
- **Functionality**: The backend will handle business logic, authentication (proxied to an authentication server), database operations, and serve API endpoints for the frontend to consume. 

### Why a monolithic structure?
- **Simplicity**: This project is not anticipated to scale enormously. As such, for the ease of development, testing, deployment, and maangement, it is being built as a monolith.
- **Performance**: Internal calls in a monolithic application can be made faster than inter-service calls in a microservices architecture.
- **Debugging and Testing**

**Future Considerations**
- Scalability: Although a monolith can be scaled vertically easily, horizontal scaling required more thought. 
- Technology Stack: Due to tightly coupling the structure of the application, cannot change the technologies integrated into the monolothic application. Would not be able to adopt new technologies or frameworks that have specific functionalities useful to application. 

## Database
- **System**: PostgreSQL
- **Description**: PostgreSQL is a powerful, open-source object-relational database system. It will store and manage all application data, including user profiles, product information, orders, and reviews. PostgreSQL's robust feature set, including ACID compliance, support for complex queries, and reliability, makes it an excellent choice for the ZPaints e-commerce platform.

### SQL vs NoSQL
- **SQL**: 
  - Pros: 
    - <u>Structured Data and Relations</u>: Allows for handling structures data and relationships between entitites. 
    - <u>ACID Properties</u>: Ensure Atomicity, Consistency, Isolation, and Durability, which are crucial for transactions in the context of e-commerce where processing and payment transactions are necessary.
    - <u>Complex Queries</u>
  - Cons:
    - <u>Scalability</u>: Can be easily vertically scaled, but horizontal scaling is more complex.
    - <u>Schema Rigidity</u>: Changes to the database schema require migrations, which can be difficult as application evolves. 

- **NoSQL**:
  - Pros:
    - <u>Flexibility</u>: NoSQL databases, like MongoDB, offer schema flexibility, allowing you to easily modify data structures as your application grows or as requirements change.
    - <u>Scalability</u>: They are designed for easy horizontal scaling, making it simpler to distribute data across multiple servers as your user base grows.
    - <u>High Performance for Specific Workloads</u>: NoSQL databases can provide faster access to data, particularly for key-value pairs, document-based information, or wide-column stores.
  - Cons: 
    - <u>Transaction Support</u>: While some NoSQL databases have made strides in supporting transactions, they may not always offer the same level of support for complex transactions as SQL databases, which could be a limitation for e-commerce platforms.
    - <u>Complexity of Data Relationships</u>: If an application relies heavily on interrelated data, managing these relationships can be more compelx in a NoSQL setup due to the lack of built-in support for joins or other relational operations. 

**Decision**: ZPaints E-commerce application built upon certain relationships between users, products, reviews, custom designs, and orders. To manage complex queries and ensure the consistency of structured data, an <u>SQL database</u> would be best. Furthermore, there is no anticipation for there to be a large scale change in the schema. 

### Database Integration:
- **`pg` Package**: The `pg` package will be used to connect the Node.js application with the PostgreSQL database. It is a collection of Node.js modules for interfacing with your PostgreSQL database. It supports pooled connections, parameterized queries, transactions, and more, offering both callback-based and promise-based interactions.
```js
const { Pool } = require('pg');
const pool = new Pool({
  user: 'dbuser',
  host: 'localhost',
  database: 'zpaints_db',
  password: 'dbpassword',
  port: 5432,
});

// Query example
pool.query('SELECT NOW()', (err, res) => {
  console.log(err, res);
  pool.end();
});

```

## Authentication 
- We will utilize a third-party authentication service to simplify the process of handling user authentication. Options:
  - **Auth0**
    - <u>Features</u>: Auth0 provides a universal authentication and authorization platform for web, mobile, and legacy applications. It supports a wide range of identity providers, including social logins (Google, Facebook, etc.), enterprise identities (LDAP, AD), and username/password. Also offers features like MFA and user management.
    - <u>Integration</u>: Auth0 offers SDKs and APIs that make it straightforward to integrate with Node.js applications. 
  - **Okta**
    - <u>Features</u>: Okta is an identity management service that provides cloud software for enterprises to handle user authentication and authorization with support for social login, multifactor authentication, and enterprise federation. It's designed for scalability and ease of use, offering comprehensive APIs and client SDKs. 
    - <u>Integration</u>: Okta's Node.js SDK and API
  - **Firebase Authentication**
    - <u>Features</u>: Part of Google's Firebase platform, Firebase Authentication provides backend servics, SDKs, and UI libraries to authenticate users to your app. It supports authentication using passwords, phone numbers, popular federated identity providers (i.e., Google, Facebook, Twitter, etc.).
    - <u>Integration</u>: Easy integration into Node.js applications.
  - **Amazon Cognito**
    - <u>Features</u>: Amazon Cognito provides authentication, authorization, and user management for your web and mobile apps. Users can sign in directly with a username and password or through third-party identity providers.
    - <u>Integration</u>: Cognito integrates well with Node.js applications, offering SDKs and APIs for adding user sign-up, sign-in, and access control to your app.

### Authentication Server Decision 
**Firebase Authentication**
- Easy of Integration: Firebase Authentication is known for its simplicity and ease of integration, especially with Node.js. The Firebase SDK provides a straightforward setup process, and you can have basic authentication running in a matter of hours.
- Comprehensive Documentation: Google provides extensive documentation and a wealth of tutorials for Firebase Authentication, which can significantly speed up the development process. The documentation covers a variety of use cases and includes code samples that can be directly implemented or easily adapted to your needs.
- Built-in UI Components: Firebase Authentication offers pre-built UI components for both web and mobile applications. These can save a considerable amount of time since you won't need to design and develop authentication screens from scratch.
- Support for Multiple Authentication Methods: It supports a wide range of authentication methods out of the box, including email and password, phone authentication, and various OAuth providers like Google, Facebook, Twitter, and GitHub. This flexibility allows you to quickly implement multiple authentication methods without additional backend complexity.
- Free Tier: Firebase offers a generous free tier, which is typically more than enough for development and initial production use. This can be particularly appealing if you're looking to minimize costs in the early stages of your project.
- Integration with other Firebase Services 

## Payment Processing
- **Stripe**
    - Renowned for its extensive API customization, making it a robust choice for developers looking to tailor the payment processing closely to the business needs. It supports a wide range of payment methods, both online and in-person, and offers transparent transaction fees. Additionally, Stripe's integration with accounting software and e-commerce platforms can streamline operations for your ZPaints platform. The service provides 24/7 customer support, which could be invaluable during the tight development window.

- **PayPal**
    - PayPal is another excellent option, especially for first-time users who prioritize ease of setup and a trusted, well-known platform. It offers a straightforward integration process, potentially reducing development time. PayPal's broad acceptance and familiarity to consumers can enhance the trustworthiness of your checkout experience. Its transaction fees are competitive, although you should be aware of its somewhat complex pricing structure depending on transaction types and currencies

### Choice for Payment Processing
- **Stripe**
    - <u>API Customization</u>: Stripe's extensive documentation and customizable API make it an excellent match for developers looking to tailor the payment process to the application's specific requirements. This flexibility is crucial for ZPaints, allowing for a seamless integration that matches the site's aesthetic and functional needs.
    - <u>Ease of Integration</u>: Stripe offers a developer-friendly setup that can significantly reduce integration time. Its comprehensive API and wide range of client libraries for different programming languages, including Node.js, ensure a smooth integration process.
    - <u>Support for Online Transactions</u>:  Given that ZPaints is an e-commerce platform, Stripe's robust support for online transactions, including support for over 135 currencies and customizable payment forms, is essential. This global currency support is vital for ZPaints' potential international customer base.
    - <u>Transparent Pricing</u>: Stripe's clear, flat-rate pricing structure simplifies budget planning for the project. The transparency in transaction fees helps in forecasting operational costs without worrying about hidden charges.
    - <u>24/7 Support and Integrations</u>: Access to 24/7 support and a wide array of integration options with accounting software and e-commerce platforms can streamline operations and troubleshooting, ensuring ZPaints maintains a focus on growth and user experience.

## Deployment
- **Heroku**
    - <u>Features</u>: Heroku is known for its simplicity and ease of use. It offers a fully managed platform that allows developers to focus on their application code rather than server management. Heroku supports automatic deployment from Git repositories, a range of add-ons for databases, email services, and more, and it scales with a simple command or automatically.
    - <u>Best For</u>: Developers looking for a quick and straightforward deployment process without the need for deep infrastructure management.
- **AWS Elastic Beanstalk**
    - <u>Features</u>: AWS Elastic Beanstalk is an orchestration service offered by Amazon Web Services for deploying applications which automates the deployment process (including provisioning, load balancing, auto-scaling) and infrastructure management. It supports several programming languages and frameworks, including Node.js.
    - <u>Best For</u>: Projects that might benefit from the vast array of AWS services and require scalability and robust infrastructure without the complexity of managing it directly.
- **DigitalOcean App Platform**
    - <u>Features</u>: DigitalOcean's App Platform is a Platform as a Service (PaaS) offering that allows you to build, deploy, and scale apps quickly. It supports automatic deployment from GitHub, GitLab, and Bitbucket. The platform automatically manages the infrastructure, including databases, runtime, and scaling.
    - <u>Best For</u>: Startups and businesses looking for an affordable and scalable solution with minimal operational overhead.
- **Microsoft Azure App Service**
    - <u>Features</u>: Azure App Service is a fully managed platform for building, deploying, and scaling web apps. It offers built-in infrastructure maintenance, security patching, and scaling. Azure supports a wide range of programming languages, including Node.js, and integrates well with Microsoft's ecosystem.
    - <u>Best For</u>: Enterprises and projects that require integration with various Microsoft services or need extensive scaling and management features.
- **Google Cloud App Engine**
    - <u>Features</u>: Google Cloud App Engine is a fully managed, serverless platform for developing and hosting web applications at scale. It offers automatic scaling, versioning, and support for multiple environments. App Engine is a good choice for applications that need to leverage other Google Cloud services.
    - <u>Best For</u>: Applications that need to scale automatically with traffic and require tight integration with Google Cloud's suite of products.

### Deployment Choice
- **Heroku**
  - <u>Ease of Use</u>: Heroku is known for it's developer-friendly setup and operation. It allows for quick deployment directly from a Git repository, making it ideal for a project with a tight development timeframe. This reduces the time and effort required for deployment and updates. 
  - <u>Scalability</u>: Heroku offers scalability features to allow you to easily scale the application's compute resources with simple commands or automatically, based on demand. This is crucial for an e-commerce platform like ZPaints, which may experience variable traffic. 
  - <u>Managed Services</u>: Heroku provides managed services, including PostgreSQL databases, which aligns with your choice of PostgreSQL for the project. This simplifies management of the database environment. 
  - <u>Cost-Effectiveness</u>: Heroku offers a range of pricing plans, including a free tier for development and small-scale applications. As ZPaints grows, the pricing plan can be upgraded to a higher tier to accommodate needs.
  - <u>Add-ons and Integrations</u>: Heroku offers a marketplace of add-ons for various services such as email sending, monitoring, and analytics, which can enhance the functionality of your application without the need for additional infrastructure setup.
  - <u>Developer Ecosystem</u>: The extensive documentation, active developer community, and wealth of tutorials and resources make it easier to find solutions to common problems and best practices for deploying and managing applications on Heroku.

# Database Design
## Entity-Relationship Diagram
### Entities
- User: Places order, writes reviews, and requests custom designs. 
- Product: Can be purhased and can have a review written about it.
- Admin: Creates products, and reviews custom design requests.
- Custom Design Request: Created by user, reviewed by admin. 

### Relationships:
- Admin creates Product: One-to-many
- Admin reviews Custom Design Requests: One-to-many
- User purchases Product: Many-to-many
- User reviews Product: Many-to-many
- User requests Custom Design: One-to-many

### ERD
![image](https://github.com/uzaaaiiir/zpaints/assets/79643566/39541b9d-c0db-4758-b66d-3070eaf210b8)

## Relational Database Schema
### User Table
```sql
CREATE TABLE User (
    UserID SERIAL PRIMARY KEY,
    FirstName VARCHAR(255) NOT NULL,
    LastName VARCHAR(255),
    Email VARCHAR(255) UNIQUE NOT NULL,
    PhoneNumber VARCHAR(20),
    Password VARCHAR(255),
    Address TEXT,
    
    IsGuest BOOLEAN DEFAULT FALSE
    Role VARCHAR(50) DEFAULT 'User' -- Roles ('User', 'Admin')
);
```
- Instead of creating a new table for Admin, I chose to implement roles. Simplifies schema and user management.
- RBAC: 'Admin' role will have access to certain functionalities:
  - Backend Logic: When developing API endpoints or server-side logic, includes checks to verify a user's role before allowing access to admin-specific operations.
  - Frontend Restrictions: Frontend will adapt UI based on the user's role, showing or hiding admin-specific sections accordingly. 

### Product Table
```sql
CREATE TABLE Product (
    ProductId SERIAL PRIMARY KEY,
    Name VARCHAR(255) NOT NULL,
    Description TEXT,
    Price DECIMAL(10, 2),
    StockQuantity INT,
    ImageURL TEXT,
    AdminID INT,
    FOREIGN KEY (AdminID) REFERENCES User(AdminID)
);
```

### Category Table
```sql
CREATE TABLE CATEGORY (
    CategoryID SERIAL PRIMARY KEY,
    Name VARCHAR(255) UNIQUE NOT NULL
);
```

### ProductCategory Table
```sql
CREATE TABLE ProductCategory (
    ProductID INT,
    CategoryID INT,
    PRIMARY KEY (ProductID, CategoryID),
    FOREIGN KEY (ProductID) REFERENCES Product(ProductID),
    FOREIGN KEY (CategoryID) REFERENCES Category(CategoryID)
);
```
- Used to connect products to categories (Many-to-many relation).
- Each product can have many categories. 

### Order Table
- Order represents a complete tranaction made by a user. It acts as a high-level overview of a purchase, encapsulating the entirety of a transaction at a single point in time. The Order entity is designed to track the occurrence of a transaction, including who made the purchase, when it was made, and the overall status of the transaction. It does not delve into the specifics of what was purchased.
```sql
CREATE TABLE Order (
    OrderID SERIAL PRIMARY KEY,
    UserID INT,
    Date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    TotalAmount DECIMAL(10, 2),
    Status VARCHAR(50), -- 'Pending', 'Shipped', 'Delivered'
    FOREIGN KEY (UserID) REFERENCES User(UserID)
);
```

### OrderDetail Table
- OrderDetail breaks down the specifics of an order, detailing each item that was purchased within an order. This is necessary for orders containing multiple products, allowing each product's quantity and price to be recorded individually. 
```sql
CREATE TABLE OrderDetail (
    OrderDetailID SERIAL PRIMARY KEY,
    OrderID INT NOT NULL,
    ProductID INT NOT NULL,
    Quantity INT,
    Price DECIMAL(10, 2),
    FOREIGN KEY (OrderID) REFERENCES Order(OrderID),
    FOREIGN KEY (ProductID) REFERENCES Product(ProductID)
)
```

### Review Table
```sql
CREATE TABLE REVIEW (
    ReviewID SERIAL PRIMARY KEY,
    ProductID INT NOT NULL,
    UserID INT NOT NULL, 
    Rating INT CHECK (Rating >= 1 AND RATING <= 5),
    ReviewTitle VARCHAR(255),
    Comment TEXT,
    Date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (ProductID) REFERENCES Product(ProductID),
    FOREIGN KEY (UserID) REFERENCES User(UserID)
);
```

### CustomDesignRequest Table
```sql
CREATE TABLE CustomDesignRequest (
    RequestID SERIAL PRIMARY KEY,
    UserID INT,
    Specifications TEXT,
    PriceRange TEXT,
    Status VARCHAR(255) DEFAULT 'Pending',
    DateSubmitted TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (UserID) REFERENCES User(UserID)
);
```

# API Development
## Product and Category Management
| Category | ROLE     | API      | DESCRIPTION   |  REQUEST | RESPONSE |
|----------|----------|----------|---------------|----------|----------|
| Product | All | `GET /api/category` | Retrieves a list of product categories. | ----- | `[{ "categoryId": "", "name": "" }]` |
| Product | All | `GET /api/product?category=<categoryId>` | Retrieves a list of products, optionally filtered by category. | ----- | `[{ "productId": "", "name": "", "description": "", "price": "", "stockQuantity": "", "imageUrl": "", "categories": ["", ""] }]` |
| Product | All | `GET /api/product` | Retrieves all products. | ----- | `{ "productId": "", "name": "", "description": "", "price": "", "stockQuantity": "", "imageUrl": "", "categories": ["", ""] } |
| Product | All | `GET /api/product/{productId}` | Retrieves details of a specific product. | ----- | `{ "productId": "", "name": "", "description": "", "price": "", "stockQuantity": "", "imageUrl": "", "categories": ["", ""] }` |
| Product | Admin | `POST /api/admin/product` | Allows an admin to add a new product to the catalog. | `{ "name": "", "description": "", "price": 0, "stockQuantity": 0, "imageURL": "", "categories": ["categoryId1", "categoryId2"] }` | `{ "productId": "", "name": "", "description": "", "price": 0, "stockQuantity": 0, "imageURL": "", "categories": ["categoryId1", "categoryId2"] }` |
| Product | Admin | `PUT /api/admin/product/{productId}` | Allows an admin to update details of an existing product. | `{ "name": "", "description": "", "price": 0, "stockQuantity": 0, "imageURL": "", "categories": ["categoryId1", "categoryId2"] }` | `{ "productId": "", "name": "", "description": "", "price": 0, "stockQuantity": 0, "imageURL": "", "categories": ["categoryId1", "categoryId2"] }` |
| Product | Admin | `DELETE /api/admin/product/{productId}` | Allows an admin to remove a product from the catalog. | ----- | `{ "message": "Product successfully deleted" }` |
| User | Guest | `POST /api/user/register` | Creates a new user account. | `{ "name": "", "email": "", "password": "", "address": "" }` | `{ "userId": "", "name": "", "email": "", "address": "" }` |
| User | User | `POST /api/user/login` | Authenticates a user and returns a token. | `{ "email": "", "password": "" }` | `{ "token": "" }` |
| User | User | `GET /api/user/profile` | Retrieves the profile of the currently logged-in user. | ----- | `{ "userId": "", "name": "", "email": "", "address": "" }` |
| User | Admin, User | `PUT /api/user/profile` | Allows a user to update their profile information. | `{ "name": "New Name", "email": "newemail@example.com", "address": "New Address" }` | `{ "message": "Profile updated successfully", "user": { "userId": "", "name": "", "email": "", "address": "" } }` |
| User | User | `DELETE /api/user/profile` | Allows a user to delete their account permanently. | ----- | `{ "message": "Account deleted successfully" }` |
| User | Admin | `GET /api/admin/user` | Allows admin to view all users. | ----- | `[{ "userId": "", "name": "", "email": "", "address": "" }]`  |
| Order | User, Guest | `POST /api/order` | Creates a new order for the logged-in user or guest user. | `{ "items": [{"productId": "", "quantity": ""}], "address": "" }` | `{ "orderId": "", "totalAmount": "", "status": "Pending", "date": "" }` |
| Order | Admin, User | `GET /api/user/{userId}/order` | Retrieves a list of orders placed by a specific user. | ----- | `[{ "orderId": "", "totalAmount": "", "status": "", "date": "" }]` |
| Review | User, Guest | `POST /api/product/{productId}/review` | Allows a user to post a review for a product. | `{ "rating": "", "comment": "" }` | `{ "reviewId": "", "productId": "", "userId": "", "rating": "", "comment": "", "date": "" }` |
| Custom Design | User, Guest | `POST /api/customDesign` | Allows a user to submit custom design requests. | `{ "specifications": "" }` | `{ "requestId": "", "status": "Pending", "dateSubmitted": "" }` |
| Custom Design | Admin | `GET /api/admin/customDesign` | Allows an admin to retrieve all the custom design requests. | ----- | `[{ "requestId": "", "status": "Pending", "dateSubmitted": "" }]` |