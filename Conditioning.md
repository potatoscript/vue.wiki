## **What is Conditional Rendering?**
**Conditional rendering** allows you to display or hide elements in your Vue component based on certain conditions, such as data or computed properties. In Vue.js, you can conditionally render parts of your template using **directives** like `v-if`, `v-else-if`, `v-else`, and `v-show`.

---

## **Key Directives for Conditional Rendering**

### 1. **v-if**
The `v-if` directive conditionally renders an element or a block of code based on a boolean expression. If the expression evaluates to `true`, the element is added to the DOM. If it’s `false`, the element is removed from the DOM.

#### **Syntax:**
```html
<div v-if="showElement">This element is visible if showElement is true.</div>
```

#### **Example:**
```html
<template>
  <div>
    <button @click="toggleVisibility">Toggle Element</button>
    <div v-if="isVisible">This is a toggleable element!</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isVisible: false,  // Element is hidden initially
    };
  },
  methods: {
    toggleVisibility() {
      this.isVisible = !this.isVisible;  // Toggles the visibility
    },
  },
};
</script>
```
- In this example, the element inside `<div v-if="isVisible">` will only appear if `isVisible` is `true`.

---

### 2. **v-else-if**
The `v-else-if` directive can be used when you need to chain multiple conditions. It must follow a `v-if` or another `v-else-if` directive.

#### **Syntax:**
```html
<div v-if="condition1">Condition 1</div>
<div v-else-if="condition2">Condition 2</div>
<div v-else>Default Condition</div>
```

#### **Example:**
```html
<template>
  <div>
    <div v-if="status === 'loading'">Loading...</div>
    <div v-else-if="status === 'success'">Data Loaded Successfully!</div>
    <div v-else>If status is unknown, show this message.</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      status: 'loading',  // status can be 'loading', 'success', or others
    };
  },
};
</script>
```
- The condition that matches the current value of `status` will render the corresponding message. If none match, the `v-else` block is displayed.

---

### 3. **v-else**
The `v-else` directive is used as a fallback when the preceding `v-if` or `v-else-if` evaluates to `false`. It must be placed immediately after a `v-if` or `v-else-if`.

#### **Syntax:**
```html
<div v-if="isVisible">This element is visible if isVisible is true.</div>
<div v-else>This element is shown when isVisible is false.</div>
```

#### **Example:**
```html
<template>
  <div>
    <button @click="toggleVisibility">Toggle Element</button>
    <div v-if="isVisible">This is visible!</div>
    <div v-else>This is hidden when the element is visible.</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isVisible: false,
    };
  },
  methods: {
    toggleVisibility() {
      this.isVisible = !this.isVisible;  // Toggles the visibility
    },
  },
};
</script>
```
- If `isVisible` is `true`, the first `div` will be shown. If `isVisible` is `false`, the second `div` will be shown instead.

---

### 4. **v-show**
The `v-show` directive also conditionally renders an element, but instead of removing it from the DOM, it toggles its `display` CSS property.

- **Difference between `v-if` and `v-show`**:
  - `v-if` adds or removes the element from the DOM based on the condition.
  - `v-show` always keeps the element in the DOM but simply toggles its visibility using `display: none`.

#### **Syntax:**
```html
<div v-show="isVisible">This element will be shown or hidden based on isVisible.</div>
```

#### **Example:**
```html
<template>
  <div>
    <button @click="toggleVisibility">Toggle Element</button>
    <div v-show="isVisible">This element's visibility is toggled by v-show!</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      isVisible: false,  // Element is hidden initially
    };
  },
  methods: {
    toggleVisibility() {
      this.isVisible = !this.isVisible;  // Toggles the visibility
    },
  },
};
</script>
```
- Here, the element's visibility will be toggled without removing it from the DOM.

---

## **When to Use `v-if` vs `v-show`**

- **Use `v-if`**: When the condition is unlikely to change frequently, or the element is expensive to render (like an API call or a large component).
- **Use `v-show`**: When the element's visibility is frequently toggled, as `v-show` is faster because it doesn’t re-render the element, just toggles its CSS `display` property.

---

## **Nested Conditional Rendering**

You can also nest `v-if`, `v-else-if`, and `v-else` inside each other for more complex conditions.

#### **Example:**
```html
<template>
  <div>
    <div v-if="status === 'loading'">Loading...</div>
    <div v-else-if="status === 'error'">Error occurred!</div>
    <div v-else>
      <p v-if="items.length === 0">No items available.</p>
      <p v-else>Items are available!</p>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      status: 'loading',  // Can be 'loading', 'error', or others
      items: [],
    };
  },
};
</script>
```
- In this example, we first check for `status` conditions, then if no status matches, we check if the `items` array is empty.

---

## **Conclusion**

Conditional rendering in Vue.js is an important concept that allows you to manage what gets displayed in your app based on specific conditions. You can use directives like `v-if`, `v-else-if`, `v-else`, and `v-show` to control this behavior in a simple and efficient way. Understanding when to use each directive (depending on whether the element should be removed from the DOM or simply hidden) will help improve the performance and maintainability of your Vue.js applications.



```vue
<div v-if="showMemo">
   My Memo here
</div>

<button @click="toggleShowMemo">
   <span v-if="showMemo">Hide Memo</span>
   <span v-if="!showMemo">Show Memo</span>
or <span v-else>Show Memo</span>
</button>
```
- you also can use the `v-show` and it is more light weight. It is css
```vue
   <div v-show="showMemo">some other memo here</div>
```
- app.js <br>
  `!this.showMemo` mean if `this.showMemo` is true it will be false and vice versa
```js
  data(){
     return{
        showMemo: true
     }
  },
  methods:{
     toggleShowMemo(){
        this.showMemo = !this.showMemo
     }
  }
```






