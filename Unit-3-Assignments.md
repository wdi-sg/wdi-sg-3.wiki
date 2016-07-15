# Unit 2 Assignments & Projects:
0. Mini Project 3a: Build an app that consumes an API
0. Mini Project 3b: API.you - details below
0. [Project 3](https://github.com/jeremiahalex/wdi-sg-3/blob/master/Project-3.md)

### The following assignments all need to be:
- Individually hosted on gh-pages
- Contain a README.md in their github repository, that describe the project, what technology it uses and how it works.
- Be linked to in your readme file in the students directory of the shared repository.

### Mini Project 3b: API dot YOU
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
