# Tailwind CSS
[Official documentation](https://tailwindcss.com/docs/installation)

## How it works
Tailwind does not generate CSS files in this project. It will read the "content:[]" in tailwind.config.js and list all the "className" or "class" found in the content files. When someone connects to a page in the app, tailwind generates the styles from this cached list.

## ⚠️ Special cases
### Class in a variable
If you use a variable to define your class, as in the example below, tailwind won't be able to determine which class to add to the list to be cached. 
```js
 <section className={`main-layout-section border-${color}-400 overflow-auto w-full`}>
```
To fix this, there's a "safelist" array in module.exports of the file tailwind.config.js. Adding a class to this array ensures that the style will be cached.