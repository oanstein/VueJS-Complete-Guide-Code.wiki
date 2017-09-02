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

***

#### Example: v-for with binding

https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/72e0eccad9b0698b82a027572f24e5dcda6811d9/18_final_project/the_stock_trader_app/src/components/portfolio/Portfolio.vue

```Vue
<template>
    <div>
       <!-- 
         With ":stock" the item is accessible in the component.
         Note: In 2.2.0+, when using v-for with a component, a key is now required.
       //-->
        <app-stock v-for="stock in stocks" :stock="stock" key="stock.id"></app-stock>
    </div>
</template>

<script>
    import {mapGetters} from 'vuex';
    import Stock from './Stock.vue';
    export default {
        computed: {
            ...mapGetters({
                stocks: 'stockPortfolio'
            })
        },
        components: {
            appStock: Stock
        }
    }
</script>
```