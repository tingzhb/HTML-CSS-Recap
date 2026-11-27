# 02 – HTML

HTML describes the content and structure of a webpage.

## Document structure

Replace the contents of `index.html` with:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Campaign Report</title>
</head>
<body>
    <h1>Campaign Report</h1>
    <p>Our campaign results for November.</p>
</body>
</html>
```

The `head` contains information about the page, while the `body` contains visible content. The title appears in the browser tab. Most elements have opening and closing tags.

## Headings and text

Replace the contents inside `body` with:

```html
<h1>Campaign Report</h1>
<h2>Campaign overview</h2>
<p>Our campaign generated 2500 clicks.</p>
<h2>Results</h2>
<p>Advertising spend: 5000 kr</p>
<p>Conversions: 100</p>
<p>Total revenue: <strong>15000 kr</strong></p>
<p>These results are <em>preliminary</em>.</p>
```

`h1` is the main heading, `h2` is a subheading, `p` is a paragraph, `strong` marks important text and `em` marks emphasis.

## Links and attributes

Add this inside `body`:

```html
<a href="https://analytics.google.com" target="_blank">Google Analytics</a>
```

`href` defines the destination and `target="_blank"` opens a new tab or window.

## Images

Place an image of your choice in the `img` folder and rename it `campaign.jpg` if it is a JPEG (otherwise use its actual filename and extension). Add this inside `body`:

```html
<img src="img/campaign.jpg" alt="Campaign illustration" width="300">
```

`src` is the image path, `alt` describes the image and `width` controls its displayed width in pixels. An image element does not have a closing tag.

## Try it yourself

Change the browser tab title, add a paragraph, and change the link destination. Save and inspect the result in your browser.

[Next: CSS](03-css.md)
