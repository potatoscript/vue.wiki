## **What is Form Handling in Vue.js?**

Vue.js makes it easy to work with forms and input fields. With Vue, you can create dynamic forms that automatically update your data model. The two-way data binding provided by the `v-model` directive simplifies form handling by ensuring the input field value is always in sync with the model.

---

## **Basic Form Setup**

### **Two-Way Binding with `v-model`**

The `v-model` directive in Vue.js is used to create a two-way binding between form elements (like input fields) and data in your Vue instance. This means any change in the input field will automatically update the data model, and any changes in the data model will be reflected in the input field.

#### **Example: Simple Input Binding**

```html
<template>
  <div>
    <label for="name">Name:</label>
    <input type="text" id="name" v-model="name">
    <p>Your name is: {{ name }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      name: "",
    };
  },
};
</script>
```

- **Explanation**: The input field is bound to the `name` data property using `v-model`. When you type in the input field, the `name` data property gets updated, and the `<p>` tag automatically displays the current value of `name`.

---

## **Working with Different Input Types**

Vue.js can handle various input types, such as text, number, checkbox, radio buttons, and more, with `v-model`. Let’s see how it works with different types of input.

### **Text Input**

A regular text input field uses `v-model` for two-way data binding.

#### **Example: Text Input**

```html
<template>
  <div>
    <label for="email">Email:</label>
    <input type="text" id="email" v-model="email">
    <p>Your email is: {{ email }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      email: "",
    };
  },
};
</script>
```

- **Explanation**: This example binds the `email` data property to the input field. As you type in the input, the `email` property updates.

---

### **Checkboxes**

To handle checkboxes, Vue binds the `v-model` to a boolean value or an array for multiple checkboxes.

#### **Example: Checkbox Binding**

```html
<template>
  <div>
    <label for="accept">Accept Terms & Conditions</label>
    <input type="checkbox" id="accept" v-model="accepted">
    <p>Accepted: {{ accepted }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      accepted: false, // Starts as unchecked
    };
  },
};
</script>
```

- **Explanation**: The checkbox is bound to the `accepted` data property. When the checkbox is checked, the `accepted` property will be `true`; when unchecked, it will be `false`.

---

### **Radio Buttons**

Radio buttons allow you to choose only one option in a group. Vue binds the selected value to a data property using `v-model`.

#### **Example: Radio Button Binding**

```html
<template>
  <div>
    <label for="male">Male</label>
    <input type="radio" id="male" value="Male" v-model="gender">
    <label for="female">Female</label>
    <input type="radio" id="female" value="Female" v-model="gender">
    <p>Gender: {{ gender }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      gender: "",
    };
  },
};
</script>
```

- **Explanation**: The `v-model` is bound to the `gender` data property. The value of `gender` will be either `"Male"` or `"Female"` based on the radio button selected.

---

### **Select Dropdown**

Vue makes it easy to bind a `select` dropdown to a data property. You can use `v-model` to bind the selected value.

#### **Example: Select Dropdown Binding**

```html
<template>
  <div>
    <label for="fruit">Choose a fruit:</label>
    <select id="fruit" v-model="selectedFruit">
      <option value="apple">Apple</option>
      <option value="banana">Banana</option>
      <option value="cherry">Cherry</option>
    </select>
    <p>Selected fruit: {{ selectedFruit }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      selectedFruit: "apple", // Default selected option
    };
  },
};
</script>
```

- **Explanation**: The `v-model` directive binds the `selectedFruit` property to the selected option in the dropdown. The value of `selectedFruit` will change when a different option is selected.

---

## **Form Validation**

You can validate input fields in Vue.js before submitting a form. Vue does not have built-in validation, but you can use computed properties or methods to validate the form data.

### **Example: Simple Validation**

```html
<template>
  <div>
    <form @submit.prevent="submitForm">
      <label for="username">Username:</label>
      <input type="text" id="username" v-model="username" />
      <p v-if="usernameError" style="color: red;">Username is required</p>
      
      <button type="submit" :disabled="!username">Submit</button>
    </form>
  </div>
</template>

<script>
export default {
  data() {
    return {
      username: "",
      usernameError: false,
    };
  },
  methods: {
    submitForm() {
      if (this.username.trim() === "") {
        this.usernameError = true;
      } else {
        alert("Form Submitted!");
      }
    },
  },
};
</script>
```

- **Explanation**: The form checks if the `username` field is empty before submission. If it's empty, an error message is shown. The submit button is disabled until the username is filled.

---

## **Handling Form Submit**

You can handle form submissions with Vue.js by using the `@submit` event. The `@submit.prevent` directive prevents the default form submission behavior, allowing you to handle the submission in your own way.

### **Example: Form Submit Handling**

```html
<template>
  <div>
    <form @submit.prevent="handleSubmit">
      <label for="email">Email:</label>
      <input type="email" id="email" v-model="email" />
      
      <button type="submit">Submit</button>
    </form>
    <p>Submitted Email: {{ submittedEmail }}</p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      email: "",
      submittedEmail: "",
    };
  },
  methods: {
    handleSubmit() {
      this.submittedEmail = this.email;
      this.email = ""; // Reset the form
    },
  },
};
</script>
```

- **Explanation**: When the form is submitted, the `handleSubmit` method is called. It updates the `submittedEmail` with the value of the `email` data property and then clears the input field.

---

## **Conclusion**

Vue.js makes handling forms and input fields easy with the `v-model` directive, allowing you to create dynamic and interactive forms with two-way data binding. By using `v-model`, you can quickly link input fields to the data model and ensure the UI stays updated as the model changes.

Whether you’re working with text fields, checkboxes, radio buttons, or select dropdowns, Vue.js provides simple syntax and clear structure for creating user-friendly forms. You can further enhance your forms by adding validation, handling submit events, and customizing the user experience.

- InputForm.vue
```vue
<template>
   <form @submit.prevent="handleSubmit">  <!--the event modifier .prevent will prevent the page been reload after submit-->
      <label>Email:</label>
      <input type="email" required v-model="email">

      <label>Password:</label>
      <input type="password" required v-model="password">
      <div v-if="passwordError" class="error">{{ passwordError }}</div>

      <label>Language:</label>
      <select v-model="language">
          <option value="c#">C# Language</option>
          <option value="JavaScript">JavaScript Language</option>
      </select>

      <label>Skills:</label>
      <input type="text" v-model="tempSkill" @keyup.alt="addSkill">
 <!--use keyup event to store the value into skills array-->
 <!--use event modifier .alt is to prevent the comma been stored inside the array-->
      <div v-for="skill in skills" :key="skill" class="skill">
          <span @click="deleteSkill(skill)">{{ skill }}</span>
      </div>

      <!--bool checkbox-->
      <div class="terms">
         <input type="checkbox" required v-model="terms">
         <label>Accept terms and conditions</label>
      </div>

      <!--grouping checkbox with array-->
      <div>
         <input type="checkbox" value="Bruce"  v-model="names">
         <label>Brue</label>
      </div>
      <div>
         <input type="checkbox" value="Mike"  v-model="names">
         <label>Mike</label>
      </div>
      <div>
         <input type="checkbox" value="Michael"  v-model="names">
         <label>Michael</label>
      </div>

      <div class="submit">
         <button>Create an Account</button> <!--when any <button> been clicked will submit the form-->
      </div>

   </form>

   <p>Names; {{ names }}</p>


</template>
<script>
export default{
   data(){
      return{
         email: '',
         password: '',
         language: 'c#',
         terms: false,
         names: [],
         tempSkill: '',
         skills:[], //store all the skill in an array
         passwordError: ''
   },
   methods:{
      addSkill(e){
         if(e.key === ',' && this.tempSkill){ //if this.tempSkill is not empty mean it is true
            if(!this.skills.includes(this.tempSkill)){
               this.skills.push(this.tempSkill)
            }
            this.tempSkill = ''
         }
      },
      deleteSkill(skill){
         this.skills = this.skills.filter((item) => {
             return skill !== item
         })
      },
      handleSubmit(){
         //check the validation of the password
         this.passwordError = this.password.length > 5 ? 
            '' : 'Password must be at least 6 chars long'
   
         // later we can use these values for our database
         if(!this.passwordError){
             console.log('email: ', this.email)
             console.log('password: ', this.password)
             console.log('language: ', this.language)
         }

      }
   }
}
</script>
<style>
   form{
      max-width:450px;
      margin: 30px auto;
      background: white;
      text-align: left;
      padding: 40px;
      border-radius: 10px;
   }
   label{
      color:#aaa;
      display: inline-block;
      margin: 25px 0 15px;
      font-size: 0.6em;
      text-transform: uppercase;
      letter-spacing: 1px;
      font-weight: bold;
   }
   input, select{
      display: block;
      padding: 10px 6px;
      width: 100%
      box-sizing: border-box;
      border: none;
      border-bottom: 1px solid #ddd;
      color: #555;
   }
   input[type="checkbox"]{
      display: inline-block;
      width: 16px;
      margin: 0 10px 0 0;
      position: relative;
      top: 2px;
   }
   .skill{
      display: inline-block;
      margin: 20px 10px 0 0;
      padding: 6px 12px;
      background: #eee;
      border-radius: 20px;
      font-size: 12px;
      letter-spacing: 1px;
      font-weight: bold;
      color: #777;
      cursor: pointer;
    }
    button{
       background: #0b6dff;
       border: 0;
       padding: 10px 20px;
       margin-top: 20px;
       color: white;
       border-radius: 20px;
    }
    .submit{
       text-align: center;
    }
    .error{
       color: #ff0062;
       margin-top: 10px;
       font-size: 0.8em;
       font-weight:bold;
    }
</style>
```




