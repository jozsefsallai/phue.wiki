## Table of Contents

1. [How do you pronounce Phue?](#wiki-how-do-you-pronounce-phue)
2. [Can I use this on a shared hosting?](#wiki-can-i-use-this-on-a-shared-hosting)
3. [How can I use Vue plugins in my application?](#wiki-how-can-i-use-vue-plugins-in-my-application)
4. [What is Vuex?](#wiki-what-is-vuex)
5. [Can I replace Vue with React?](#wiki-can-i-replace-vue-with-react)

### How do you pronounce Phue?

Vue (view) with an F :)

### Can I use this on a shared hosting?

One of the reasons Phue was made is to give people with shared hosting an idea on how Vue works, while using the technologies they're used to. Thus, giving them inspiration to build modern apps and try other technologies as well to improve.

Unlike Node*, you can use Phue in a shared hosting environment. Just make sure to build the frontend using `yarn build` or `yarn build:windows` locally and upload the public folder via FTP.

Since you're going to push this to production, you need to make sure to set the appropriate `NODE_ENV`.

On *nix systems:
```
NODE_ENV=production yarn build
```

On Windows:
```
set NODE_ENV=production
yarn build
```

<small>* I know there are workarounds for making Node.js run on shared hosts, but I think it's an overkill.</small>

### How can I use Vue plugins in my application?

Well, first you need to add the module:

```
yarn add name-of-the-module
```

Then, based on the plugin you've selected, you need to import it in `./ui/src/buildVM.js` and maybe even tell Vue to use it:

```js
// Example of my Vue plugin - vue-kofi

import VueKofi from 'vue-kofi';

// ...

Vue.use(VueKofi);
```

### What is Vuex?

Vuex is a state management library that is mostly responsible for storing and serving the data retrieved from the PHP API. 

You can learn more about Vuex here: https://vuex.vuejs.org/ 

### Can I replace Vue with React?

Sure, if you're more experienced with other reactive frameworks (React, Angular, Aurelia, etc.), you can easily transform Phue into a React SPA. The process should be similar :)
