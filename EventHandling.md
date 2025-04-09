## **What is Event Handling in Vue.js?**

Event handling in Vue.js is a core feature that allows you to listen for and respond to user actions (such as clicks, keystrokes, etc.) in the application. Vue.js makes it easy to manage and react to events using the `v-on` directive, which you can use to bind events to methods or expressions.

In Vue.js, you can handle events like a click on a button, a mouse hover, or a keyboard key press, and perform actions in response to those events.

---

## **Basic Event Handling**

### **The `v-on` Directive**

Vue uses the `v-on` directive to listen for DOM events and execute some JavaScript when they occur. You can use `v-on` in two ways:
1. **With the full directive syntax**: `v-on:event="method"`
2. **Using the shorthand `@`**: `@event="method"`

Here’s an example of handling a simple click event:

#### **Example: Button Click Event**

```html
<template>
  <div>
    <button v-on:click="handleClick">Click Me!</button>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: "You haven't clicked the button yet.",
    };
  },
  methods: {
    handleClick() {
      this.message = "Button was clicked!";
    },
  },
};
</script>
```

- **Explanation**: 
  - The `v-on:click` directive listens for a click event on the button.
  - When the button is clicked, the `handleClick` method is executed, updating the `message` data property.

You can also use the shorthand syntax like this:

```html
<button @click="handleClick">Click Me!</button>
```

---

## **Handling Multiple Events**

You can listen for multiple events on the same element by separating them with a space or by binding them to separate methods.

#### **Example: Multiple Events**

```html
<template>
  <div>
    <button @click="handleClick" @mouseover="handleMouseOver">Click or Hover Over Me!</button>
  </div>
</template>

<script>
export default {
  methods: {
    handleClick() {
      console.log("Button clicked!");
    },
    handleMouseOver() {
      console.log("Mouse is over the button!");
    },
  },
};
</script>
```

- **Explanation**: The button listens for both `click` and `mouseover` events, each triggering a different method.

---

## **Event Modifiers**

Vue.js provides **event modifiers** to make event handling more convenient. Modifiers allow you to modify the event behavior with a simple syntax.

### **Common Event Modifiers**

- **`.stop`**: Prevents the event from bubbling up.
- **`.prevent`**: Prevents the default action.
- **`.capture`**: Uses event capturing instead of bubbling.
- **`.once`**: The event is only triggered once.
- **`.self`**: The event handler is only triggered if the event was triggered by the element itself.
- **`.keydown`**: Used to listen for a specific keyboard event.

#### **Example: Event Modifiers**

```html
<template>
  <div>
    <button @click.stop="handleClick">Click Me (Stop Event Bubbling)</button>
    <form @submit.prevent="handleSubmit">Submit</form>
  </div>
</template>

<script>
export default {
  methods: {
    handleClick() {
      console.log("Button clicked, event propagation stopped.");
    },
    handleSubmit() {
      console.log("Form submission prevented.");
    },
  },
};
</script>
```

- **Explanation**:
  - The `.stop` modifier on the click event stops the event from propagating further up the DOM, preventing any parent components from responding to the click.
  - The `.prevent` modifier on the form submission prevents the default form submission behavior.

---

## **Passing Arguments to Event Handlers**

Sometimes, you may need to pass arguments to the event handler. Vue.js allows you to pass custom arguments to methods using the `$event` object, or you can define other parameters to be passed.

#### **Example: Passing Arguments to Methods**

```html
<template>
  <div>
    <button @click="handleClick('Hello World')">Click Me!</button>
  </div>
</template>

<script>
export default {
  methods: {
    handleClick(message) {
      console.log(message);
    },
  },
};
</script>
```

- **Explanation**: The `handleClick` method is called with the string `'Hello World'` passed as an argument.

If you want to access the native DOM event object, you can do it like this:

```html
<button @click="handleClick($event)">Click Me!</button>
```

In the method:

```js
handleClick(event) {
  console.log(event); // This is the native event object
}
```

---

## **Key Modifiers for Keyboard Events**

Vue has special key modifiers for listening to keyboard events like `keydown`, `keyup`, and `keypress`. You can use these modifiers to listen for specific keys.

#### **Example: Key Modifier**

```html
<template>
  <div>
    <input type="text" @keyup.enter="handleEnter" placeholder="Press Enter"/>
  </div>
</template>

<script>
export default {
  methods: {
    handleEnter() {
      console.log("Enter key pressed!");
    },
  },
};
</script>
```

- **Explanation**: The `@keyup.enter` modifier listens for the Enter key being pressed. When Enter is pressed, the `handleEnter` method is called.

---

## **Custom Events in Child Components**

In Vue, custom events are used for communication between a child component and its parent. You can emit custom events from a child component and listen for them in the parent component.

### **Child Component Emits Custom Event**

```html
<template>
  <div>
    <button @click="sendMessage">Send Message</button>
  </div>
</template>

<script>
export default {
  methods: {
    sendMessage() {
      this.$emit("messageSent", "Hello from Child!");
    },
  },
};
</script>
```

### **Parent Component Listens for Custom Event**

```html
<template>
  <div>
    <Child @messageSent="receiveMessage"/>
  </div>
</template>

<script>
import Child from "./Child.vue";

export default {
  components: {
    Child,
  },
  methods: {
    receiveMessage(message) {
      console.log("Message from Child:", message);
    },
  },
};
</script>
```

- **Explanation**: 
  - The child component emits the `messageSent` event with a message as the payload.
  - The parent listens for the `messageSent` event using `@messageSent` and handles it with the `receiveMessage` method.

---

## **Conclusion**

Event handling in Vue.js is intuitive and powerful, making it easy to respond to user interactions like clicks, keystrokes, and other actions. With the `v-on` directive, event modifiers, and custom events, Vue provides a flexible way to manage events in your app.

Key points:
- Use `v-on` or shorthand `@` to handle events.
- Event modifiers help control event behavior (e.g., `.stop`, `.prevent`).
- You can pass arguments to event handlers or access the native event object.
- Vue supports key event modifiers to listen for specific key presses.
- Use custom events for communication between components.




### Home

|||
|---|---|
| ■ [click](#click)||
| ■ [mouseover,mouseleave,dblclick](#mouseover-mouseleave-dblclick)||
| ■ [mousemove](#mousemove)||

[home](#Home)
### click
- index.html
```vue
<div id="app">
  <p>{{ name }} {{ age }}</p>
  <button v-on:click="age++"> Increase </button>
  <button @click="ChangeName('Bruce')">Change Name</button>
</div>
```
- use methods property to hold the function as defined 
```js
const app = Vue.createApp({
   data(){
      return{
         name : 'LIM',
         age  : 45
      }
   },
   methods:{
      ChangeName(name){
         this.name = name
      }
   }
})
app.mount('#app') 
```
[home](#Home)
### mouseover-mouseleave-dblclick
```vue
<div @mouseover="handleEvent($event, 8)">mouseover</div> the event only been triggered while mouse enter the box
<div @mouseleave="handleEvent">mouseleave</div>
<div @dblclic="handleEvent">double click</div>
```
- if we do have the second argument we need to assign the $event for the first argument of the event handling
```js
methods:{
   handleEvent(e, data){
      console.log(e, e.type)
      if(data){
          console.log(data)
      }
   }
}
```
[home](#Home)
### mousemove
```vue
<div @mousemove="handleMousemove">position - {{ x }} {{ y }}</div>
```
```js
data(){
      return{
         x : 0,
         y : 0
      }
   },
methods:{
   handleMousemove(e){
      this.x = e.offsetX
      this.y = e.offsetY
   }
}
```



