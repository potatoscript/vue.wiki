- install the vue-router@next
```
C:\projects\vue-authentication>npm install vue-router@next
```
- Setup the route in the `main.js` file
```js
import { createApp } from 'vue'
import App from './App.vue'

const app = createApp(App);
app.use('router')
app.mount('#app')

```
- Create 'router.js' file
```js
import { createRouter, createWebHistory } from 'vue-router';
import Login from './pages/Login.vue'
import Signup from './pages/Signup.vue'

const routes = [
   { path:'/login', component: Login },
   { path:'/signup', component: Signup },
]

const router = createRouter({
   history: createWebHistory(),
   routes,
})

export default router;
```
- Create a tab called `<router-view></router-view>` in App.vue to display the router pages
```vue
<template>
   <div>
      <router-view></router-view>
   </div>
</template>
```






