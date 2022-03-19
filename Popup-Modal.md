- Modal.vue
```vue
<template>
   <div class="backdrop">
      <div class="modal">
         <p>modal content</p>
      </div>
   </div>
</template>

<style scoped> // use `scoped` to make the style only applied to this modal only => .modal[data-v-7xxfoasjfo]
   .modal{
      width:400px;
      padding: 20px;
      margin: 100px auto;
      background: white;
      border-radius: 10px;
   }
   .backdrop{
      top:0;
      position: fixed;
      background: rgba(0,0,0,0.5);
      width:100%;
      height:100%;
   }
</style>
```
- App.vue (our root component)
```vue
<template>
   <Modal />
</template>
<script>
   import Modal from './components/Modal.vue'
   export default{
      name: 'App',
      components:{ Modal },
      data(){
         return{

         }
      }
   }
</script>




