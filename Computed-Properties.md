- computed property is the way to define data property that depended on other data
- use javascript filter function to filter the member that have the isTarget = true
```js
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



