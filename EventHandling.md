- index.html
```vue
<div id="app">
  <p>{{ name }} {{ age }}</p>
  <button v-on:click="age++"> Increase </button>
  <button @click="ChangeName('Bruce')">Change Name</button>
</div>
```
- use methods property to hold the function as defined 
```js
const app = Vue.createApp({
   data(){
      return{
         name : 'LIM',
         age  : 45
      }
   },
   methods:{
      ChangeName(name){
         this.name = name
      }
   }
})
app.mount('#app') 
```





