# 🎁 Vue.js Slots — Like Lunchboxes You Can Fill 🍱

## 👶 What Is a Slot?

Imagine you have a **lunchbox** 🧃 with **an empty space** inside.  
Your mom says, “I prepared the lunchbox (component), but **you can decide what food to put in the empty spot (slot)**!”

That empty space is called a **slot** in Vue.js.

> 💡 In tech words: A **slot** lets you **insert custom content** into a component when you use it.

---

## 📦 Why Use Slots?

Slots help you:
- **Customize a component’s content** while keeping the layout/design the same.
- Make **reusable** and **flexible** components.

---

## 🏗️ Let's See a Simple Example

### 1. Create a `LunchBox.vue` component (like a reusable lunchbox 🍱)

```vue
<template>
  <div class="box">
    <h2>🍱 My Lunchbox</h2>
    <slot></slot> <!-- 👈 This is the empty slot -->
  </div>
</template>

<script>
export default {
  name: 'LunchBox',
};
</script>

<style>
.box {
  border: 2px dashed #aaa;
  padding: 10px;
  margin: 10px;
}
</style>
```

---

### 2. Use it in the Parent Component

```vue
<template>
  <LunchBox>
    <p>🥪 Sandwich</p>
    <p>🍎 Apple</p>
    <p>🍪 Cookie</p>
  </LunchBox>
</template>

<script>
import LunchBox from './LunchBox.vue';

export default {
  components: {
    LunchBox,
  },
};
</script>
```

---

🧠 What happens?

- The **LunchBox** component has a **slot** (a placeholder).
- The parent puts **custom food (content)** inside it.
- Result: A styled box with a list of lunch items inside!

---

## 📛 Named Slots (For More Than One Placeholder)

Let’s say you want to control **exactly where** to put things.

### LunchBox.vue with Named Slots

```vue
<template>
  <div class="box">
    <h2><slot name="title"></slot></h2>
    <div class="content"><slot></slot></div>
    <footer><slot name="footer"></slot></footer>
  </div>
</template>
```

### Usage:

```vue
<LunchBox>
  <template v-slot:title>
    🍙 Bento Time!
  </template>

  <p>🍤 Shrimp</p>
  <p>🍚 Rice</p>

  <template v-slot:footer>
    🧃 Drink Water!
  </template>
</LunchBox>
```

---

## 💡 Default Content in Slots

If the parent **doesn’t provide anything**, Vue can show **default content**:

```vue
<slot>🍽️ Nothing packed yet!</slot>
```

---

## 🎯 Summary — Slots Are...

| Thing         | What it Means |
|---------------|----------------|
| `<slot></slot>` | A placeholder for content |
| Default slot   | One empty space |
| Named slot     | More control over where to put things |
| Why?           | Reusability, flexibility, customization |

---



- passing custom temple into a component

- App.vue
```vue
<template>
  <h1>{{ title }}</h1>
  <div v-if="showModal">
      <Modal theme="sale" @close="toggleModal" >
         <template v-slot:links> //name slot for specific structure
            <a href="#">sign in</a>
            <a href="#">sign up</a>
         </template>
         <h1>My header<h1>
         <p>My Text</p>
      </Modal>
  </div> 
  <button @click.alt="toggleModal">open Modal</button>
</template>
```

- Modal.vue
```vue
<template>
  <div class="backdrop" @click.self="closeModal">
    <div class="modal" :class="{ sale: theme === 'sale'}">
       <slot>default content</slot>  //you can pass in the default content it will displayed if no slot content was assigned to it
       <div class="action">
           <slot name="links"></slot>
       </div> 
    </div>
  </div>
</template>

<style>
.modal .actions{
   text-align: center;
   margin: 30px 0 10px 0;
 }
.modal .actions a{
   color: #333;
   padding: 8px;
   border: 1px solid #eee;
   border-radius: 4px;
   text-decoration: none;
   margin: 10px;
}
</style>
```



