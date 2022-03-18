### Home

|||
|---|---|
| ■ [click](#click)||
| ■ [mouseover,mouseleave,dblclick](#mouseover-mouseleave-dblclick)||
| ■ [mousemove](#mousemove)||

[home](#Home)
### click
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
[home](#Home)
### mouseover-mouseleave-dblclick
```vue
<div @mouseover="handleEvent($event, 8)">mouseover</div> the event only been triggered while mouse enter the box
<div @mouseleave="handleEvent">mouseleave</div>
<div @dblclic="handleEvent">double click</div>
```
- if we do have the second argument we need to assign the $event for the first argument of the event handling
```js
methods:{
   handleEvent(e, data){
      console.log(e, e.type)
      if(data){
          console.log(data)
      }
   }
}
```
[home](#Home)
### mousemove
```vue
<div @mousemove="handleMousemove">position - {{ x }} {{ y }}</div>
```
```js
data(){
      return{
         x : 0,
         y : 0
      }
   },
methods:{
   handleMousemove(e){
      this.x = e.offsetX
      this.y = e.offsetY
   }
}
```



