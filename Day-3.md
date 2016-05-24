#What we covered today:
1. CSS Box Model
2. Website Replication Lab


#Homework: 
1. Mini Project: HTML, Selectors & Multiple Pages

***
# 1. CSS Box Model
### Objectives
*After this lesson, students will be able to:*

- For the display property, describe the difference between block, inline, and inline-block elements
- Adjust element spacing using padding and margin
- Create floating elements to position content removed from the standard document flow
- Explain the difference between and use cases of static, relative, fixed, & absolute positioning
- Create a page with multicolumn layout

### Preparation
*Before this lesson, students should already be able to:*

- Write basic CSS
- Write basic HTML
- Use the chrome console

### Useful diagrams
1. **The box model:**  
![box-model](http://s6.postimg.org/gi8r6c341/css_box_model.png)

    * **Margin** - clears an area around the border; the margin does not have a background color, it is completely transparent

    * **Border** - a border that goes around the padding and content; the border is affected by the background color of the box

    * **Padding** - clears an area around the content; the space between the content and the border; the padding is affected by the background color of the box

    * **Content** - The content of the box, where text and images appear
    
2. **Inline vs Block vs Inline-block (top to bottom)**
![display](https://i.imgur.com/zeD1f2m.png)

3. **Position relative vs absolute**

    ![css position relative](https://i.imgur.com/LRd7lBy.png)

    The relative positioning on the parent is what matters here. This what would happen if we forgot that:

    ![](https://i.imgur.com/0vGcPFL.png)

    In this small example, it doesn't seem to matter much, but it really is a significant change.

    ⇒ The "absolutely positioned" elements are positioning themselves in relation to the body element, instead of their direct parent. So if the browser window grows, that element in the bottom left is going to stick with the browser window.


# 2. [Website Replication Lab](https://github.com/jeremiahalex/wdi-sg-3/tree/master/day-3-websiteReplication-lab)