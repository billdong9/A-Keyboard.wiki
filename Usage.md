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
