# **What Are Custom Events in Vue.js?**

In Vue.js, **custom events** allow child components to communicate with their parent components. Emitting custom events means that a child component can send a message to its parent component to notify it about an action or a change. 

### **Why Are Custom Events Important?**
- **Component Communication**: Custom events help establish communication between parent and child components.
- **Decoupling**: They allow the child component to remain independent and reusable by only notifying the parent when necessary.
- **User Interactions**: Custom events are great for handling user interactions (e.g., button clicks) that require the parent to react.

---

## **Basic Syntax for Emitting Custom Events**

In Vue.js, the basic way to emit a custom event is by using the `this.$emit()` method. This method takes two arguments:
1. The name of the event (string).
2. Optional data that you want to send to the parent.

### **Basic Example of Emitting an Event**

```html
<template>
  <div>
    <button @click="sendMessage">Click Me</button>
  </div>
</template>

<script>
export default {
  methods: {
    sendMessage() {
      // Emit a custom event called 'childMessage' with data
      this.$emit('childMessage', 'Hello from Child!');
    }
  }
};
</script>
```

- In the above example, when the button is clicked, the child component emits a custom event named `childMessage` with the message `"Hello from Child!"`.

---

## **Listening for Custom Events in the Parent Component**

Once the child emits a custom event, the parent component can listen for it and respond accordingly. To do this, the parent component uses the `v-on` directive (or its shorthand `@`) to listen for the event.

### **Example: Parent Component Listening for Custom Event**

```html
<template>
  <div>
    <ChildComponent @childMessage="handleMessage" />
    <p>{{ message }}</p>
  </div>
</template>

<script>
import ChildComponent from './ChildComponent.vue';

export default {
  components: {
    ChildComponent
  },
  data() {
    return {
      message: ''
    };
  },
  methods: {
    handleMessage(message) {
      this.message = message;
    }
  }
};
</script>
```

- In this example, the parent component listens for the `childMessage` event using `@childMessage="handleMessage"`.
- When the child component emits the event, the `handleMessage` method is called with the data (`'Hello from Child!'`), and the message is displayed in the parent component.

---

## **Passing Data Through Custom Events**

Custom events are commonly used to send data from the child to the parent. The data can be anything: a string, number, object, or even an array.

### **Example: Sending Data via Custom Event**

```html
<template>
  <div>
    <button @click="sendData">Send Data to Parent</button>
  </div>
</template>

<script>
export default {
  methods: {
    sendData() {
      const data = { name: 'Vue.js', version: '3.2' };
      this.$emit('dataSent', data);  // Emit custom event with data
    }
  }
};
</script>
```

- In the above code, the child emits the `dataSent` event with an object containing the data (`{ name: 'Vue.js', version: '3.2' }`).

### **Parent Component Receiving Data**

```html
<template>
  <div>
    <ChildComponent @dataSent="receiveData" />
    <p>{{ receivedData.name }} - Version: {{ receivedData.version }}</p>
  </div>
</template>

<script>
import ChildComponent from './ChildComponent.vue';

export default {
  components: {
    ChildComponent
  },
  data() {
    return {
      receivedData: {}
    };
  },
  methods: {
    receiveData(data) {
      this.receivedData = data;  // Update parent with data sent from child
    }
  }
};
</script>
```

- The parent component listens for the `dataSent` event and receives the data (object) from the child. It then displays the data inside the parent.

---

## **Custom Event with Multiple Parameters**

You can pass multiple values in a custom event by sending them in an object or by emitting multiple events.

### **Example: Emitting Multiple Parameters**

```html
<template>
  <div>
    <button @click="sendMultipleData">Send Multiple Data</button>
  </div>
</template>

<script>
export default {
  methods: {
    sendMultipleData() {
      this.$emit('multipleData', 'Alice', 25);  // Emit two parameters
    }
  }
};
</script>
```

### **Parent Component Receiving Multiple Parameters**

```html
<template>
  <div>
    <ChildComponent @multipleData="handleMultipleData" />
    <p>{{ name }} is {{ age }} years old.</p>
  </div>
</template>

<script>
import ChildComponent from './ChildComponent.vue';

export default {
  components: {
    ChildComponent
  },
  data() {
    return {
      name: '',
      age: ''
    };
  },
  methods: {
    handleMultipleData(name, age) {
      this.name = name;
      this.age = age;  // Receive both parameters
    }
  }
};
</script>
```

- In this example, the child emits two parameters: `name` and `age`.
- The parent component receives both parameters and displays them.

---

## **Using `$emit` with Custom Events for Parent-to-Child Communication**

In some situations, the parent may want to trigger an event in the child component. While Vue generally uses props for parent-to-child communication, you can also use `$emit` in reverse.

### **Example: Parent Emitting to Child**

```html
<template>
  <div>
    <button @click="sendToChild">Send Data to Child</button>
    <ChildComponent ref="child" />
  </div>
</template>

<script>
import ChildComponent from './ChildComponent.vue';

export default {
  components: {
    ChildComponent
  },
  methods: {
    sendToChild() {
      // Trigger a method in the child component using $emit
      this.$refs.child.receiveDataFromParent('Data from Parent');
    }
  }
};
</script>
```

- Here, the parent component triggers the `receiveDataFromParent` method in the child component using `$refs` (a reference to the child component).
- This allows the parent to pass data directly to the child without relying on props or custom events.

---

## **Conclusion**

Now you know how to use **custom events** in Vue.js! 🎉

- **Emitting Events**: Child components can emit custom events using `this.$emit()`, and the parent component can listen for these events using `@eventName`.
- **Passing Data**: Custom events are perfect for passing data from the child to the parent.
- **Multiple Parameters**: You can emit multiple parameters with an event and handle them in the parent component.
- **Parent-to-Child Communication**: You can also use custom events in reverse to trigger child methods from the parent.

Custom events allow you to manage communication between components in a clean and structured way, keeping your application flexible and maintainable.

---

emitting let you fire or trigger the parent function from the child function

- App.vue
```vue
<template>
   <div v-if="showModel">
      <Modal :header="header" :text="text" theme="sale"  @close="toggleModal" /> //we assign the this.$emit('close') 
   </div>
   <button @click.alt="toggleModal">open modal</button> //event modifier click + alt key
</template>
<script>
import Modal from './components/Modal.vue'
export default{
   name: 'App',
   components: {Modal},
   data(){
      return{
         title: 'my title',
         header: 'my header',
         text: 'my text',
         showModal: false
      }
   },
   methods:{
      toggleModal(){
         this.showModal = !this.showModal
      }
   }   
}
</script>
```
- Modal.vue
```vue
<template>
   <div class="backdrop" @click.self="closeModal">  //event modifier click only happen on the self component
      <div class="modal" :class="{ sale: theme=== 'sale'}">
         <h1>{{ header }}</h1>
      </div>
   </div>
</template>
<script>
export default{
   props: ['header', 'text', 'theme'],
   methods:{
      closeModal(){
         this.$emit('close') //you can call it anything you like here I call it close
      }
   }
}

</script>
```



