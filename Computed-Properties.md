# **What Are Computed Properties?**

In Vue.js, **computed properties** are special properties that depend on other data. They allow you to create dynamic values based on your data, and they automatically update when the underlying data changes.

### **Why Should You Use Computed Properties?**
- **Automatic Recalculation**: Computed properties only update when their dependencies (data properties) change. This means Vue.js optimizes performance by not recalculating the values unnecessarily.
- **Cleaner Code**: They make your code easier to maintain and read by moving complex logic away from the template and into JavaScript.
- **Declarative Syntax**: You can use them like regular properties in the template, but they can perform more complex logic behind the scenes.

---

## **Basic Syntax of Computed Properties**

A computed property is defined in the `computed` option in a Vue component.

Here’s the basic syntax for computed properties:

```javascript
computed: {
  propertyName() {
    // return the computed value based on your data
  }
}
```

### **Using Computed Properties in the Template**

Once a computed property is defined, you can use it in the template just like regular data properties.

Example:

```html
<template>
  <div>
    <h1>{{ fullName }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstName: 'John',
      lastName: 'Doe'
    };
  },
  computed: {
    fullName() {
      return `${this.firstName} ${this.lastName}`;
    }
  }
};
</script>
```

- The `fullName` computed property combines the `firstName` and `lastName` properties to create a full name.
- Every time `firstName` or `lastName` changes, the `fullName` computed property will automatically update and re-render the template.

---

## **Computed vs Methods**

You might be wondering: **When should I use a computed property vs a method?** Here's a simple difference:

- **Computed Property**: When you want to return a value based on reactive data and you want Vue to cache the result for performance.
- **Method**: When you want to perform an action (e.g., handle a click or event) and don’t need the result to be cached.

**Example: Computed Property vs Method**

### Using a **Method**:
```html
<template>
  <div>
    <h1>{{ getFullName() }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstName: 'John',
      lastName: 'Doe'
    };
  },
  methods: {
    getFullName() {
      return `${this.firstName} ${this.lastName}`;
    }
  }
};
</script>
```
- Every time the component re-renders, the `getFullName` method is called again, even if `firstName` or `lastName` hasn't changed. This could be inefficient.

### Using a **Computed Property**:
```html
<template>
  <div>
    <h1>{{ fullName }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstName: 'John',
      lastName: 'Doe'
    };
  },
  computed: {
    fullName() {
      return `${this.firstName} ${this.lastName}`;
    }
  }
};
</script>
```
- The `fullName` computed property will only recompute when `firstName` or `lastName` changes. Vue optimizes performance by caching the result.

---

## **Using Computed Properties with Conditions**

You can use computed properties to return values based on conditions. This is useful when you need to format data or create custom logic based on certain conditions.

### **Example: Conditional Computed Property**

```html
<template>
  <div>
    <h1>{{ greetingMessage }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isMorning: true
    };
  },
  computed: {
    greetingMessage() {
      return this.isMorning ? 'Good Morning!' : 'Good Evening!';
    }
  }
};
</script>
```

- In this example, the `greetingMessage` computed property checks the value of `isMorning` and returns a different greeting depending on the time of day.

---

## **Computed Properties with Multiple Dependencies**

A computed property can depend on multiple data properties. If any of the data properties change, the computed property will update automatically.

### **Example: Multiple Dependencies**

```html
<template>
  <div>
    <h1>Total Price: {{ totalPrice }}</h1>
  </div>
</template>

<script>
export default {
  data() {
    return {
      price: 20,
      quantity: 5
    };
  },
  computed: {
    totalPrice() {
      return this.price * this.quantity;
    }
  }
};
</script>
```

- Here, the `totalPrice` computed property depends on both `price` and `quantity`. If either of them changes, `totalPrice` will automatically update.

---

## **Read-Only vs Writable Computed Properties**

By default, computed properties are **read-only**. This means that you can access them, but you can't assign a new value to them directly. However, you can create **writable computed properties** with **getter and setter** functions.

### **Example: Writable Computed Property**

```html
<template>
  <div>
    <h1>{{ fullName }}</h1>
    <input v-model="fullName" />
  </div>
</template>

<script>
export default {
  data() {
    return {
      firstName: 'John',
      lastName: 'Doe'
    };
  },
  computed: {
    fullName: {
      get() {
        return `${this.firstName} ${this.lastName}`;
      },
      set(newValue) {
        const names = newValue.split(' ');
        this.firstName = names[0];
        this.lastName = names[1];
      }
    }
  }
};
</script>
```

- In this example, `fullName` is a **writable computed property**. The `get` method computes the full name, and the `set` method updates the `firstName` and `lastName` based on the input from the user.

---

## **Conclusion**

You’ve now learned how to use **computed properties** in Vue.js! 🎉

- **Automatic Updates**: Computed properties automatically update when their dependencies change.
- **Cache and Performance**: Vue optimizes computed properties for performance, caching their results until necessary.
- **Readable Code**: Computed properties make your code more readable and clean by separating complex logic from the template.

### **When to Use Computed Properties**:
- Use computed properties when you need to **calculate** a value based on other data and want Vue to handle updates automatically.
- Use **methods** for actions that don’t depend on reactive data and don’t need to be cached.


---

- computed property is the way to define data property that depended on other data
- use javascript filter function to filter the member that have the isTarget = true
```js
data(){
   return{
      url: 'http//www.memberimg.com',
      members:[
         {name:'bruce', age:45, img: 'imgdir/1.jpg', isTarget:true },
         {name:'mike', age:15, img: 'imgdir/2.jpg', isTarget:false },
         {name:'michael', age:50, img: 'imgdir/3.jpg', isTarget:true },
      ]   
   }
},
computed:{
   filteredMembers(){
      return this.members.filter((member) => member.isTarget)
   }
}
```

```vue
<li v-for="member in filteredMmembers" :class="{ fav: member.isTarget }" @click="toggleFav(member)">
   <img :src="member.img" :alt="member.name">
</li>
```



