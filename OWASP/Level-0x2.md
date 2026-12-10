# Level 0x2 – Hardcoded Secrets

**Category:** Web
**Vulnerability:** Information Disclosure – Hardcoded Secret in Client-Side JavaScript
**Difficulty:** Beginner

## 1. Challenge Overview

The challenge presents a webpage containing a section titled "Decoded secrets" and a meme with the text:

> DON'T TEST IN PROD. I DEV IN PROD.

The objective is to find the hidden flag.

## 2. Approach

I opened the browser's Developer Tools using `F12` and navigated to the **Sources** tab.

The Sources tab displays the resources loaded by the webpage, including HTML, JavaScript, CSS, and images.

While inspecting the available files, I found a JavaScript file named `s3cr3t.js`.

## 3. Finding the Flag

On opening `s3cr3t.js`, I found the flag stored directly in a JavaScript variable:

```javascript
let flag = 'oswap{fda9a57b6973db6ef8d488d09a4d13af}';
```

The flag was exposed in the client-side JavaScript code, making it accessible to anyone who inspected the file through Developer Tools.

## 4. Vulnerability Explained

This is an example of **Information Disclosure** caused by exposing a hardcoded secret in client-side JavaScript.

JavaScript files required by a webpage are sent to the user's browser so that they can be executed. Consequently, users can inspect their contents using browser Developer Tools.

Any sensitive information placed directly in these files is therefore exposed to users.

## 5. Flag

`oswap{fda9a57b6973db6ef8d488d09a4d13af}`

## 6. Key Takeaways

- The Sources tab allows us to inspect resources loaded by a webpage.
- Client-side JavaScript is visible to users and cannot be used to securely store secrets.
- Sensitive information, such as passwords, private API keys, and credentials, should never be hardcoded into frontend code.
- Sensitive operations and secret values should be handled on the server side.
