# 03 – CSS

CSS controls the appearance of HTML elements.

## Connect CSS to HTML

If not already connected, add this inside the `head` of your existing `index.html`:

```html
<link rel="stylesheet" href="css/style.css">
```

Replace the contents of `css/style.css` with:

```css
body {
    background-color: lightgray;
    font-family: Arial, sans-serif;
}

h1 {
    color: darkblue;
    font-size: 32px;
    text-align: center;
}

h2 {
    color: darkblue;
    font-size: 24px;
}

p {
    color: #333333;
    font-size: 16px;
}
```

In `h1 { color: darkblue; }`, `h1` is the selector, `color` is the property and `darkblue` is the value. Element selectors apply to every matching element.

## Margin, padding and border

Replace the existing `p` rule with:

```css
p {
    color: #333333;
    font-size: 16px;
    background-color: lightblue;
    margin: 20px;
    padding: 20px;
    border: 2px solid black;
}
```

Margin is space outside the border; padding is space between the content and border. Change each value independently and observe the difference.

## Image dimensions

Add:

```css
img {
    width: 200px;
    height: auto;
}
```

`height: auto` preserves the image proportions when the width changes.

## Inspect a webpage

Right-click a heading in your browser and choose **Inspect**. Find the HTML element and its CSS rules. Temporarily change its colour in developer tools, then refresh to restore the saved version.

## Try it yourself

Change the background colour, heading alignment, paragraph padding and image width. Predict each result before refreshing.

[Next: JavaScript variables](04-javascript-variables.md)
