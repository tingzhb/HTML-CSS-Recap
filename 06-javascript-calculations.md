# 06 – JavaScript: campaign calculations

Digital analysts can use JavaScript to calculate marketing metrics. Run each example separately by replacing the contents of `js/app.js` before running it.

## Conversion rate

```javascript
const visitors = 1500;
const conversions = 75;
const conversionRate = conversions / visitors * 100;

console.log("Conversion rate: " + conversionRate + "%");
```

Expected output: `Conversion rate: 5%`.

Here `+` also joins text and values together.

## Campaign performance

```javascript
const budget = 5000;
const clicks = 2500;
const conversions = 100;
const revenue = 15000;

const cpc = budget / clicks;
const cpa = budget / conversions;
const roas = revenue / budget;
const difference = revenue - budget;

console.log("CPC: " + cpc + " kr");
console.log("CPA: " + cpa + " kr");
console.log("ROAS: " + roas + "x");
console.log("Revenue minus ad spend: " + difference + " kr");
```

Expected output:

```text
CPC: 2 kr
CPA: 50 kr
ROAS: 3x
Revenue minus ad spend: 10000 kr
```

CPC is cost per click, CPA is cost per acquisition (assuming each conversion is an acquisition), and ROAS is return on ad spend. Revenue minus ad spend is not necessarily profit, because other costs are not included.

## Try it yourself

Double the budget and predict which results change before running the code. Then restore the budget and double the revenue instead.

[Next: Independent exercises](07-exercises.md)
