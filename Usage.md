## Usage
**If you have any question with the usage, please check the html file in the *test* folder for useful examples.**

### Rendering keyboard
After importing JS and CSS files, you can render the virtual keyboard in the following way. We provide 2 virtual keyboards: **Normal keyboard**, **Digital keyboard** and **Mobile keyboard**.
```javascript
// Rendering a normal keyboard
const keyboard = new aKeyboard.keyboard({
    el: '#main', // Element selector
    style: { // Custom style
        margin: 'auto'
    },
    fixedBottomCenter: true // Automatically fix the keyboard to the bottom and set width to 100%
})

// Rendering a number keyboard
const keyboard = new aKeyboard.numberKeyboard({
    el: '#main'
})

// Rendering a mobile keyboard
const keyboard = new aKeyboard.mobileKeyboard({
    el: '#main'
})
```

the `el` of the rendering keyboard must be entered, and the `style` and `fixedBottomCenter` attributes are optional on both keyboards.

### Event function
The `keyboard` class provides 2 functions, `inputOn` and `onclick`:

```javascript
// Used to set the target element of the input. After setting, the user can click on the key on the keyboard to input the content in the target element.
keyboard.inputOn(Target element selector, Target element input type (value、innerHTML、innerText));

// Used to set button click events (which will override the default event) [Set key name to *, all keys will be selected]
keyboard.onclick(Key name, Event function);
```

### About Vue
We provide a vue-based virtual keyboard in the official v1.0.0 release. You can use it after installing vue and indexVue.js in the following ways:

**HTML:**
```html
<!-- Rendering a normal keyboard -->
<!-- using v-bind(:) to convert a string to boolean  -->
<!-- using :style to set CSS style -->
<a-keyboard :fixed-bottom-center="fixedBottomCenter" :style="styleObject" :input-on="inputOnObject" :onclick="onclickObject"></a-keyboard>

<!-- Rendering a number keyboard is the same as rendering a normal keyboard with the same HTML code. The only difference is the JS code. -->
```

**JavaScript：**
```javascript
// Rendering a normal keyboard
const keyboard = new Vue({
    el: '#main',
    components: {
        'a-keyboard': aKeyboardVue.keyboard
    },
    data: {
        fixedBottomCenter: false,
        styleObject: {},
        inputOnObject: {
            inputEl: '#input',
            inputType: 'value'
        },
        onclickObject: {
            Enter: function() {
                alert('oh! 这是自定义事件！它覆盖了原始的回车事件。This is a custom event! It override the original enter event.');
            },
            // '*': function() {
            //     alert('oh! 这是自定义事件，它覆盖了所有的键。This is a custom event that covers all the keys.')
            // }
        }
    }
})

// Rendering a number keyboard
const keyboard = new Vue({
    el: '#main',
    components: {
        'a-keyboard': aKeyboardVue.numberKeyboard
    },
    data: {
        fixedBottomCenter: true,
        inputOnObject: {
            inputEl: '#input',
            inputType: 'value'
        },
        onclickObject: {
            Enter: function() {
                alert('oh! 这是自定义事件！它覆盖了原始的回车事件。This is a custom event! It override the original enter event.');
            },
            // '*': function() {
            //     alert('oh! 这是自定义事件，它覆盖了所有的键。This is a custom event that covers all the keys.')
            // }
        }
    }
})
```