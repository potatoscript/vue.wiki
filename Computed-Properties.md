- computed property is the way to define data property that depended on other data
- use javascript filter function to filter the member that have the isTarget = true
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
},
computed:{
   filteredMembers(){
      return this.members.filter((member) => member.isTarget)
   }
}
```

```vue
<li v-for="member in filteredMmembers" :class="{ fav: member.isTarget }" @click="toggleFav(member)">
   <img :src="member.img" :alt="member.name">
</li>
```



