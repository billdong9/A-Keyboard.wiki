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

### About Vue
When you install an A-Keyboard version bigger than 1.0.0-beta.3, you can import the indexVue.js file for A-Keyboard for vue by:

** (The way to install CSS files in Vue is exactly the same as in the previous tutorial, only the way to install JS files is slightly different)**

#### Importing JS files
```html
<script src="indexVue.js"></script>
```

##### CDN
You can also use CDN:
```html
<script src="https://cdn.jsdelivr.net/npm/akeyboard@version/indexVue.js"></script>
```