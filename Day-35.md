#What we covered today:
0. Testing Node with Mocha & Chai
0. Testing with Mocha & Chai Lab
0. Continuous Integration
0. Mini project 3b: API.you

#Homework:
0. Finish Mocha & Chai lab (see below)
0. Finish Mini Project 3a - build an app that comsumes API
0. Mini Project 3b: API dot YOU    
Now that you know how to build APIs your next challenge is to build one that returns information about you.

SPOILER ALERT: In the next unit you're going to build a Single Page Personal Website using your API and a frontend framework.

​
So what to do. You must build the API in Node with Express, as a minimum it should have the following end points:

__/__    Should return summary information about you: name, tagline etc

__/profile__	Should return your profile statement

__/links__	Should return a list of named links to your presence online e.g. {"GithubProfile":  "http://…"}

__/projects__	Should return a summary list of the projects you have built GA

__/projects/:id__	Should return the full details of a specific projects: name, github & heroku links, images etc

__/skills__	Should return a list of your skills/competencies each, a name and score 1-10 (so you can potentially do a cool chart with it)
​

You may also want to include the following:

__/education__	Should return a summary list of your education history

__/education/:id__	Should return the full details of a specific education

__/work__	Should return a summary list of your work experience

__/work/:id__	Should return the full details of a specific work experience
​

Don't build a frontend for you App instead just write a comprehensive test suite that ensure it does what you need it to do. You can do this Test First or test retrospectively (code then tests), we'll leave that decision to you.

***

# 1. Testing Node with Mocha & Chai
### Objectives
*After this lesson, students will be able to:*

- Describe the importance of testing your code programmatically
- Use describe and assertion functions to do basic testing

### Preparation
*Before this lesson, students should already be able to:*

- Describe TDD
- Explain basic file and folder structure in a simple RESTful node app


# 2. [Mocha & Chai Lab](https://github.com/jeremiahalex/wdi-sg-3/blob/master/day-35-mocha&Chai-lab)
