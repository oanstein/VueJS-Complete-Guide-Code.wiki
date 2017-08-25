#### Example: Disable button by default unless isInteger

[/src/components/stocks/Stock.vue#L20](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/18_final_project/the_stock_trader_app/src/components/stocks/Stock.vue#L20)

```Vue
<div class="pull-right">
    <button
            class="btn btn-success"
            @click="buyStock"
            :disabled="insufficientFunds || quantity <= 0 || !Number.isInteger(quantity)"
    >{{ insufficientFunds ? 'Insufficient Funds' : 'Buy' }}
    </button>
</div>
```

***

#### Example: Vuex, state management and Store.js

[/src/store/store.js](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/18_final_project/the_stock_trader_app/src/store/store.js)

```Javascript
import Vue from 'vue';
import Vuex from 'vuex';

import stocks from './modules/stocks';
import portfolio from './modules/portfolio';

import * as actions from './actions';

Vue.use(Vuex);

export default new Vuex.Store({
    actions,
    modules: {
        stocks,
        portfolio
    }
});
```
**NOTE concerning Namespacing** ([/src/store/modules/stocks.js](https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/18_final_project/the_stock_trader_app/src/store/modules/stocks.js)) –
If you're using Vuex version 2.1 or higher, you may use its auto-namespacing feature to avoid having to set up all the namespaces manually. You may learn more about it here: https://github.com/vuejs/vuex/releases/tag/v2.1.0

***