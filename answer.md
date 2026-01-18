1. What is a Database Relationship?

A database relationship is a connection between two or more tables in a database.
It helps us understand how data in one table is related to data in another table.

Instead of storing everything in one big table, databases are divided into multiple tables, and relationships connect them together.

Why relationships are important:

Avoid data duplication

Keep data organized

Maintain data consistency

Make querying data easier

2. Types of Database Relationships

There are three main types of database relationships:

One-to-One (1:1)

One-to-Many (1:N)

Many-to-Many (M:N)

Each of these is commonly used in e-commerce applications.

3. One-to-One Relationship (1:1)
Definition:

In a One-to-One relationship, one record in Table A is related to only one record in Table B, and vice versa.

E-commerce Example:

User ↔ UserProfile

One user has only one profile

One profile belongs to only one user

Tables Example:

Users Table

user_id	email
1	user1@gmail.com

UserProfiles Table

profile_id	user_id	address
101	1	Delhi
Diagram:
User (1) ──────── (1) UserProfile

Usage in E-commerce:

User and UserProfile

Product and ProductSpecification

Order and Invoice

4. One-to-Many Relationship (1:N)
Definition:

In a One-to-Many relationship, one record in Table A can be related to many records in Table B, but each record in Table B is related to only one record in Table A.

E-commerce Example:

User → Orders

One user can place many orders

Each order belongs to only one user

Tables Example:

Users Table

user_id	name
1	Rahul

Orders Table

order_id	user_id	total
201	1	500
202	1	1200
Diagram:
User (1) ──────── (Many) Orders

Usage in E-commerce:

User → Orders

Category → Products

Order → OrderItems

5. Many-to-Many Relationship (M:N)
Definition:

In a Many-to-Many relationship, multiple records in Table A can be related to multiple records in Table B.

To handle this, we use a junction (bridge) table.

E-commerce Example:

Products ↔ Orders

One order can contain many products

One product can appear in many orders

Tables Example:

Products Table

product_id	name
1	Laptop
2	Mouse

Orders Table

order_id
101
102

OrderProducts Table (Junction Table)

order_id	product_id
101	1
101	2
102	1
Diagram:
Orders ──< OrderProducts >── Products

Usage in E-commerce:

Orders ↔ Products

Users ↔ Roles

Products ↔ Tags

6. Summary Table
  Relationship Type	Description	E-commerce Example
  One-to-One	One record linked to one record	User ↔ Profile
  One-to-Many	One record linked to many	User → Orders
  Many-to-Many	Many records linked to many	Orders ↔ Products
7. Conclusion

Database relationships are a core concept in database design.
In e-commerce applications, relationships help manage users, products, orders, payments, and more efficiently.

Understanding these relationships helps in:

Writing better queries

Designing scalable databases

Building real-world applications
