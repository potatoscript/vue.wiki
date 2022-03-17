
```vue
<div v-if="showMemo">
   My Memo here
</div>

<button @click="toggleShowMemo">
   <span v-if="showMemo">Hide Memo</span>
   <span v-if="!showMemo">Show Memo</span>
or <span v-else>Show Memo</span>
</button>
```
- you also can use the `v-show` and it is more light weight. It is css
```vue
   <div v-show="showMemo">some other memo here</div>
```
- app.js <br>
  `!this.showMemo` mean if `this.showMemo` is true it will be false and vice versa
```js
  data(){
     return{
        showMemo: true
     }
  },
  methods:{
     toggleShowMemo(){
        this.showMemo = !this.showMemo
     }
  }
```






