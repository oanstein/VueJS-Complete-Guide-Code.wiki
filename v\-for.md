https://github.com/oanstein/VueJS-Complete-Guide-Code/tree/master/02_conditionals_and_lists/02_v_for

Vue.js documentation: https://vuejs.org/v2/guide/list.html
***

#### Example: v-for

```Vue
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Document</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <div id="app">

    <!--
      It is recommended to provide a :key with v-for whenever possible, unless the iterated DOM content is simple, 
      or you are intentionally relying on the default behavior for performance gains.
    //-->
    <ul>
      <li v-for="(ingredient, i) in ingredients" :key="ingredient">{{ ingredient }} ({{ i }})</li>
    </ul>
    <button @click="ingredients.push('spices')">Add new</button>
    
    <hr>
    
    <!-- value, key, index -->
    <ul>
      <li v-for="person in persons">
        <div v-for="(value, key, index) in person">{{ key }}: {{ value }} ({{index}})</div>
      </li>
    </ul>
    <span v-for="n in 10">{{ n }}</span>
    
    <hr>
    
    <!-- ingredient, index -->
    <template v-for="(ingredient, index) in ingredients">
      <h1>{{ ingredient }}</h1>
      <p>{{ index }}</p>
    </template>
  </div>

  <script src="https://unpkg.com/vue"></script>
  <script>
    new Vue({
      el: '#app',
      
      data: {
        ingredients: ['meat', 'fruit', 'cookies'],
        persons: [
          {name: 'Max', age: 27, color: 'red'},
          {name: 'Anna', age: 'unknown', color: 'blue'}
        ]
      }
    });
  </script>
</body>
</html>
```