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





