# **Vue.js Basics: A Beginner's Guide**

## **What is Vue.js?**

Vue.js is a tool that helps developers build websites and web applications. It allows us to create interactive web pages easily. Imagine you're building a house — Vue.js is like the blueprint that helps you put everything in the right place, so it looks great and works smoothly.

### **Why Should You Learn Vue.js?**
- **Easy to Use**: It's simple to understand and doesn't require much setup.
- **Fast**: Helps you create websites quickly and efficiently.
- **Flexible**: You can use it for small projects or big ones.

---

## **Setting Up Vue.js**

Before we start building things with Vue.js, we need to set up our environment (this means getting everything ready to start coding).

### **1. Installing Vue.js**

To begin, you need to install **Node.js** and **Vue CLI** (which is a tool that makes using Vue.js easier).

#### **Step 1: Install Node.js**
- Go to [nodejs.org](https://nodejs.org) and download the version that fits your computer.
- After downloading, install it by following the instructions.

#### **Step 2: Install Vue CLI**
- Open the **Terminal** (on a Mac) or **Command Prompt** (on Windows).
- Type the following command to install Vue CLI:
  ```
  npm install -g @vue/cli
  ```
- This will install Vue CLI on your computer.

---

## **Creating a Simple Vue.js Project**

Once you have Vue CLI installed, you can create your first Vue.js project.

#### **Step 1: Open the Terminal or Command Prompt**

#### **Step 2: Create a Project**
- In the terminal, type:
  ```
  vue create my-first-vue-project
  ```
  - `my-first-vue-project` is the name of your project. You can choose any name you like.

#### **Step 3: Navigate to Your Project Folder**
- Go to your project folder by typing:
  ```
  cd my-first-vue-project
  ```

#### **Step 4: Start the Project**
- To start your project, type:
  ```
  npm run serve
  ```
  - This will start the project and show you a website on your computer.

---

## **The Basics of Vue.js Structure**

Vue.js works by dividing your website into **components**. A **component** is like a part of a web page — it could be a button, a header, or a footer. Let's break it down:

### **1. Vue File Structure**

In your project, you’ll see a folder called `src`. Inside that folder, you'll find a file called `App.vue`. This is the main file where we’ll start building our project.

### **2. Vue Template**

The template is where you write the HTML (the structure of your webpage). It looks like this:

```html
<template>
  <div>
    <h1>Hello, Vue!</h1>
  </div>
</template>
```

- The `<template>` tag is where you define how the page should look.
- Inside the `<div>`, we have an `<h1>` tag that shows "Hello, Vue!" on the webpage.

### **3. Vue Script**

The script section is where we write the JavaScript code that makes things interactive.

```javascript
<script>
export default {
  name: 'App',
  data() {
    return {
      message: 'Hello, Vue!'
    };
  }
};
</script>
```

- `data()` returns an object with a message.
- `message: 'Hello, Vue!'` stores the text that we want to display.

### **4. Vue Style**

Vue allows you to add styles to your components, making them look nice. The style section is where you can write your CSS (the design part). Here’s an example:

```css
<style>
h1 {
  color: blue;
}
</style>
```

- This will make the text inside the `<h1>` tag blue.

---

## **Running Your Vue App**

Once you've added everything, you can see it live by running your app again with:

```
npm run serve
```

Your page will appear in your browser with "Hello, Vue!" displayed in blue.

---

## **Interactive Example: Changing Text**

Now, let’s make the message change when you click a button. This is the power of Vue.js — it makes it easy to add interactivity.

### **1. Update the Template**

Update your `<template>` section like this:

```html
<template>
  <div>
    <h1>{{ message }}</h1>
    <button @click="changeMessage">Click me</button>
  </div>
</template>
```

### **2. Update the Script**

In the `<script>` section, add a new method called `changeMessage` that will update the `message` when the button is clicked:

```javascript
<script>
export default {
  name: 'App',
  data() {
    return {
      message: 'Hello, Vue!'
    };
  },
  methods: {
    changeMessage() {
      this.message = 'You clicked the button!';
    }
  }
};
</script>
```

- The `@click` is Vue’s way of listening for a click event on the button.
- When the button is clicked, it triggers the `changeMessage` method, which changes the text.

---

## **Conclusion**

You’ve now learned the basics of Vue.js! 🎉

- **What you did:**
  - Installed Vue.js and created a simple project.
  - Learned about the structure of Vue.js components (template, script, and style).
  - Made your webpage interactive by changing the text when you clicked a button.

Vue.js is an amazing tool, and you’ve just started! There’s so much more to explore, like working with data, handling events, and making your web apps even cooler. Keep playing with Vue and build something awesome!


---

# home

* [index.html](#index) 
* [app.js](#app)
* [style.css](#style)
* [vue cli(comand line interface)](#vue-cli)

### index
```html
<!DOCTYPE html>
<html lang="en">
<head>
   <meta charset="UTF-8">
   <meta http-equiv="X-UA-Compatible" content="IE=edge">
   <meta name="viewport" content="width=device-width, initial-scale=1.0">
   <link rel="stylesheet" href="style.css">
   <title>App Title</title>
</head>
<body>
<div id="app">
   <img :class="type" v-bind:src="photo" :alt="`${country} ${language}`"> !--you need to use (v-bind direction) or : to get the src--!
   <h1>Welcome to {{country}} {{language}}</h1>
   <button :class="type">Get Type</button>
</div>

<script src="https://unpkg.com/vue@next"></script>
<script src="app.js"></script>
</body>
</html>
```
[home](#Home)
### app
```javascript
const app = Vue.createApp({
   template: '<h1>Welcome to {{country}}</h1>', 
   //you can directly put the template into your app.html too (it mean template = the content in your app div)
   data(){
      return{
         country: 'Malaysia',
         language: 'Malay',
         type: 'country',
         photo: 'https://www.google.com/url?sa=i&url=https%3A%2F%2Fseeklogo.com%2Fvector-logo%2F87692%2Fmalaysia-flag&psig=AOvVaw14DTNMVP6Ihij0rV2YyRnJ&ust=1644564938839000&source=images&cd=vfe&ved=2ahUKEwiv6Zf5z_T1AhUR_DgGHSkJB7IQr4kDegUIARDCAQ',
      }
   }
})

app.mount('#app')
```

### style
```css
img{
   border-radius:50%;
   border:5px #333 solid;
   margin-bottom:1rem;
}
.country{
   border-color:pink;
   background-color:pink;
   color:#333;
}
.people{
   border-color:steelblue;
   background-color:steelblue;
}
button{
   cursor:pointer;
   display: inline-block;
   background: #333;
   color: white;
   font-size: 18px;
   border: 0;
   padding: 1rem 1.5rem;
}
```

[home](#Home)
### vue-cli
- Install Vue CLI
1. Install node.js at 'https://nodejs.org/en/'
2. After the installation completed open your `Command Prompt` and type `node -v` to check the node is installed correctly
3. Install the Vue CLI by typing `npm install -g @vue/cli`
4. Create Project : type `vue create project-name`
5. deselect the `Linter/Formatter` next select `In dedicated config files` 
6. open the project in vs code via cd to the project folder and type `code .`
7. the model components
```vue
<template> 
   <HelloWorld msg="Welcome to Vue.js" />  //use or apply the component
</template>
<script>
import HelloWorld from './components/HelloWorld.vue' //import the component
export default{
   name: 'App',
   components: {
      HelloWorld  //register the component
   }
}
</script>
``` 
- HelloWorld.vue
```vue
<template>
  <H3>Hello World</H3>
</template>
<script>
   export default{
      name: 'HelloWorld'
      props:{
         msg: String
      }
   }
</script>
```

- note you need to run `npm install` at the terminal every time after you download the core project from github for you to able to run and build the project





