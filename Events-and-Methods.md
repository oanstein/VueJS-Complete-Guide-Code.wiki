https://github.com/oanstein/VueJS-Complete-Guide-Code/tree/master/01_dom_interaction/01_events_and_methods

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
</head>
<body>

  <div id="app">
    <input type="text" v-on:input="writeTitle">
    <button v-on:click="changeTitle">Change title</button>
    <p>{{ title }}</p>
    <p>{{ sayHello() }}</p>
  </div>

  <script src="https://unpkg.com/vue"></script>
  <script src="main.js"></script>
</body>
</html>
```

```javascript
new Vue({
  el: '#app',
  data: {
    title: 'hello world!'
  },
  methods: {
    changeTitle() {
      this.title = 'Changed title';
    },
    writeTitle(event){
      this.title = event.target.value;
    },
    sayHello: function(){
      return 'Hello!';
    }
  }
});
```