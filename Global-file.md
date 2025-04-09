## **What is a Global File in Vue.js?**
In Vue.js, a **Global File** refers to any file that you want to make available throughout your Vue application. This might include global styles, global JavaScript functions, or components that should be used across different parts of your application. Instead of importing these files into every component individually, you can import them globally so they can be accessed by any component without the need to import them repeatedly.

---

## **Why Use Global Imports?**
Using global imports can help you:

- **Avoid Repetitive Imports**: If you have utility functions, styles, or components that are used across multiple files, you don’t need to import them in every single component.
- **Clean Up Code**: It makes the code more concise and easier to maintain.
- **Efficient Management**: You can manage your global styles or configurations from a single place.

---

## **How to Create and Import a Global File in Vue.js**

Here’s how to set up and use global files in a Vue.js project.

### **Step 1: Create Your Global File**

1. **Create a new file** in the `src/assets` or `src/` directory of your Vue project. For example, let's create a **global styles** file.

    Create `src/assets/globalStyles.css`:
    ```css
    /* globalStyles.css */
    body {
      font-family: Arial, sans-serif;
      background-color: #f4f4f4;
    }

    h1 {
      color: #4CAF50;
    }
    ```

    This file contains some basic global styles like setting the background color and defining the font for the entire app.

2. You can also create global JavaScript files or other assets in a similar manner. For example, if you have utility functions or configuration settings you want to use throughout the app, you can create a `src/assets/globalFunctions.js` file:

    ```javascript
    // globalFunctions.js
    export const greetUser = (name) => {
      return `Hello, ${name}!`;
    };

    export const getCurrentDate = () => {
      return new Date().toLocaleDateString();
    };
    ```

### **Step 2: Import the Global File**

Now that you've created the file, you need to import it globally so it can be accessed anywhere in your Vue application.

#### **For Global Styles:**
1. Open the `src/main.js` file (or `src/main.ts` for TypeScript projects). This is the entry point of your application where Vue is initialized.

2. Import the global CSS file at the top of the `main.js` file:

    ```javascript
    // main.js
    import { createApp } from 'vue';
    import App from './App.vue';

    // Import global styles
    import './assets/globalStyles.css';

    createApp(App).mount('#app');
    ```

    By importing the global styles here, Vue will apply them to the entire application, and you won't need to import them again in individual components.

#### **For Global JavaScript Functions or Objects:**
If you have utility functions or configuration files you want to use globally, you can import them and attach them to the global `Vue` object so they can be accessed anywhere in your app.

1. Import the **global JavaScript functions** in `src/main.js`:

    ```javascript
    import { createApp } from 'vue';
    import App from './App.vue';

    // Import global functions
    import * as globalFunctions from './assets/globalFunctions.js';

    const app = createApp(App);

    // Make global functions available in all components
    app.config.globalProperties.$globalFunctions = globalFunctions;

    app.mount('#app');
    ```

    Now, in any Vue component, you can access the global functions by using `this.$globalFunctions`:

    ```javascript
    // In any Vue component
    export default {
      mounted() {
        console.log(this.$globalFunctions.greetUser('Lucy')); // "Hello, Lucy!"
      }
    };
    ```

---

## **Accessing Global Files in Vue Components**

Now that your global files are imported, you can access them anywhere in your app.

### **Using Global Styles:**
Once global styles are imported in `main.js`, you don't need to import them in individual components. The styles will automatically apply to your entire app.

```html
<template>
  <div>
    <h1>Welcome to My Vue App!</h1>
  </div>
</template>

<script>
export default {
  name: 'App',
};
</script>

<style scoped>
/* This component will use the global styles from globalStyles.css */
</style>
```

### **Using Global JavaScript Functions:**
If you imported global functions as shown earlier, you can access them from any component.

```html
<template>
  <div>
    <h1>{{ greetingMessage }}</h1>
  </div>
</template>

<script>
export default {
  name: 'Home',
  data() {
    return {
      greetingMessage: this.$globalFunctions.greetUser('Lucy'),  // Use global function
    };
  },
};
</script>
```

---

## **Conclusion**

Now you know how to use **global file imports** in Vue.js! Here's a quick recap of the steps:

1. **Create the Global File**: This could be styles, functions, or configurations.
2. **Import the Global File**: Use `import` in `main.js` to include global files for styles and JavaScript functions.
3. **Access Global Files**: You can use the global file in any component of your Vue.js application.



- Create a new global file in the `assets` folder for example `global.css`
- To use the global file you need to import it in the `main.js` file
```js
import {crateApp} from 'vue'
import App from './App.vue' 
import './assets/global.css'

createApp(App).mount('#app')
```