## Other Resources
* [How To Migrate to Vuex's New Module Namespacing (https://metricloop.com/blog)](https://metricloop.com/blog/how-to-migrate-to-vuexs-new-module-namespacing)

<br>
<br>

## Why Vuex for State Management
Images Source: https://www.udemy.com/vuejs-2-the-complete-guide/learn/v4/t/lecture/5976746
***

#### Issue 1
![state_management_parent_child](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/VueImages/state_management_parent_child.png?raw=true)

***

#### Issue 2
![state_management_event_bus](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/VueImages/state_management_event_bus.png?raw=true)

***

#### Solution 
![state_management_central_state](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/VueImages/state_management_central_state.png?raw=true)

***

<br>
<br>

## Getters
![state_mamagement_getters](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/VueImages/state_mamagement_getters.png?raw=true)

<br>
<br>

## Mutations ("Setters")
Changes the state. Mutations are committed, which will update the state (and all components)

> Note: Mutations have to run synchronously!

![state_mamagement_mutations](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/VueImages/state_mamagement_mutations.png?raw=true)

<br>
<br>

## Actions
> For synchronous tasks

![state_mamagement_actions](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/VueImages/state_mamagement_actions.png?raw=true)