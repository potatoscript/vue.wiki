- create a key object (for example target) to set true or false based on the bind data (member.isTarget)
- is mean if it is true we will have the class called target assigned to the element
```vue
<ul>
   <li v-for="member in members" :class="{target:member.isTarget}" >
      <img :src="member.img" :alt="member.name">
      <h3>{{member.name}}</h3>
   </li>
</ul>
```
```js
data(){
   return{
      url: 'http//www.memberimg.com',
      members:[
         {name:'bruce', age:45, img: 'imgdir/1.jpg', isTarget:true },
         {name:'mike', age:15, img: 'imgdir/2.jpg', isTarget:false },
         {name:'michael', age:50, img: 'imgdir/3.jpg', isTarget:true },
      ]   
   }
}
```



