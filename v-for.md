```js
data(){
   return{
      members:[
         {name: 'bruce', age:45},
         {name: 'mike', age:15},
         {name: 'michael', age:50}, 
      ]
   }
}
```
```vue
<div id="app">
   <ul>
      <li v-for="item in members">
          <h3>{{member.name}}</h3>
          <p>{{member.age}}</p>
      </li>
   </ul>
</div>
```


