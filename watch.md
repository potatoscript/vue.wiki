- Event on route change
  - Setup a watcher on the $route in your component
  ```vue.js
    watch: {
    $route() {
      let user = localStorage.getItem("user-info");
      this.showHeader = false;
      if (user) {
        this.showHeader = true;
      }
    },
  },
  ```