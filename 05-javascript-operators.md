# 05 – JavaScript: operators

Replace the previous contents of `js/app.js` with the following code and run it using Node.js.

```javascript
console.log(10 + 3);  // Addition
console.log(10 - 3);  // Subtraction
console.log(10 * 3);  // Multiplication
console.log(10 / 2);  // Division
console.log(10 % 3);  // Remainder
console.log(10 ** 2); // Exponentiation
```

Expected output:

```text
13
7
30
5
1
100
```

## Combining operators

Replace the code with:

```javascript
console.log(10 + 5 * 2);
console.log((10 + 5) * 2);
```

Expected output: `20` and `30`. Multiplication happens before addition unless parentheses change the order.

## Using variables

Replace the code with:

```javascript
const google = 1500;
const facebook = 800;
const instagram = 600;
const totalVisitors = google + facebook + instagram;

console.log(totalVisitors);
```

Expected output: `2900`.

## Try it yourself

Change the visitor counts and predict the result. Add another traffic source and include it in the total.

[Next: Campaign calculations](06-javascript-calculations.md)
