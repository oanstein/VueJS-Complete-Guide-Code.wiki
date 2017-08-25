#### Example: Disable button by default unless isInteger

https://github.com/oanstein/VueJS-Complete-Guide-Code/blob/master/18_final_project/the_stock_trader_app/src/components/stocks/Stock.vue#L20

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
