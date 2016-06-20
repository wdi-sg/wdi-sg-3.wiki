#What we covered today:
0. Intro to Relational Database Modeling
0. Database Design
0. SQL
0. SQL Lab

#Homework:
1.

***

# 1. Intro to Relational Database Modeling
### Objectives

- Describe the relationship between tables, rows and columns
- Draw entity relationship diagrams with crow's foot notation for ideas for web apps
- Describe how tables relate to each other using foreign keys
- Explain the different relationship types – has_many_through, has_and_belongs_to_many, belongs_to

### Preparation

- Describe how objects have attributes and functionality associated with them

### Jeremiah's Database Normalization Rules
0. Each table should describe only 1 object
0. Each row represents 1 instance of the object
0. Only one data per data box AND no similar columns e.g. Phone no 1 || phone no 2 || phone no 3. Lists within an object should be broken off into associated tables
0. No repetition of row data - common data should be broken off into associated objects
0. Don’t store stuff you can work out easily from other object data
0. YOU CAN BREAK THE RULES as long as it is done consciously and with good reason (e.g. don’t make tables for the sake of making them. Don’t spend too much time creating databases and lose focus on the product, especially when it is in infancy stage and you don’t actually need that complex databases)

# 2. [Database Design Challenge - Model your favourite app!](https://github.com/jeremiahalex/wdi-sg-3/tree/master/day-16-databaseDesign-challenge)

# 3. SQL Setup, Insert, Update and Delete

### Objectives
*After this lesson, students will be able to:*

- Create a database table
- Insert, retrieve, update, and delete a row or rows into a database table

### Preparation
*Before this lesson, students should already be able to:*

- Install **[PostgreSQL](http://www.postgresql.org/)**
- Describe the relationship between tables, rows, and columns
- Draw an ERD diagram
- Explain the difference between table relationships

### Common Postgresql Commands

Here are a list of some common Postgresql commands that you might need:

- `\c` - connect to database
- `\l`
- `\d`
- `\d+`
- `\q`
- `\h` - help

# 4. [SQL Lab](https://github.com/jeremiahalex/wdi-sg-3/tree/master/day-16-SQL-lab)

Links to wdi-sg-3: (https://github.com/jeremiahalex/wdi-sg-3/tree/master/day-5-git-lab)
