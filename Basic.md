# home

* [index.html](#index) 
* [app.js](#app)
* [style.css](#css)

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
   <img v-bind:src="photo" :alt="`${country} ${language}`"> !--you need to use (v-bind direction) or : to get the src--!
   <h1>Welcome to {{country}} {{language}}</h1>
</div>

<script src="https://unpkg.com/vue@next"></script>
<script src="app.js"></script>
</body>
</html>
```

### app
```javascript
const app = Vue.createApp({
   template: '<h1>Welcome to {{country}}</h1>', 
   //you can directly put the template into your app.html too (it mean template = the content in your app div)
   data(){
      return{
         country: 'Malaysia',
         language: 'Malay',
         photo: 'https://www.google.com/url?sa=i&url=https%3A%2F%2Fseeklogo.com%2Fvector-logo%2F87692%2Fmalaysia-flag&psig=AOvVaw14DTNMVP6Ihij0rV2YyRnJ&ust=1644564938839000&source=images&cd=vfe&ved=2ahUKEwiv6Zf5z_T1AhUR_DgGHSkJB7IQr4kDegUIARDCAQ',
      }
   }
})

app.mount('#app')
```




