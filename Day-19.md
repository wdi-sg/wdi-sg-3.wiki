#What we covered today:
0. Modeling Relationships
0. Rails App with relationships and multiple controllers Lab
0.

#Homework:
1.

***

# 1. Modeling Relationships

#### [Jeremiah's Pizza Shop Example Part 2](https://github.com/jeremiahalex/wdi-sg-3/tree/master/Day-19-pizza-shop-example)

### Objectives
*After this lesson, students will be able to:*

- Build models with has_many, belongs_to, has_and_belongs_to_many, and has_many :through
- Describe macros that match different relationship types

### Preparation
*Before this lesson, students should already be able to:*

- Create models that inherit from ActiveRecord
- Explain and generate migrations
- Describe a relational database

####Relationship types
- ```has_many``` - Indicates a one-to-many connection with another model. This association indicates that each instance of the model has zero or more instances of another mode.
- ```belongs_to``` - A belongs_to association sets up a one-to-one connection with another model, such that each instance of the declaring model "belongs to" one instance of the other model.
- ```has_and_belongs_to_many``` - A has_and_belongs_to_many association creates a direct many-to-many connection with another model, with no intervening model.
- ```has_many :through``` - A has_many :through association is often used to set up a many-to-many connection with another model. This association indicates that the declaring model can be matched with zero or more instances of another model by proceeding through a third model.

# 2. [Rails App with relationships and multiple controllers](https://github.com/jeremiahalex/wdi-sg-3/tree/master/Day-19-railsRelationship-lab)
