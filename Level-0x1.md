# Level 0x1 – No right click for you

**Category:** Web  
**Difficulty:** Beginner

## 1. Challenge Overview

The challenge presents a webpage with the message:

> No right click for you. You thought it was going to be this easy?

The website attempts to restrict the user from accessing the context menu through right-clicking.

## 2. Approach

Since right-clicking was restricted, I decided to inspect the webpage using the browser's Developer Tools.

I pressed `F12` to open Developer Tools and navigated to the **Elements** tab to inspect the HTML structure of the webpage.

I found the following JavaScript responsible for disabling the right-click context menu:

```javascript
window.addEventListener('contextmenu', function (e) {
    e.preventDefault();
}, false);
```

The `contextmenu` event is triggered when the user attempts to open the context menu. Calling `preventDefault()` prevents the browser's default context menu from appearing.

## 3. Finding the Flag

While inspecting the HTML in the Elements tab, I noticed that the flag was present inside an HTML comment near the end of the document:

```html
<!-- oswap{193b4f6a1cbd2867104cf771ea7e234c} -->
```

Interestingly, I could not find this comment using `Ctrl + U` (View Page Source).

This is because the two browser features display different representations of a webpage:

- **View Page Source (`Ctrl + U`):** Displays the original HTML response received from the server.
- **Elements (Developer Tools):** Displays the live DOM (Document Object Model), which represents the webpage as currently loaded in the browser.

Since the comment was present in the live DOM but absent from the original source I inspected, it suggests that the DOM was modified after the initial HTML was received.

## 4. Flag

`oswap{193b4f6a1cbd2867104cf771ea7e234c}`

## 5. Key Takeaways

- Disabling right-click does not prevent users from inspecting a webpage.
- Developer Tools allow inspection of the live DOM.
- HTML comments are accessible through browser Developer Tools.
- Sensitive information, such as flags, passwords, or secrets, should never be exposed in client-side source code.
