https://github.com/oanstein/VueJS-Complete-Guide-Code/tree/master/16_routing/routes

***

```Javascript
import Vue from 'vue'
import VueRouter from 'vue-router' // Import router
import App from './App.vue'
import { routes } from './routes'

Vue.use(VueRouter);  // Set up router

const router = new VueRouter({
  routes,
  mode: 'history',
  scrollBehavior (to, from, savedPosition) {
    if (savedPosition) {
      return savedPosition;
    }
    if (to.hash) {
      return { selector: to.hash };
    }
    return {x: 0, y: 0};
  }
});

router.beforeEach((to, from, next) => {
  console.log('global beforeEach');
  next();
});

new Vue({
  el: '#app',
  router,
  render: h => h(App)
})
```

***

[/routes/src/routes.js](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/16_routing/routes/src/routes.js)

```Javascript
import Home from './components/Home.vue';
import Header from './components/Header.vue';

const User = resolve => {
  require.ensure(['./components/user/User.vue'], () => {
    resolve(require('./components/user/User.vue'));
  }, 'user');
}
const UserStart = resolve => {
  require.ensure(['./components/user/UserStart.vue'], () => {
    resolve(require('./components/user/UserStart.vue'));
  }, 'user');
}
const UserEdit = resolve => {
  require.ensure(['./components/user/UserEdit.vue'], () => {
    resolve(require('./components/user/UserEdit.vue'));
  }, 'user');
}
const UserDetail = resolve => {
  require.ensure(['./components/user/UserDetail.vue'], () => {
    resolve(require('./components/user/UserDetail.vue'));
  }, 'user');
}

export const routes = [
  { path: '', name: 'home', components: {
    default: Home,
    'header-top': Header
  } },

  { path: '/user', components: {
      default: User,
      'header-bottom': Header
    }, children: [
    { path: '', component: UserStart },
    { path: ':id', component: UserDetail, beforeEnter: (to, from, next) => {
      console.log('inside route setup');
      next();
    } },
    { path: ':id/edit', component: UserEdit, name: 'userEdit' },
  ] },

  { path: '/redirect-me', redirect: { name: 'home' } },

  { path: '*', redirect: '/'}
];
```