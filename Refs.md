```vue
<template>
   <input type="text" ref="name">
   <button @click="handleClick"Click me></button>
</template>
<script>
   export default{
      name: 'App',
      data(){
         return {
            title: "My First Vue"
         }
      },
      methods: {
         handleClick(){
            console.log(this.$refs.name)
            this.$refs.name.classList.add('newClass')
         }
      }
   }
</script>
```


