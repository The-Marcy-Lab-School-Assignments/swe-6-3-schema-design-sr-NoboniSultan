# Short Response: Schema Design and Normalization

Answer each question below. Write in complete sentences (3–5 per answer).

---

## Question 1

The table below stores data for a library's checkout system. Identify every normalization rule it violates and describe how you would fix the schema. You do not need to write SQL — describe the tables you would create and why.

| checkout_id | patron_id | patron_name | patron_email     | book_id | book_title                | author_name       | genres                   |
| ----------- | --------- | ----------- | ---------------- | ------- | ------------------------- | ----------------- | ------------------------ |
| 1           | 10        | Maya Patel  | maya@email.com   | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |
| 2           | 11        | Jordan Kim  | jordan@email.com | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 3           | 10        | Maya Patel  | maya@email.com   | 202     | Beloved                   | Toni Morrison     | Fiction, Historical      |
| 4           | 12        | Sam Torres  | sam@email.com    | 201     | The Left Hand of Darkness | Ursula K. Le Guin | Science Fiction, Fantasy |

This table violates several normalization rules, the first and the third normal form rules. It violates the first normalization rule because the `genres` column contains multiple values in a single field instead of atomic values. It also violates the third rule of normalization because non-key attributes like `patron_name`, `patron_email`, `book_title`, and `author_name` depend on other non-key columns rather than just the primary key. To fix this, I would separate the data into multiple tables: a `patrons` table (patron_id, name, email), a `books` table(book_id, title, author), and a `checkouts` table (checkout_id, patron_id, book_id). I would also create a `genres` table and an association table (e.g., `book_genres`) to handle the many to many relationship between books and genres.

---

## Question 2

Explain the difference between one-to-many relationships and many-to-many relationships by providing a real world example of each. Then describe how each is represented in a relational database. Use the term "association/bridge" table in your response.

A one-to-many relationship occurs when one record in a table is related to many records in another table, such as one author having many books. In a relational database, this is represented by placing a foreign key in the "many" table that references the "one" table. A many-to-many relationship occurs when multiple records in one table relate to multiple records in another, such as students and classes. This is represented using an association (bridge) table that contains foreign keys referencing both tables. The bridge table allows each combination of related records to be stored without duplication.

---

## Question 3

What is referential integrity? How does PostgreSQL enforce it, and why does this enforcement determine the order in which you must create — and drop — tables?

Referential integrity ensures that relationships between tables remain consistent, which means that foreign key values must match existing primary key values in the referenced table. PostgreSQL enforces this using foreign key constraints, which prevent inserting invalid references or deleting rows that are still being referenced. As a result of this enforcement, the parent tables must be created before the child tables so that the references exist when the foreign keys are defined. Similarly, when dropping tables, you must drop child tables first in order to avoid violating these constraints. 

---

## Question 4

Why does an association table need a `UNIQUE (col1, col2)` constraint on its two foreign key columns? What specific problem does this prevent, and why wouldn't making each column individually `UNIQUE` solve it?

An association table needs a `UNIQUE (col1, col2)` constraint to ensure that each pair of foreign keys appears only once. This prevents duplicate relationships, such as the same student being enrolled in the same class multiple times. If each column were individually marked as `UNIQUE`, it would incorrectly restrict the data by allowing each value to appear only once in the entire column. That would break the many-to-many relationship because each entity could only participate in one relationship.

---
