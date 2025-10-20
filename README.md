# 🛒 SQL Internship Task 1 — E-Commerce Database Schema

This project presents a **normalized relational database schema** for an **E-Commerce Management System**, developed as part of my **SQL Developer Internship Task**.  
It demonstrates skills in **database design, normalization, and relationship modeling** using **MySQL**.

---

## 📚 Project Overview

The goal of this project is to design a well-structured database for an online shopping platform.  
It covers the following key functionalities:
- User registration and management  
- Product catalog and categories  
- Orders and payments  
- Customer reviews and wishlists  

---

## 🧩 Database Design

The database follows **3rd Normal Form (3NF)** to ensure:
- Minimal data redundancy  
- Clear data relationships  
- High consistency and scalability  

**Main Tables:**
| Table | Purpose |
|-------|----------|
| `users` | Stores customer information |
| `addresses` | Allows multiple addresses per user |
| `categories` | Hierarchical product categories |
| `products` | Product details, stock, and pricing |
| `product_images` | Multiple images per product |
| `orders` | Order header information |
| `order_items` | Line items within an order |
| `payments` | Payment tracking |
| `product_reviews` | User reviews and ratings |
| `wishlists` | Customer wishlists |
| `wishlist_items` | Items in each wishlist |

---

## 🧠 Normalization Summary
- **1NF:** Atomic and unique fields  
- **2NF:** All non-key columns depend on full primary key  
- **3NF:** No transitive dependencies  
- **Referential Integrity:** Enforced via foreign keys with `ON DELETE CASCADE` or `SET NULL`  
- **Storage Engine:** `InnoDB` (supports transactions & FKs)

---

## 🖼️ Entity Relationship Diagram (ERD)

The ER diagram below illustrates table relationships:

![ER Diagram]

**Key Relationships:**
- One user → Many orders  
- One order → Many order_items  
- One product → Many reviews and images  
- One category → Many products  
- One user → Many addresses and wishlists  
- One wishlist → Many wishlist_items (linked to products)

---

task1-ecommerce/
│
├── create_schema.sql                # Database schema (DDL)
├── ER_diagram.png                   # ER diagram image
├── ER_diagram_description.txt       # Text description of relationships
└── README.md                        # Project documentation
