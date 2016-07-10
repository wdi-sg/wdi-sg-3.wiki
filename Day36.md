#What we covered today:
0. Continuous Integration
0. Intro to NoSQL w Mongo + Models in Mongoose
0. Lab: Add Models to an API

#Homework:
1. Add Models to Mini Project 3b

***

# 1. Continuous Integration

# 2. Intro to NoSQL w Mongo + Models in Mongoose
### Objectives
- Describe how Mongo databases came about & why they're useful
- Compare and contrast NoSQL with SQL
- Define what a document is in the context of MongoDB

### Preparation
- Create an Express app from scratch
- Use and configure middleware like body-parser to handle form submissions

### MongoDB vs. Relational SQL Databases, Terminology

![](http://4.bp.blogspot.com/-edz2_QrFvCE/UnzBhKZE3FI/AAAAAAAAAEs/bTEsqnZFTXw/s1600/SQL-MongoDB+Correspondence.PNG)

### Installation

You may already have MongoDB installed on your system, lets check in terminal `which mongod` (note the lack of a "b" at the end").

If you get `/usr/local/bin/mongod`, you're golden!

If you get a null response, lets use _Homebrew_ to install MongoDB:

1. Update Homebrew's database (this might take a bit of time)<br>`brew update`
2. Then install MongoDB

 `brew install mongodb`

1. MongoDB by default will look for data in a folder named `/data/db`. We would have had to create this folder, but Homebrew did it for us (hopefully).
   1. run this command in your terminal:
```shell
[ ! -d /data/db ] && sudo mkdir -p /data/db && sudo chown -R $(whoami) /data/db || ls -la /data
```
   2. You should get something like this:
```shell
total 0
drwxr-xr-x   3 root       wheel   102 Nov 11 13:06 .
drwxr-xr-x  38 root       wheel  1360 Nov 11 13:06 ..
drwxr-xr-x   8 jseminara  wheel   272 Nov 11 13:10 db
```

#### Start Your Engine

To start the database engine, type `mongod` in terminal.

Press `control-c` to stop the engine.

In another tab, start the app by typing `mongo`.

The app will load and change the prompt will change to `>`.

To create a new database, `> use myDB`
List the shell's commands available: `> help`.

Show the list of databases: `> show dbs`.

Show the name of the currently active database: `> db`.

Switch to a different database: `> use [name of database to switch to]`.

Let's switch to the `local` database: `> use local`.

Show the collections of the current database `> show collections`.


# 3. Lab: Add Models to an API
