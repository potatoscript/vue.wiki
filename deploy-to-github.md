1. create a file `deploy.sh` at the root
```sh
#!/usr/bin/env sh

set -e

npm run build

cd dist

git init
git add -A
git commit -m "New Deplyment"
git push -f git@github.com:potatoscript/arentinc-production.git master:gh-pages

cd -
```
2. setting at `vue.config.js`
```js
const { defineConfig } = require('@vue/cli-service')
module.exports = defineConfig({
  transpileDependencies: true,
  publicPath : '/arentinc-production/'
})
```
3. setting at `package.json`
```json
"scripts": {
    "serve": "vue-cli-service serve",
    "build": "vue-cli-service build",
    "lint": "vue-cli-service lint",
    "deploy": "sh deploy.sh"
  },
```
4. at gitbash type `chmod +x deploy.sh`
5. next generate ssh-keygen by typing  `ssh-keygen -t ed25519 -C "email account"`
6. next type `cat` follow by the key location and the key file 
   `cat /home/limks/.ssh/id_ed25519.pub`
7. copy the key and paste it to your github account > profile > settings > SSH and GPG keys > New SSH key
8. type `npm run deploy` 
  



