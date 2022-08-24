- Fetch Data from API 'https://localhost:44335/api/car/get-all-cars'
```
<template>
<div>
  <ul>
    <li v-for="dat in data" v-bind:key="dat.report_no">{{dat.report_no}}</li>
  </ul>
</div>
</template>
<script>
import {ref, watch, reactive, toRefs} from "vue";
export default {
  name: 'App',
  components: {
  },
  setup(){
    const state = reactive({data:[]});
    watch(()=>{
      fetch('http://localhost:8082/api/car/get-all-cars')
      .then((response)=>response.json())
      .then((data)=>{
        state.data = data;
        console.log("data",data);
      });
    });
    return{
      ...toRefs(state)  
      // The three dots syntax is the spread operator, which grabs all the properties from the object.
    };
  }
}
</script>
```
- Fetch Data from API 'https://localhost:44335/api/car/get-all-cars' from 'https//localhost:8082' <br>
  will cause CORS issue (Cross Origin Resource Sharing).
- CORS is an HTTP header based mechanism that allows a server to indicate any origins(domain, scheme, or port) <br>
  other than its own from which a browser should permit loading resources.
- to resolve CORS issue create a file called vue.config.js with the following content
```js
module.exports ={
    devServer:{
        proxy: 'https://localhost:44335/'  
    }
}
```
- and change the API address from 
```
fetch('https://localhost:44335/api/car/get-all-cars')
```
to
```
fetch('http://localhost:8082/api/car/get-all-cars')
```

- Another way is to enable CORS in ASP.NET Core API Application
 - Startup.cs add the below code in Configure method
```c#
app.UseCors(options => options.AllowAnyOrigin());
```
  - ConfigureServices method add
```c#
services.AddCors(c =>
{
  c.AddPolicy("AllowOrigin", options => options.AllowAnyOrigin());
});
```
    The above code tells that the API's can be accessed from any origin globally



