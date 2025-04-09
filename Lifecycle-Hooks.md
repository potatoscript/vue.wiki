## **What are Lifecycle Hooks?**
In Vue.js, **Lifecycle Hooks** are functions that allow you to run code at specific points during the lifecycle of a Vue component. A component goes through a series of phases in its lifecycle, such as creation, mounting (rendering), updating, and destruction.

Each phase has corresponding lifecycle hooks that you can use to execute custom code at those times.

---

## **The Vue Component Lifecycle**

Vue's component lifecycle consists of the following main stages:

1. **Creation**: When a component is created but hasn't been added to the DOM yet.
2. **Mounting**: When the component is added to the DOM.
3. **Updating**: When a reactive data property changes, causing the component to re-render.
4. **Unmounting**: When the component is removed from the DOM.

### **The Key Lifecycle Hooks**

#### 1. **beforeCreate**:
- **When it's called**: Right after the instance is created but before the data properties are initialized.
- **What you can do**: You can't access data, computed properties, or methods at this stage.

```javascript
beforeCreate() {
  console.log('beforeCreate: The instance is created, but data is not set yet.');
}
```

#### 2. **created**:
- **When it's called**: Right after the component is created, and the data, methods, and events have been initialized.
- **What you can do**: You can access data, methods, computed properties, and events at this point. However, the DOM has not been mounted yet.

```javascript
created() {
  console.log('created: The instance is created, data and methods are now available.');
}
```

#### 3. **beforeMount**:
- **When it's called**: Right before the component is mounted to the DOM.
- **What you can do**: You can make any last-minute changes to the data or perform setup tasks just before the component is rendered.

```javascript
beforeMount() {
  console.log('beforeMount: The component is about to be mounted.');
}
```

#### 4. **mounted**:
- **When it's called**: After the component has been mounted to the DOM.
- **What you can do**: This is a good time to interact with the DOM or make API calls.

```javascript
mounted() {
  console.log('mounted: The component has been mounted to the DOM.');
}
```

#### 5. **beforeUpdate**:
- **When it's called**: Before the component updates due to changes in reactive data.
- **What you can do**: You can perform any tasks before the component's DOM is re-rendered.

```javascript
beforeUpdate() {
  console.log('beforeUpdate: The component is about to update.');
}
```

#### 6. **updated**:
- **When it's called**: After the component's DOM has been updated in response to data changes.
- **What you can do**: This is a good place to perform actions that rely on the updated DOM or data.

```javascript
updated() {
  console.log('updated: The component has been updated with the new data.');
}
```

#### 7. **beforeUnmount** (Vue 3 only):
- **When it's called**: Right before the component is removed from the DOM.
- **What you can do**: You can clean up resources or cancel ongoing processes before the component is unmounted.

```javascript
beforeUnmount() {
  console.log('beforeUnmount: The component is about to be destroyed.');
}
```

#### 8. **unmounted** (Vue 3 only):
- **When it's called**: After the component has been removed from the DOM.
- **What you can do**: This is the time to clean up any global resources, event listeners, or data subscriptions.

```javascript
unmounted() {
  console.log('unmounted: The component has been removed from the DOM.');
}
```

---

## **Putting It All Together**

Here's an example that demonstrates how you can use these lifecycle hooks in a Vue component:

```html
<template>
  <div>
    <h1>{{ message }}</h1>
    <button @click="changeMessage">Change Message</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: 'Hello, Vue!'
    };
  },
  beforeCreate() {
    console.log('beforeCreate: The instance is created, but data is not set yet.');
  },
  created() {
    console.log('created: The instance is created, data and methods are now available.');
  },
  beforeMount() {
    console.log('beforeMount: The component is about to be mounted.');
  },
  mounted() {
    console.log('mounted: The component has been mounted to the DOM.');
  },
  beforeUpdate() {
    console.log('beforeUpdate: The component is about to update.');
  },
  updated() {
    console.log('updated: The component has been updated.');
  },
  beforeUnmount() {
    console.log('beforeUnmount: The component is about to be destroyed.');
  },
  unmounted() {
    console.log('unmounted: The component has been removed from the DOM.');
  },
  methods: {
    changeMessage() {
      this.message = 'Hello, Vue Lifecycle!';
    }
  }
};
</script>
```

### **Explanation:**
- **beforeCreate**: Logs a message before the instance is created.
- **created**: Logs a message once the instance has been created.
- **beforeMount**: Logs a message before the component is mounted.
- **mounted**: Logs a message when the component is mounted to the DOM.
- **beforeUpdate**: Logs a message before the component updates.
- **updated**: Logs a message when the component has been updated.
- **beforeUnmount**: Logs a message before the component is removed.
- **unmounted**: Logs a message after the component is removed from the DOM.

---

## **When to Use Lifecycle Hooks**
Here are some scenarios where you might use specific lifecycle hooks:

- **beforeCreate** and **created**: Useful for setting up data, methods, or events before the component interacts with the DOM.
- **beforeMount** and **mounted**: Ideal for making API calls or manipulating the DOM once the component is ready.
- **beforeUpdate** and **updated**: Useful when you want to track changes to data or perform actions right before or after a component re-renders.
- **beforeUnmount** and **unmounted**: These are helpful when cleaning up resources, such as timers or event listeners, to prevent memory leaks.

---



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


