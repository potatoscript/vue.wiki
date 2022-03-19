emitting let you fire or trigger the parent function from the child function

- App.vue
```vue
<template>
   <div v-if="showModel">
      <Modal :header="header" :text="text" theme="sale"  @close="toggleModal" /> //we assign the this.$emit('close') 
   </div>
   <button @click.alt="toggleModal">open modal</button> //event modifier click + alt key
</template>
<script>
import Modal from './components/Modal.vue'
export default{
   name: 'App',
   components: {Modal},
   data(){
      return{
         title: 'my title',
         header: 'my header',
         text: 'my text',
         showModal: false
      }
   },
   methods:{
      toggleModal(){
         this.showModal = !this.showModal
      }
   }   
}
</script>
```
- Modal.vue
```vue
<template>
   <div class="backdrop" @click.self="closeModal">  //event modifier click only happen on the self component
      <div class="modal" :class="{ sale: theme=== 'sale'}">
         <h1>{{ header }}</h1>
      </div>
   </div>
</template>
<script>
export default{
   props: ['header', 'text', 'theme'],
   methods:{
      closeModal(){
         this.$emit('close') //you can call it anything you like here I call it close
      }
   }
}

</script>
```



