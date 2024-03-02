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

# Database Design

# API Development
