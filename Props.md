- reusability
- we can put reuse data in one place

- to assign prop with something non string you need to use data-bind
- App.vue (parent component)
```vue
<template>
  <Modal :header="header" text="other prop message" :nonstring="['myage', 35]"  theme="sale" />
</template>
<script>
import Modal from './components/Modal.vue'
export default{
   name: 'App',
   components: {Modal},
   data(){
      return {
        header: 'my prop data'
      }
   }
}
</script>
```
- Modal.vue (child component)
```vue
<template>
   <div class="backdrop">
     <div class="modal" :class="{ sale: theme === 'sale'}"> //data bind class will add the new class sale if it is true
         <h1>{{ header }}</h1>
         <p>{{ text }}</p>
     </div>
   </div>
</template>
<script>
export default{
   name: 'Modal',
   props: ['header', 'text', 'nonstring', 'theme']
}
</script>
<style>
.modal.sale{
   background: crimson;
   color:white;
}
.modal.sale h1{
   color:white;
}
</style>
```





