https://github.com/oanstein/VueJS-Complete-Guide-Code/tree/master/14_animations_and_transitions/animations

***

#### Example: Animation with Animate.css
Note, install: https://yarnpkg.com/en/package/animate.css

[/animations/src/App.vue#L38](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/14_animations_and_transitions/animations/src/App.vue#L38)
```Html
<transition enter-active-class="animated bounce"
            leave-active-class="animated shake">
  <div class="notification is-danger"
       v-if="show">
    This will bounce if "show"
  </div>
</transition>
```