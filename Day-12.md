#What we covered today:
0. Intro to testing with Rspec
0. TDD Ping Pong
0. Ruby Recap (must knows)

#Homework:
0. Exercism Hamming Challenge
0. Install ruby on rails v5
0. Tic Tac Toe Tests in ruby

***

# 1. Intro to Testing with Rspec

### Objectives
*After this lesson, students will be able to:*

- Describe TDD and the benefits it brings
- Explain RSpec
- Write basic test specs to validate attributes working
- Run RSpec to verify your app is working as expected

### Preparation
*Before this lesson, students should already be able to:*

- Run Ruby Scripts
- Explain OOP in Ruby


# 2. TDD Ping Pong
  Pair up, write tests and pass them!
  Create classes, instances, attributes and methods.

# 3. Ruby Recap (Must Knows)

#### 1. Function vs Method
- Method belongs to Objects (rmb, class is an object)

```
class Human
  # walk is a function and a method
  def walk
    #do something
  end
end

# eat is a function but not a method
def eat
  # do something
end
```
#### 2. Attribute vs Method
- Method does something, Attribute doesnt
- For example: class Human has attributes eg. height, weight. Human has methods eg. eat(), sleep(), grow().
- Methods sometimes change attributes - grow() changes height/ weight.
- NOTE Confusing bit here: Attributes are created with getter and setter methods (see below, Getter & Setters)

#### 3. Getter & Setters
```
# Getter:
def name
  @name
end

# Setter:
def name= name
  @name = name
end

# Getter & Setter methods can be put into one line:
attr_accessor :name

```
#### 4. Class vs Instance
- Eg. Class is Honda, Instances are SJK1234A, SFJ4321B.
- Eg Class is Human, Instances are Jeremiah, Jon, Gab.
- TLDR: Class is the "blueprint" that instances are created from.

#### 5. Class vs Instance Method
  - Class attributes
    - `@@attribute`
  - Class methods:
    - `.method`
    - do not require an instance to operate on
  - Instance attributes
    - `@attribute`
  - Instance methods
    - `#method`
    - require an instance to operate on

    ```
    class Apple
    	attr_accessor :color

    	@@count = 0

    	def initialize(col)
    		@color = col
    		@@count += 1
    	end

    	def count
    		@@count
    	end

    	#to make count a class method
    	# def self.count
    	# 	@@count
    	# end
    end

    red_apple = Apple.new('red')
    puts red_apple.color # => red

    green_apple = Apple.new('green')
    puts green_apple.color # => green
    puts green_apple.count # => 2

    # puts Apple.count => gives error because count is an instance method
    ```
