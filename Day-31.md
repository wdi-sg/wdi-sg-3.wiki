#What we covered today:
0. Intro to Node.js & ES6
0. First Node App Lab
0. Node maze

#Homework:
1. Finish First Node App

***

# 1. Intro to Node.js & ES6

### Objectives
- Explain what Node.js is & why it exists
- Compare and contrast Node/Express vs. Ruby/Sinatra/Rails
- Use module.exports and require to organize code

### Preparation
- Write basic Javascript
- Understand backend vs. front-end
- Have written a Rails or Sinatra application

### ES66:
  - let/const
  - Fat arrow functions
  - classes
  - module.exports



# 2. First Node App Lab
### Make a node command line quiz!
#### Jeremiah's sample code:
```
const readline = require('readline');

const rl = readline.createInterface({
 input: process.stdin,
 output: process.stdout
})

let index = 0
console.log(questions[0].prompt)
rl.prompt()
rl.on('line', (input) => {
 if (input === "quit") {
   rl.close()
   return;
 }
 console.log(`Received: ${input}`)
 ++index
 if (index === questions.length) {
   rl.close()
   return
 }
 console.log(questions[index].prompt)
 rl.prompt()
})
```

# 3. Node maze
Make a text based adventure!
Create a grid and have your character navigate through the the maze. Include challenging elements and decide the logic you want your character to act on. Suggested elements include:
- baddies
- key
- home
