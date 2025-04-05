<h1>📱 <strong>HealthMart Application – Full Feature Set</strong></h1>

<h2>1. User Roles</h2>

<h3>👨‍💼 Seller</h3>
<ul>
  <li>Can add, view, and manage stock.</li>
  <li>Generate monthly bills.</li>
  <li>Filter buyers based on purchase history.</li>
  <li>Apply discounts to selected products or buyers.</li>
</ul>

<h3>👩‍💻 Buyer</h3>
<ul>
  <li>Can browse and purchase medicines.</li>
  <li>Add items to a shopping cart.</li>
  <li>Complete billing and payment (Cash on Delivery or Online Payment).</li>
</ul>

<hr>

<h2>2. Core Application Pages & Features</h2>

<h3>🔐 A. Login Module</h3>
<ul>
  <li><strong>Login Page (Shared for Both Buyer and Seller)</strong></li>
  <li>Enter username and password to access the system.</li>
  <li>Forgot Password option for recovery.</li>
  <li>Role-based access (Seller/Buyer).</li>
  <li>New account registration option for Buyers and Sellers.</li>
</ul>

<h3>🛒 B. Seller Module</h3>

<h4>📊 Dashboard (Seller Home Page)</h4>
<ul>
  <li>Overview of stock levels.</li>
  <li>Recent sales summary.</li>
  <li>Total revenue, pending bills, and best-selling products.</li>
</ul>

<h4>📦 Manage Stock</h4>
<ul>
  <li>Add new stock with details like product name, category, price, and quantity.</li>
  <li>Edit and delete existing stock items.</li>
  <li>Set product status as "In Stock" or "Out of Stock".</li>
</ul>

<h4>🧾 Generate Monthly Bills</h4>
<ul>
  <li>Generate bills for monthly sales.</li>
  <li>View all previous bills.</li>
  <li>Export bills as PDFs.</li>
</ul>

<h4>🔍 Filter Buyers</h4>
<ul>
  <li>Search and filter buyers based on purchase history.</li>
  <li>View detailed purchase data for each buyer.</li>
</ul>

<h4>💸 Apply Discount</h4>
<ul>
  <li>Apply percentage-based or flat-rate discounts to specific products or categories.</li>
  <li>Schedule discounts for future dates.</li>
  <li>Track discount usage and sales impact.</li>
</ul>

<h3>🛍️ C. Buyer Module</h3>

<h4>🛒 Main Page (Product List)</h4>
<ul>
  <li>Search bar to find products by name or category.</li>
  <li>Filters to narrow results by category, price, availability, or rating.</li>
  <li>"Add to Cart" button for quick shopping.</li>
</ul>

<h4>📄 Product Details Page</h4>
<ul>
  <li>Detailed view of a selected product.</li>
  <li>Product name, price, description, and stock status.</li>
  <li>Option to add multiple quantities to the cart.</li>
</ul>

<h4>🛒 Shopping Cart</h4>
<ul>
  <li>View all added products with quantity and total cost.</li>
  <li>Update quantities or remove items from the cart.</li>
  <li>Proceed to the Checkout button.</li>
</ul>

<h4>💳 Checkout Page</h4>
<ul>
  <li>Select payment method (Cash on Delivery or Online Payment).</li>
  <li>Display order summary with total price and applicable discounts.</li>
  <li>Confirm and place order.</li>
</ul>

<h4>🗂️ Order History</h4>
<ul>
  <li>View all past orders with details like order status, total price, and payment method.</li>
  <li>Review and ratings.</li>
</ul>

<hr>

<h2>3. Common Features</h2>

<h4>📂 Header with Navigation</h4>
<ul>
  <li><strong>For buyers:</strong> Search bar, filter options, cart button, and user profile.</li>
  <li><strong>For sellers:</strong> Add stock, view stock levels, and bills.</li>
</ul>

<h4>📄 Footer</h4>
<ul>
  <li>Privacy policy, terms and conditions, and contact information. (optional)</li>
</ul>

<hr>

<h2>4. Technology Stack</h2>
<ul>
  <li><strong>Frontend:</strong> HTML, CSS, JavaScript.</li>
  <li><strong>Backend:</strong> Java, JSP, Servlets.</li>
  <li><strong>Database:</strong> PostgreSQL.</li>
  <li><strong>Server:</strong> Apache Tomcat.</li>
  <li><strong>Reports:</strong> JasperReports.</li>
  <li><strong>Payment Gateway Integration:</strong> We’ll see how to do this.</li>
</ul>

<hr>

<h2>5. Project Structure</h2>
<pre>
The HealthMart Application follows a structured, layered architecture to separate concerns and ensure scalability and maintainability:

com.healthmart.application
│
├─── controller
│      ├── LoginController.java
│      ├── SellerController.java
│      └── BuyerController.java
│
├─── model
│      ├── Product.java
│      ├── User.java
│      └── Order.java
│
├─── service
│      ├── UserService.java
│      ├── ProductService.java
│      └── OrderService.java
│
├─── repository
│      ├── ProductRepository.java
│      ├── UserRepository.java
│      └── OrderRepository.java
│
├─── dto
│      ├── UserDTO.java
│      ├── ProductDTO.java
│      └── OrderDTO.java
│
├─── util
│      └── CommonUtilities.java
│
└─── config
       └── AppConfig.java
</pre>

<hr>

