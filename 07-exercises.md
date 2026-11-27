# 07 – Independent exercises

Create a new HTML5 Boilerplate project in WebStorm named `campaign-exercise`. Use the previous lesson files as reference.

## Exercise 1 – HTML and CSS

Create a simple campaign report in `index.html`.

- Set the browser tab title to Campaign Report.
- Add a main heading and two subheadings.
- Add paragraphs describing a campaign and its results using the data below.
- Make an important number bold and add a link to Google Analytics.
- Add an image of your choice if you have one available.
- Connect `css/style.css` and change the background colour, font, heading colour and paragraph spacing.

Open the report in a browser and check that your changes are visible.

## Exercise 2 – JavaScript

Open `js/app.js`. Remove or comment out its script reference in `index.html` if present. Start with:

```javascript
const budget = 8000;
const impressions = 100000;
const clicks = 4000;
const conversions = 200;
const revenue = 32000;
```

Calculate each metric, store the result in a variable and print it using `console.log()`.

- Click-through rate (CTR): clicks / impressions × 100
- Conversion rate: conversions / clicks × 100
- Cost per click (CPC): budget / clicks
- Cost per acquisition (CPA): budget / conversions
- Return on ad spend (ROAS): revenue / budget
- Revenue minus ad spend: revenue − budget

Use JavaScript operators such as `*` for multiplication. Include meaningful labels and units in the console output. Run `app.js` using Node.js, not the browser.

## Bonus challenge

Change the budget to 10000 kr without changing any other values. Predict which results will change and which will stay the same before running your code again.

## Finish

Check that your HTML and CSS work in the browser and your JavaScript runs independently in WebStorm. You do not need to connect your JavaScript calculations to the webpage.

[Back to overview](README.md)
