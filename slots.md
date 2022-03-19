- passing custom temple into a component

- App.vue
```vue
<template>
  <h1>{{ title }}</h1>
  <div v-if="showModal">
      <Modal theme="sale" @close="toggleModal" >
         <template v-slot:links> //name slot for specific structure
            <a href="#">sign in</a>
            <a href="#">sign up</a>
         </template>
         <h1>My header<h1>
         <p>My Text</p>
      </Modal>
  </div> 
  <button @click.alt="toggleModal">open Modal</button>
</template>
```

- Modal.vue
```vue
<template>
  <div class="backdrop" @click.self="closeModal">
    <div class="modal" :class="{ sale: theme === 'sale'}">
       <slot>default content</slot>  //you can pass in the default content it will displayed if no slot content was assigned to it
       <div class="action">
           <slot name="links"></slot>
       </div> 
    </div>
  </div>
</template>

<style>
.modal .actions{
   text-align: center;
   margin: 30px 0 10px 0;
 }
.modal .actions a{
   color: #333;
   padding: 8px;
   border: 1px solid #eee;
   border-radius: 4px;
   text-decoration: none;
   margin: 10px;
}
</style>
```



