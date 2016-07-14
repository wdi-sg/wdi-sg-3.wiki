#What we covered today:
0. Continuous Integration
0. Intro to NoSQL w Mongo + Models in Mongoose
0. Lab: Add Models to an API

#Homework:
1. Add Models to Mini Project 3b

***

# 1. Continuous Integration & Deployment

### Local Git -> _git push_ -> Github -> Code Ship -> _run test, test pass_ -> Deploy to Heroku

0. `npm install -g istanbul` to see code coverage
1. Make sure tests are passing
2. In app.js, add `var port = process.env.PORT || 3000`
make sure `app.listen(port)`
at the bottom of app.js, `module.exports = app`
3. In test file, include `var app = require(../app)`
4. In package.json, include
```
"scripts": {
  "start" : "node app.js",
  "dev" : "nodemon app.js",
  "cover" : "istanbul cover _mocha"
}
```
5. in terminal, `npm run cover` to see the test coverage by istanbul
6. Create your heroku app via dashboard
7. Create github repo on Github.
8. On your CLI, `git init` and `git remote add origin your-url`
9. create and configure Code Ship
    - Set up commands:
    ```
    nvm install 6.2.2
    npm install
    npm install -g mocha
    npm install -g istanbul
    npm install -g codeclimate-test-reporter
    ```
    - Test pipelines
    ```
    npm run cover
    CODECLIMATE_REPO_TOKEN if you're using codeclimate (copy from codeclimate)
    ```

10. Push to github and watch the build on Code Ship!

# 2. Intro to NoSQL w Mongo + Models in Mongoose
### Objectives
- Describe how Mongo databases came about & why they're useful
- Compare and contrast NoSQL with SQL
- Define what a document is in the context of MongoDB
- Update & destroy a model
- Initialize and create a new instance of a model
- Perform basic find queries

### Preparation
- Create an Express app from scratch
- Use and configure middleware like body-parser to handle form submissions
- Describe how Mongo documents work
- Describe how an ORM works
- Create a basic Node app

### MongoDB vs. Relational SQL Databases, Terminology

![](http://4.bp.blogspot.com/-edz2_QrFvCE/UnzBhKZE3FI/AAAAAAAAAEs/bTEsqnZFTXw/s1600/SQL-MongoDB+Correspondence.PNG)

### Local Installation
(We used [mongoDB termianl online](http://www.tutorialspoint.com/mongodb_terminal_online.php) and [mLab](https://mlab.com/) but here's how to install it locally)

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
- set up a new mLab, create databases for your candies (no more arrays!)
