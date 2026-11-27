# 01 – Project setup

## Create a project

1. Open WebStorm and select **New Project**.
2. Select **HTML5 Boilerplate** and name the project `recap-project`.
3. Locate `index.html`, `css/style.css` and `js/app.js`. If your template uses different filenames, use those or create the files yourself.

The relevant structure is:

```text
recap-project/
    index.html
    css/
        style.css
    js/
        app.js
    img/
```

Other boilerplate files can remain untouched.

## Check Node.js

Open the WebStorm terminal and run:

```bash
node -v
npm -v
```

If Node.js is missing, install the LTS version from [nodejs.org](https://nodejs.org/en/download) and restart WebStorm. In WebStorm settings, search for **JavaScript Runtime** (or **Node.js**, depending on version) and select the installed Node.js runtime. To reuse this setting for new projects, look under **File → New Projects Setup → Settings for New Projects**.

## Run your files

- HTML: open `index.html` in a browser using WebStorm's browser preview or open-in-browser action.
- CSS: save the file and refresh the browser if necessary.
- JavaScript: right-click `js/app.js` and select **Run**, or use `node js/app.js` in the terminal from the project root.

For this lesson, remove or comment out the script tag referencing `js/app.js` in `index.html` if one exists. We will run JavaScript independently with Node.js.

[Next: HTML](02-html.md)
