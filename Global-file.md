- Create a new global file in the `assets` folder for example `global.css`
- To use the global file you need to import it in the `main.js` file
```vue
import {crateApp} from 'vue'
import App from './App.vue' 
import './assets/global.css'

createApp(App).mount('#app')
```