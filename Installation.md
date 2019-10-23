## Installation
### Import CSS file
```html
<link rel="stylesheet" href="css/index.css">
```
#### CDN
You can also use CDN:
```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/akeyboard@version/css/index.css">
```

### Import JS file
```html
<script src="index.js"></script>
```

#### CDN
You can also use CDN:
```html
<script src="https://cdn.jsdelivr.net/npm/akeyboard@version/index.js"></script>
```

### NPM
We recommended use NPM installation for large projects:
```shell
$ npm i akeyboard
```

### Webpack
If you use Webpack to build large applications, A-Keyboard also gives you a unique way to build. And this method is more flexible and easy to use than the original method.

```javascript
// When building a large application with webpack, you can use the require function to import the target file.
// Requiring a normal keyboard
const keyboard = require('./akeyboard/src/keyboard.js');

// Requiring a number keyboard
const numberKeyboard = require('./akeyboard/src/keyboard.number.js');

// Requiring a mobile keyboard
const mobileKeyboard = require('./akeyboard/src/keyboard.mobile.js');
```