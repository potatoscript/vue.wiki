# Vue.js Cheat Sheets:
| Title    | Remark/code  |
| -------------| -----|
| attribute binding| `<a v-bind:href="url">link</a>` or `: = v-bind:`|
| [Basic](https://github.com/potatoscript/vue/wiki/Basic) | Basic Structure |
| Build your Vue.JS App | Open the terminal and execute `npm run build` and copy folder `dist` to your server |
| [Computed Properties](https://github.com/potatoscript/vue/wiki/Computed-Properties) | filter |
| [Dynamic Class](https://github.com/potatoscript/vue/wiki/Dynamic-Class) | conditioning give a class |
| [Emitting Custom Events](https://github.com/potatoscript/vue/wiki/Emitting-Custom-Events) | `this.$emit('close')` and Event Modifier  |
| [Fetch API data and resolve CORS](https://github.com/potatoscript/vue/wiki/API-Resolve-CORS) | |
| [Global file](https://github.com/potatoscript/vue/wiki/Global-file) | in `assets` folder  |
| [LifeCycle Hooks](https://github.com/potatoscript/vue/wiki/Lifecycle-Hooks) | `beforeCreate` `created` `beforeMount` `mounted` `beforeUpdate` `updated` `beforeUnmount` `unmounted`  |
| [Popup Modal](https://github.com/potatoscript/vue/wiki/Popup-Modal) |  |
| [Props](https://github.com/potatoscript/vue/wiki/Props) | passing value from parent component into child component |
| [Router](https://github.com/potatoscript/vue/wiki/Router) | `Navbar Component` `Article Component` `Sidebar Component`  |
| [Router 2](https://github.com/potatoscript/vue/wiki/Router-2) | use default (Vue 3 Preview) |
| [Router - Redirects](https://github.com/potatoscript/vue/wiki/Router-Redirects) | Redirects & 404's  |
| [Customized Router](https://github.com/potatoscript/vue/wiki/Customized-Router) | Create your own router |
| [$route.query](https://github.com/potatoscript/vue/wiki/$route.query) | get query parameter value  |
| [Slots](https://github.com/potatoscript/vue/wiki/slots) | reuse the Modal content structure by passing the template content into component|
| [Teleport](https://github.com/potatoscript/vue/wiki/teleport) | vue3 feature, put your component content to other place|
| [Template Refs](https://github.com/potatoscript/vue/wiki/Refs) | `this.$refs.name` = `document.getElementById("name")` |
| [v-conditioning](https://github.com/potatoscript/vue/wiki/Conditioning) | `v-if` and `v-show`|
| [v-for](https://github.com/potatoscript/vue/wiki/v-for) | Outputting Lists |
| [v-model](https://github.com/potatoscript/vue/wiki/v-model) | Forms & Input Fields `filter` `included` `submit`  |
| [v-on:EventHandling](https://github.com/potatoscript/vue/wiki/EventHandling) | `v-on:` or `@`　click, dblclick, mouseover, mouseleave, mousemove|
| [Boostrap](https://github.com/potatoscript/vue/wiki/bootstrap) | [Adding bootstrap to Vue CLI project - Stack Overflow](https://stackoverflow.com/questions/42684661/adding-bootstrap-to-vue-cli-project) |
| [Import Module](https://github.com/potatoscript/vue/wiki/Import-Module) | need to export it first `export default moduleName;` |
| [Deploying Vue.js app to Github Pages](https://github.com/potatoscript/vue/wiki/deploy-to-github) | use bash to `chmod +x deploy.sh` |
| [Chart.js in Vue.js app](https://github.com/potatoscript/vue/wiki/chartjs) | use chart.js in vue js application |
| [Dictionary List](https://github.com/potatoscript/vue/wiki/dictionary) | get dictionary data |
| [watch](https://github.com/potatoscript/vue/wiki/watch) | Event on route change |

- [getting Delete 'cr' [prettier/prettier]?](https://stackoverflow.com/questions/53516594/why-do-i-keep-getting-delete-cr-prettier-prettier)
  - solution : Setting the "endOfLine":"auto" in your .prettierrc (or .prettierrc.json) file (inside the object)
  - Or set the following inside the rules object of the eslintrc file.
  ```vue
   'prettier/prettier': [
     'error',
     {
       'endOfLine': 'auto',
     }
   ]
   ```
  - Getting 404 error on axios
    - set the `<input type="number">` if it is integer

- To disable vue/multi-word-component-names eslint rue in `.eslintrc.js`<br>
  `rules:{ 'vue/multi-word-component-names' : 0 }`

