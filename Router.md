- Setup Router
1. select Router and deselect Linter/ Formatter
```
(*) Router
( ) Linter / Formatter
```
2. Use history mode for router

- Setup Routes path in index.js
```vue
import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'
import About from '../views/About.vue'
import Jobs from '../views/jobs/Jobs.vue'

const routes = [
   {
      path: '/',
      name: 'Home',
      component: Home
   },
   {
      path: '/about',
      name: 'About',
      component: About
   },
   {
      path: '/jobs',
      name: 'Jobs',
      component: Jobs
   }
]
```

- Router Links
  - App.vue
```vue
<template>
   <div id="nav">
      <router-link to="/">Home</router-link>
      <router-link :to="{ name: 'About' }">About</router-link> <!--we can data bind the link too-->
      <router-link :to="{ name: 'Jobs' }">Jobs</router-link>
   </div>
   <router-view/>
</template>
<style>
#nav { padding: 30px; }
#nav a{
   font-weight: bold;
   color: #2c3e50;
   text-decoration:none;
   padding: 10px;
   border-radius: 4px;
}
#nav a.router-link-exact-active {
   color: white;
   background: crimson;
}
</style>
```
- Route Parameters
  - index.js
```vue
import JobDetails from '../views/jobs/JobDetails.vue'
const routes = [
{ 
   path: '/jobs/:id',  //you can call it anything you like here i call it id
   name: 'JobDetails',  
   component: JobDetails,
   props: true // to enable us to use props to get the params as prop
}
```
  - JobDetails.vue
```vue 
<template>
   <h1>Job Details Page</h1>
   <p>The job id is  {{ $route.params.id }}</p>
</template>
```
- or you can set the params in the data property
```vue
<template>
  <p>The job id is {{ id }}</p>
</template>
<script>
export default{

   props: ['id'] //we can either use props to get the id or use the data property as below with `this.$route.params.id`
   
   data(){
      return{
         id: this.$route.params.id
      }
   }

}
</script>
```

- Dynamic Links
  - Jobs.vue
```vue
<template>
   <h1>Jobs</h1>
   <div v-for="job in jobs" :key="job.id" class="job">
      <router-link :to="{ name: 'JobDetails', params: { id: job.id } }">
         <h2>{{ job.title }}</h2>
      </router-link>
   </div>
</template>
<script>
export default{
   data(){
      return{
         jobs:[
           { title:"title1", id: 1, details: 'title 1 detail' },
           { title:"title2", id: 2, details: 'title 2 detail' },
           { title:"title3", id: 3, details: 'title 3 detail' }
         ]
      }
   }
}
</script>
<style>
.job h2{
  background: #f4f4f4;
  padding: 20px;
  border-radius: 10px;
  margin: 10px auto;
  max-width: 600px;
  cursor: pointer;
  color: #444;
}
.job h2:hover{
  background: #ddd;
}
.job a{
  text-decoration: none;
}
</style>
```













