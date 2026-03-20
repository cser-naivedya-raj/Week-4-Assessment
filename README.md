# Week 4 Assessment

Five Spring Boot REST API projects built as part of the Week 4 assessment for the Java Fullstack course.

---

## What's inside

### 1. Online Food Order Management System
A simple food ordering backend. You can place orders, view them, update them, and cancel them. Cancellation doesn't delete the order — it just sets the status to `CANCELLED`. Used an in-memory `Map` for storage.

### 2. Library Book Borrowing System
Manages books in a library. Supports adding, updating, and deleting books, plus borrow and return operations. Keeps track of available and borrowed copies separately so you can't borrow what isn't there.

### 3. Bank Account Management System
Basic banking system with account creation and transactions. Deposit and withdrawal both have validation — you can't withdraw more than your balance and amounts have to be positive. Also uses in-memory `Map` storage.

### 4. Hospital Management System
This one uses MySQL and JPA. Doctors can have multiple appointments (one-to-many). Appointments are paginated and sorted by scheduled time. Deleting a doctor automatically removes their appointments too. Used DTOs to avoid exposing entities directly.

### 5. E-Commerce Order Management System
The most feature-heavy one. Customers can place orders, and everything is backed by MySQL. Has soft delete for customers (they're never actually removed from the DB), audit fields that auto-populate on create/update, and optimistic locking on orders to handle concurrent updates. Total amount is calculated server-side — the client never sends it. Also has a revenue summary endpoint that groups total earnings by customer.

---
