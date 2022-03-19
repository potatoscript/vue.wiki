- App.vue
```vue
<template>  //you can type `vue` and select `default` from the list to auto generate the vue structure 
   <h1>Reaction Timer</h1>
   <button @click="start"  :disabled="isPlaying">start</button>
   <Block v-if="isPlaying" :delay="delay" />
</template>
<script>
import Block from './components/Block.vue'
export default{
   name: 'App',
   components: { Block },
   data(){
      return{
         isPlaying: false,
         delay: null
      }
   },
   methods:{
      start(){
         this.delay = 1000 + Math.random()*3000
         this.isPlaying = true
      }
   }
}
</script>
```

- Block.vue
```vue
<template>
   <div class="block" v-if="showBlock">
      hit me
   </div>  
</template>
<script>
export default{
   props:['delay'],
   data(){
      return{
         showBlock: false
      }
   },
   mounted(){
      console.log('component mounted')
      setTimeout(()=>{
         this.showBlock = true
         console.log(this.delay)
      }, this.delay)
   },
   updated(){
      console.log('component updated')
   },
   unmounted(){
      console.log('unmounted')
   }
}
</script>
```


