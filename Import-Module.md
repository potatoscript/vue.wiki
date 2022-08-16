- variables.js module
```javascript
  const variables = {
    API_URL: "http://127.0.0.1:8000/",
    PHOTO_URL: "http://localhost:8000/Photos/",
  }; 
  export default variables;
```
- ApplicationView.vue
```vue.js
<script>
import variables from "../assets/js/variables.js";
import axios from "axios";
console.log(variables.API_URL);
export default {
  setup() {},
  data() {
    return {
      departments: [],
    };
  },
  methods: {
    refreshData() {
      axios.get(variables.API_URL + "department").then((response) => {
        this.departments = response.data;
      });
    },
  },
  mounted: function () {
    this.refreshData();
  },
};
</script>
```