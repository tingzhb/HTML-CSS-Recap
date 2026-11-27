# 04 – JavaScript: variables and constants

JavaScript lets us work with values and perform calculations. For now, we run JavaScript separately from HTML using Node.js.

Open `js/app.js`. Replace its contents with:

```javascript
const campaignName = "November Campaign";
const budget = 5000;
let visitors = 1500;

console.log(campaignName);
console.log(budget);
console.log(visitors);

visitors = visitors + 200;
console.log(visitors);
```

Right-click `app.js` and select **Run**.

Expected output:

```text
November Campaign
5000
1500
1700
```

Use `const` when the variable should not be reassigned and `let` when its value needs to change. Text in quotes is a string; numbers do not need quotes. `console.log()` prints a value to the console.

## Try it yourself

Change the initial number of visitors and the amount added. Predict the output. Then temporarily replace `let visitors` with `const visitors` and run the code. Why does the reassignment fail? Restore `let` afterwards.

[Next: Operators](05-javascript-operators.md)
