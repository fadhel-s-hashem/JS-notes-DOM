# JS-notes-DOM

# Intro to the DOM (Document Object Model)

A practical reference guide covering core DOM selection, event handling, dynamic element creation, styling, and user interaction in JavaScript.

---

## 📚 DOM Concepts & Reference

---

### 1. Element Selection (Cached References)

#### `document.querySelector(selector)`
Selects the **first** element in the DOM that matches a specified CSS selector (tag name, class, or ID). Storing these in variables (caching) improves performance and keeps code clean.

```javascript
// Selecting by tag name
const btnEl = document.querySelector('button');

// Selecting by ID
const colorBtnEl = document.querySelector('#color-btn');
const containerEl = document.querySelector('#container');

// Selecting by input tag
const inputEl = document.querySelector('input');
```

---

### 2. Event Listeners & Event Objects

#### `addEventListener(eventType, callbackFunction)`
Attaches an event handler function to an element to listen for specific user interactions.

```javascript
// Click event
btnEl.addEventListener('click', function() {
    console.log('Button was clicked');
});

// Double click event
containerEl.addEventListener('dblclick', function(event) {
    // Logic runs on double click
});
```

#### `event.preventDefault()`
Prevents the browser's default behavior for an action (such as preventing a form submit button from reloading the page).

```javascript
btnEl.addEventListener('click', function(event) {
    event.preventDefault(); // Prevents page reload
});
```

#### Event Delegation & `event.target`
`event.target` refers to the exact element that triggered the event. This allows managing events on child elements dynamically created inside a parent container.

```javascript
// Remove the specific clicked element inside a container on double-click
containerEl.addEventListener('dblclick', function(event) {
    event.target.remove(); 
});
```

---

### 3. Creating & Manipulating Elements

#### `document.createElement(tagName)` & `append()`
Dynamically creates a new HTML element in memory and attaches it to an existing container in the DOM.

#### `element.textContent` & `input.value`
* **`textContent`**: Sets or retrieves the text inside an HTML element.
* **`value`**: Retrieves or clears the user input from `<input>` fields.

```javascript
btnEl.addEventListener('click', function(event) {
    event.preventDefault();

    // 1. Create a new <p> element
    const pEl = document.createElement('p');

    // 2. Set its text content to the current input value
    pEl.textContent = inputEl.value;

    // 3. Append the new paragraph inside the container
    containerEl.append(pEl);

    // 4. Clear/reset the input field after adding
    inputEl.value = '';
});
```

#### `element.remove()`
Removes an element directly from the DOM tree.

```javascript
// Removes the targeted element
event.target.remove();
```

---

### 4. Styling & CSS Classes

#### Dynamic Inline Styles (`element.style`)
Directly modifies inline CSS properties of an element via JavaScript.

```javascript
// Changing background color
colorBtnEl.style.backgroundColor = 'lightblue';

// Toggling back to default/original styling
if (colorBtnEl.style.backgroundColor === 'lightblue') {
    colorBtnEl.style.backgroundColor = '';
} else {
    colorBtnEl.style.backgroundColor = 'lightblue';
}

// Applying random array items to styling
const colors = ['lightblue', 'orange', 'gold', 'plum', 'blue'];
const randomIndex = Math.floor(Math.random() * colors.length);
colorBtnEl.style.backgroundColor = colors[randomIndex];
```

#### Modifying Classes (`element.classList`)
Adds, replaces, or toggles CSS classes on an element to trigger defined stylesheet rules.

```javascript
// Assign a class to a clicked target element
containerEl.addEventListener('click', function(event) {
    event.target.classList = 'done';
});
```
