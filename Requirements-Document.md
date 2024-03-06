# Requirements 
- **Goal**: ZPaints is a modern Art Company, that aims to deliver high-quality calligraphy pieces to customers in the form of prints, frames, canvasses, and custom designs. The company also offers custom designs catered to the needs of customers.
- **High-Level Requirements**: 
  - Product listings (with images, descriptions, prices)
  - User accounts (registration, authentication)
  - Shopping cart functionality
  - Custom design requests
  - Order management (placing orders, tracking orders)
  - Payment processing integration
  - Reviews and ratings for products

## Functional Requirements
1. **User Management**
    * Users can register, login/logout, and manage their profiles.
    * Password reset and email verification functionalities.
2. **Product Catalog**
    * Ability to list products with details (name, description, price, category, images).
    * Features for admins to add, update, and remove products.
    * Search and filtering capabilities based on product attributes (e.g., category, price).
3. **Shopping Cart**
    * Users can add items to a shopping cart and modify quantities.
    * Persistent cart that retains items between sessions (optional).
4. **Order Management**
    * Secure checkout process with order confirmation.
    * Order history for users to view past purchases.
    * Admin functionalities to update order status (e.g., processing, shipped, delivered).
5. **Payment Processing**
    * Integration with payment gateways (Stripe/PayPal) for handling transactions.
    * Secure handling of payment information.
6. **Ratings and Reviews**
    * Users can rate products and write reviews.
    * Moderation tools for admins to manage reviews.
7. **Inventory Management**
    * Real-time update of stock levels as orders are placed.
    * Notifications for low stock or out-of-stock items.
8. **Custom Design**
    * Submission and management of custom design submissions.

## Non-Functional Requirements
1. **Performance**
    * Fast response times for user interactions.
    * Scalable architecture to handle peak traffic loads.
2. **Security**
    * Protection against common web vulnerabilities (e.g., SQL injection, XSS).
    * Secure storage of user passwords and sensitive payment information.
    * Compliance with data protection regulations (e.g., GDPR).
3. **Usability**
    * Intuitive API design for easy integration with the frontend.
    * Clear error messages and status codes for troubleshooting.
4. **Reliability**
    * High availability with minimal downtime.
    * Data backup and recovery mechanisms.
5. **Maintainability**
    * Modular design for easy updates and maintenance.
    * Comprehensive documentation for developers.
6. **Scalability**
    * Ability to accommodate growth in users and data volume.
    * Efficient resource utilization to manage costs.

# Domain Analysis
## Key Entities
1. **User**: Users can be buyers with attributes like ID, name, email, password, shipping address, and order history. There could also be artist profiles for individuals who create the calligraphy, including their bio and portfolio.
    * Attributes: UserID, Name, Email, Password, Address
    * Relationships: makes Order, writes Review
2. **Product**: Key attributes include ID, name, description, price, category (e.g., canvas, digital, framed), stock quantity, and images. Products may also have tags for easier searching and categorization.
    * Attributes: ProductID, Name, Description, Price, Category, StockQuantity, ImageURLs
    * Relationships: belongs to Category, has Review, included in Order
3. **Category**
    * Attributes: CategoryID, Name, Description
    * Relationships: contains Product
4. **Order**: Comprises attributes such as ID, date, list of products, quantities, total price, user ID, and status (e.g., pending, completed, shipped).
    * Attributes: OrderID, Date, Status, TotalPrice
    * Relationships: contains Product, made by User
5. **Shopping Cart**: A temporary holding place for items a user intends to purchase, with attributes like ID, user ID, product IDs, quantities, and total price.
    * Attributes: CartID, TotalItems, TotalPrice
    * Relationships: belongs to User, contains Product
6. **Payment**
    * Attributes: PaymentID, Amount, Data, Status
    * Relationships: associated with Order
7. **Review**: Tied to products, with attributes including ID, user ID, product ID, rating score, text, and date.
    * Attributes: ReviewID, Rating, Text, Date
    * Relationships: belongs to Product, written by User
8. **Admin**
    * Specialization of User
    * Relationships: manages Product, updates Order

## Relationships 
- **User to Order**: A user can place multiple orders (1-to-many relationship).
- **Order to Product**: An order can contain multiple products, and a product can be part of multiple orders (many-to-many relationship, usually managed via an OrderItem entity that includes order-specific details like quantity).
- **Product to Review**: A product can have multiple reviews, and a review is associated with one product (1-to-many relationship).
- **User to Review**: A user can write multiple reviews (1-to-many relationship).
- **Category to Product**: A category includes multiple products, but a product belongs to one category (1-to-many relationship).
- **User to ShoppingCart**: A user has one shopping cart (1-to-1 relationship).
- **ShoppingCart to Product**: A shopping cart can contain multiple products (1-to-many relationship).

# Use Cases
* **Actors**
  * Guest User: Any visitor to the site who is not logged in.
  * Registered User: A visitor who has created an account and logged in.
  * Admin: A user with elevated permissions to manage the site. 
* **Use Cases**
  * Browse Products: Available to Guest and Registered Users.
  * Search for Products: Available to Guest and Registered Users.
  * Create Account: Available to Guest Users.
  * Login/Logout: Available to Registered Users.
  * View Product Details: Available to Guest and Registered Users.
  * Add to Cart: Available to Registered Users.
  * Checkout: Available to Registered Users.
  * Post Review: Available to Registered Users.
  * Manage Products: Available to Admins.
  * Process Orders: Available to Admin.
  * View Order History: Available to Registered Users.
  * Manage Profile: Available to Registered Users.
## Use Case Scenarios 
### Browse Products
- **Actor**: Guest User, Registered User
- **Description**: Users can browse the available Islamic Calligraphy products categorized by type, artist, or price range.
- Steps:
  - 1.1. The user visits the ZPaints homepage.
  - 1.2. The user selects a category or uses a filter.
  - 1.3. The system displays the products matching the criteria.
- Extensions:
  - User chooses to view more details about a product.

### Add to Cart
- **Actor**: Registered User
- **Description**: Registered users can add products to their shopping cart.
- Steps:
  - 1.1. The user browses or searches for a product.
  - 1.2. The user selects a product and chooses "Add to Cart."
  - 1.3. The system updates the cart to include the selected product.
- Extensions:
  - User modifies the quantity of a product in the cart.
  - User views the cart and proceeds to checkout.

### Checkout
- **Actor**: Registered User
- **Description**: Users can purchase items in their shopping cart.
- Steps:
  - 1.1. The user reviews their cart and selects "Checkout."
  - 1.2. The user enters shipping and payment information.
  - 1.3. The system processes the payment and confirms the order.
- Extensions:
  - Payment is declined, and the user is prompted to try another payment method.

### Manage Products
- Actor: Admin
- Description: Admins can add, update, or remove products.
- Steps:
  - 1.1. The actor logs into their account with elevated permissions.
  - 1.2. The actor navigates to the product management section.
  - 1.3. The actor selects an action (add, update, remove) and performs it on a product.