# **What Are Methods in Vue.js?**

In Vue.js, **methods** are functions that are used to handle events, perform actions, or carry out specific tasks when triggered. Unlike computed properties (which automatically return a value based on data), methods are triggered manually (like by clicking a button or submitting a form).

### **Why Should You Use Methods?**
- **Event Handling**: Methods are perfect for handling user interactions like button clicks, form submissions, and mouse events.
- **Performing Actions**: Methods let you execute specific actions, such as making an API call, processing data, or updating the UI.
- **Clear Intent**: Methods make your code explicit, meaning it's clear that you’re performing an action or calculation.

---

## **Basic Syntax of Methods**

In Vue.js, methods are defined in the `methods` option in your Vue component.

Here's the basic syntax for methods:

```javascript
methods: {
  methodName() {
    // Code for the method
  }
}
```

### **Using Methods in the Template**

Once a method is defined, you can use it in the template by attaching it to an event, such as a button click.

### **Example: Method to Handle Button Click**

```html
<template>
  <div>
    <button @click="greet">Click Me</button>
  </div>
</template>

<script>
export default {
  methods: {
    greet() {
      alert("Hello, Vue!");
    }
  }
};
</script>
```

- The `greet` method is triggered when the button is clicked (`@click="greet"`), and it shows an alert saying "Hello, Vue!".
- You can attach methods to events using the `v-on` directive (or its shorthand `@`), such as `click`, `mouseover`, `submit`, etc.

---

## **Methods with Parameters**

Methods can also accept parameters, allowing you to pass values to them when they are triggered.

### **Example: Method with Parameters**

```html
<template>
  <div>
    <button @click="sayHello('Alice')">Say Hello to Alice</button>
    <button @click="sayHello('Bob')">Say Hello to Bob</button>
  </div>
</template>

<script>
export default {
  methods: {
    sayHello(name) {
      alert(`Hello, ${name}!`);
    }
  }
};
</script>
```

- The `sayHello` method takes a `name` parameter, and when a button is clicked, it shows an alert with the name passed to the method.

---

## **Methods and Data**

You can access and update the component’s `data` properties inside methods. This allows methods to modify the state of the application and trigger reactivity.

### **Example: Method that Updates Data**

```html
<template>
  <div>
    <p>{{ message }}</p>
    <button @click="changeMessage">Change Message</button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: "Hello, World!"
    };
  },
  methods: {
    changeMessage() {
      this.message = "You clicked the button!";
    }
  }
};
</script>
```

- The `changeMessage` method changes the `message` data property when the button is clicked.
- Vue automatically re-renders the UI to reflect the updated `message`.

---

## **Methods and Events**

Methods can handle various events, such as mouse events, keyboard events, form submissions, etc.

### **Example: Handling Keyboard Input with Methods**

```html
<template>
  <div>
    <input type="text" @keyup="onKeyUp">
  </div>
</template>

<script>
export default {
  methods: {
    onKeyUp(event) {
      console.log(`You typed: ${event.target.value}`);
    }
  }
};
</script>
```

- The `onKeyUp` method is triggered whenever a key is pressed inside the input field (`@keyup="onKeyUp"`).
- The `event` object provides information about the event, such as the key pressed or the value of the input field.

---

## **Methods and Conditionals**

Methods can also be used in conjunction with conditional logic to perform actions based on certain conditions.

### **Example: Method with Conditional Logic**

```html
<template>
  <div>
    <button @click="toggleMessage">Toggle Message</button>
    <p>{{ message }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      message: "Welcome!"
    };
  },
  methods: {
    toggleMessage() {
      if (this.message === "Welcome!") {
        this.message = "Goodbye!";
      } else {
        this.message = "Welcome!";
      }
    }
  }
};
</script>
```

- The `toggleMessage` method checks the current `message` value and toggles it between "Welcome!" and "Goodbye!" when the button is clicked.

---

## **Calling Multiple Methods**

Sometimes, you might need to call multiple methods in response to an event or action. You can do this by calling one method from within another.

### **Example: Calling Multiple Methods**

```html
<template>
  <div>
    <button @click="performAction">Perform Action</button>
  </div>
</template>

<script>
export default {
  methods: {
    performAction() {
      this.methodOne();
      this.methodTwo();
    },
    methodOne() {
      console.log("First method executed");
    },
    methodTwo() {
      console.log("Second method executed");
    }
  }
};
</script>
```

- The `performAction` method calls both `methodOne` and `methodTwo` when the button is clicked.

---

## **Methods and API Calls**

You can use methods to make API calls, allowing you to fetch data from a server and display it in your Vue app.

### **Example: Method for Fetching Data**

```html
<template>
  <div>
    <button @click="fetchData">Fetch Data</button>
    <p>{{ responseData }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      responseData: null
    };
  },
  methods: {
    async fetchData() {
      try {
        const response = await fetch("https://jsonplaceholder.typicode.com/posts/1");
        const data = await response.json();
        this.responseData = data.title;
      } catch (error) {
        console.error("Error fetching data:", error);
      }
    }
  }
};
</script>
```

- The `fetchData` method makes an API call to get data from a placeholder API and updates the `responseData` property with the result.
- The `async/await` syntax is used to handle asynchronous operations more easily.

---

## **Conclusion**

You’ve now learned how to use **methods** in Vue.js! 🎉

- **Event Handling**: Methods are perfect for handling events like clicks, input changes, and form submissions.
- **Actions**: Methods are used to perform actions, such as updating data, making API calls, or processing input.
- **Reactivity**: Methods can modify data properties, and Vue will automatically update the DOM to reflect the changes.

### **When to Use Methods**:
- Use methods when you need to **perform actions** (such as handling an event, making an API call, or updating data).
- Methods are not cached like computed properties, so they are recalculated each time they are called.
