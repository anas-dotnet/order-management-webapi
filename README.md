# Order Management System – ASP.NET Core Web API

## Overview
This project is a backend Order Management System developed using ASP.NET Core Web API.  
The main goal of this project was to understand how real-world backend systems handle authentication, authorization, and business workflows beyond basic CRUD operations.

---

## What I Implemented

### Authentication & Authorization
- Implemented JWT-based authentication
- Role-based authorization for Admin and Customer users
- User identity is taken from JWT claims instead of request inputs

### Order Management Flow
- Customers can place orders and view only their own orders
- Admin users can manage order status
- Order status follows a controlled lifecycle: Pending → Approved → Shipped → Delivered



### Business Logic Handling
- Centralized logic to validate order status transitions
- Prevents inconsistent order states

### Data Consistency
- Used database transactions to ensure order creation is atomic
- Prevents partial data persistence in case of failures

### Exception Handling
- Implemented a global exception handling middleware
- Keeps controllers clean and ensures consistent error responses

### API Documentation
- Swagger UI integrated for testing APIs
- JWT authorization enabled in Swagger

---

## Technologies Used
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- JWT Authentication
- Swagger / OpenAPI

---

## Project Structure


---

## Important API Endpoints

### Authentication
- `POST /api/users/login`
- `POST /api/users/register`

### Orders
- `POST /api/orders/placeorder`
- `GET  /api/orders/myorders `
- `PUT /api/orders/{orderId}/updatestatus` (Admin only)

### Products
- `POST api/products/create`
- `GET  api/products/getallproducts `
- `PUT api/productsupdate/{id}` (Admin only)
---

## How to Run
1. Clone the repository
2. Update the SQL Server connection string in `appsettings.json`
3. Run database migration using `Update-Database`
4. Run the project and test APIs using Swagger

---

## Future Improvements
- Pagination for large datasets
- Additional admin reporting features
- Email notifications

---

## Author
Developed by **Mohamad Anas**  
.NET Backend Developer

