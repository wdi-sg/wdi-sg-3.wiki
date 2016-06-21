#What we covered today:
0. Models & Migration with Active Record
0. Models & Migration Lab
0. Modeling Relationships

#Homework:
1.

***

# 1. Models & Migration with Active Record
### Objectives
*After this lesson, students will be able to:*

- Create a class that inherits from ActiveRecord
- Create a table schema to describe the class/model in our database
- Write a migration to update our model with new attributes
- Write a migration to change our model's attributes
- Write a migration to delete a model's attribute

### Preparation
*Before this lesson, students should already be able to:*

- Explain the concept of MVC
- Create a Rails-like folder structure in a Sinatra app
- Define what object properties and methods are
- Write getter and setter methods to get retrieve and set property values

####Relationship types
- ```has_many``` - Indicates a one-to-many connection with another model. This association indicates that each instance of the model has zero or more instances of another mode.
- ```belongs_to``` - A belongs_to association sets up a one-to-one connection with another model, such that each instance of the declaring model "belongs to" one instance of the other model.
- ```has_and_belongs_to_many``` - A has_and_belongs_to_many association creates a direct many-to-many connection with another model, with no intervening model.
- ```has_many :through``` - A has_many :through association is often used to set up a many-to-many connection with another model. This association indicates that the declaring model can be matched with zero or more instances of another model by proceeding through a third model.

# 2. [Models & Migration Lab](https://github.com/jeremiahalex/wdi-sg-3/tree/master/day-17-modelsMigration-lab)

# 3. Modeling Relationships
### Objectives
*After this lesson, students will be able to:*

- Build models with has_many, belongs_to, has_and_belongs_to_many, and has_many :through
- Describe macros that match different relationship types

### Preparation
*Before this lesson, students should already be able to:*

- Create models that inherit from ActiveRecord
- Explain and generate migrations
- Describe a relational database

4. [Rails App with relationships and multiple controllers](https://github.com/jeremiahalex/wdi-sg-3/tree/master/days-18-railsRelationship-lab)
