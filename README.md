# 🎬 MovieVerse Mini — SQL Database Project

**MovieVerse Mini** is a **Mini SQL Project** built to design and explore a movie rating database system.  
It demonstrates the use of **SQL concepts** like schema creation, joins, constraints, aggregation, and window functions — using real movie data.

---

## 📘 Project Overview

This project simulates a small-scale **Movie Database System** where:
- Movies, genres, actors, users, and ratings are stored.
- Relationships between entities are managed through link tables.
- Analytical SQL queries are performed to extract meaningful insights.

The database is developed in **PostgreSQL**.

---

## 🧱 Database Design

### 🗂️ Tables Included

| Table Name       | Description |
|------------------|-------------|
| **movies**       | Stores details like title, release year, and duration |
| **genres**       | Contains movie genres |
| **movie_genres** | Many-to-many link between movies and genres |
| **actors**       | Stores actor details |
| **movie_actors** | Many-to-many link between movies and actors |
| **users**        | Contains user details (name and country) |
| **ratings**      | Stores ratings, reviews, and rating dates |

---

## ⚙️ Key Features

### 🧩 Database Creation
- Creates normalized tables with primary and foreign key constraints.  
- Ensures relational integrity across all entities.

### 🎞️ Real Sample Data
- 50 real-world movies (Bollywood + Hollywood)  
- 8 genres  
- 10 actors  
- 5 users  
- 10 ratings with reviews and dates  

### 📊 Analytical SQL Queries
1. **Top 5 Highest Rated Movies**
2. **Movies Rated Above 9 by Indian Users**
3. **Genre-wise Movie Count**
4. **Actor with the Highest Number of Movies**
5. **Average Rating Given by Each User**
6. **Rank Movies by Release Year**
7. **Classify Movies as Classic / Modern / New**
8. **Random Recommended Movie of the Day**

---

## 🧮 Example Queries

### 🔹 Top 5 Highest Rated Movies
```
SELECT m.title, r.rating
FROM movies AS m
JOIN ratings AS r ON m.movie_id = r.movie_id
ORDER BY r.rating DESC
LIMIT 5;
```
### 🔹 Movies Rated Above 9 by Indian Users
```
SELECT m.title, r.rating
FROM movies AS m
JOIN ratings r ON m.movie_id = r.movie_id
JOIN users u ON r.user_id = u.user_id
WHERE r.rating >= 9 AND u.country = 'India';
```

## 🛠️ Setup Instructions

1. Open PostgreSQL or any SQL IDE (e.g., pgAdmin, DBeaver).
  
2. Run the SQL script:
```
\i 'MovieVerse Mini.sql'
```
3.Explore tables using:
```
SELECT * FROM movies;
SELECT * FROM ratings;
```
4.Execute the analytical queries provided at the end of the file.

## 🚀 Use Cases

- Mini SQL Project for college or placement portfolio
- Practice database normalization & relationships
- SQL query writing and analysis practice
- Use dataset for dashboard creation in Power BI / Tableau

## 🧭 Future Enhancements

- Add directors and production companies
- Include box office collection and awards
- Add triggers for auto-updating average ratings
- Visualize insights using dashboards
- Connect with a front-end web app

## 📄 File Included

MovieVerse Mini.sql — Full SQL script (table creation, data, and queries)

## 🏁 Conclusion

The MovieVerse Mini SQL Project provides a complete mini ecosystem for practicing relational database design and SQL analytics with real movie data.
It’s simple, practical, and perfect for beginners looking to enhance SQL skills.
