- transfer the content from `app` div into class `modals` div
```vue
<div id="app"></div>
<div class="modals"></div>
```
- App.vue
```vue
<template>
   <h1>{{ title }}</h1>
   <teleport to=".modals" v-if="showModal">   // to teleport this content just change the div to teleport
      <Modal @close="toggleModal">
         <template v-slot:links>
   </teleport>
   <teleport to="#id">
      ...
   </teleport>
</template>
```