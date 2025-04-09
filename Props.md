# 🎁 Vue.js Props — The Gift-Giving System 🎁

## 👶 What are "Props"?

Think of **props** as **gifts** (short for “properties”) that a **parent component gives to a child component**.

Imagine this:
- A **Parent** says: "Hey Child, here’s a toy (prop)!"
- The **Child** receives the toy (prop) and plays with it.

In Vue.js, this is how components share information.

---

## 📦 Why Use Props?

Props help us:
- Reuse components (make one component do many things by sending different data).
- Pass custom information from a parent to a child component.
- Keep your code clean and organized!

---

## 🏗️ Example Setup

Let’s make it real with code.

### 1. Parent Component

```vue
<template>
  <div>
    <h1>🌟 Welcome!</h1>
    <Greeting name="Lucy" />
    <Greeting name="Max" />
  </div>
</template>

<script>
import Greeting from './Greeting.vue';

export default {
  components: {
    Greeting,
  },
};
</script>
```

### 2. Child Component (Greeting.vue)

```vue
<template>
  <p>Hello, my name is {{ name }}! 👋</p>
</template>

<script>
export default {
  props: ['name'], // Receiving the prop
};
</script>
```

### 🧠 What’s Happening?

- The **Parent** uses `<Greeting name="Lucy" />`.
- The **Child** receives the `"Lucy"` value as a prop and uses it in `{{ name }}`.
- You can reuse the `<Greeting />` component for **any name**!

---

## 🔒 Best Practice: Validate Props

To make your component stronger and safer, **validate** your props like this:

```vue
<script>
export default {
  props: {
    name: {
      type: String,
      required: true,
    },
  },
};
</script>
```

This checks:
- Is `name` a **String**?
- Is `name` **required**?

If someone forgets to pass the `name`, Vue will show a helpful warning.

---

## 🎯 Multiple Props Example

```vue
<template>
  <div>
    <ProfileCard name="Berry" age="10" />
  </div>
</template>
```

In `ProfileCard.vue`:

```vue
<template>
  <p>{{ name }} is {{ age }} years old! 🎂</p>
</template>

<script>
export default {
  props: {
    name: String,
    age: Number,
  },
};
</script>
```

> If you pass `"10"` (a string) to `age`, Vue will **warn you** because it expected a `Number`.

✅ To fix: `<ProfileCard name="Berry" :age="10" />`

---

## 🏓 Parent-to-Child Communication = Props  
(Child-to-Parent = Events, which we learned before!)

---

## 🧁 Summary — Props Are...

| Concept         | Easy Explanation                          |
|----------------|--------------------------------------------|
| What?           | Props are like gifts from parent to child |
| How to use?     | Add props in the child, pass values in parent |
| Why?            | Reusability and clean code                |
| Tip             | Use `type` and `required` for validation  |

---



- reusability
- we can put reuse data in one place

- to assign prop with something non string you need to use data-bind
- App.vue (parent component)
```vue
<template>
  <Modal :header="header" text="other prop message" :nonstring="['myage', 35]"  theme="sale" />
</template>
<script>
import Modal from './components/Modal.vue'
export default{
   name: 'App',
   components: {Modal},
   data(){
      return {
        header: 'my prop data'
      }
   }
}
</script>
```
- Modal.vue (child component)
```vue
<template>
   <div class="backdrop">
     <div class="modal" :class="{ sale: theme === 'sale'}"> //data bind class will add the new class sale if it is true
         <h1>{{ header }}</h1>
         <p>{{ text }}</p>
     </div>
   </div>
</template>
<script>
export default{
   name: 'Modal',
   props: ['header', 'text', 'nonstring', 'theme']
}
</script>
<style>
.modal.sale{
   background: crimson;
   color:white;
}
.modal.sale h1{
   color:white;
}
</style>
```





