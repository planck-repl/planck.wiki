Paredit's JavaScript is generated from NPM using WebPack according to https://clojurescript.org/guides/webpack

This page describes the file setup used.

`webpack.config.js`:

```javascript
module.exports = {
  entry: './src/js/index.js',
  output: {
    filename: 'paredit_bundle.js'
  }
}
```

`yarn add paredit.js`

`src/js/index.js`:

```javascript
import paredit from 'paredit.js';
window.paredit = paredit;
```