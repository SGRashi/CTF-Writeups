# Level 0x6 – My Grandma Makes the Best Cookies xD

**Category:** Web
**Vulnerability:** Broken Access Control – Client-Side Cookie Manipulation
**Difficulty:** Beginner

## 1. Challenge Overview

The challenge presents a webpage with the message:

> My grandma makes the best cookies xD

Below the meme, the page displays:

> Your user is not admin. P.S. We use cookies for verification.

This message hints that the website uses cookies to determine the user's access level.

## 2. Approach

I opened the browser's Developer Tools using `F12` and navigated to the **Console** tab.

Since the challenge explicitly mentioned cookies, I decided to inspect and manipulate the browser's cookies using JavaScript.

The `document.cookie` property allows JavaScript to read and modify cookies accessible to the current webpage.

## 3. Finding the Flag

I executed the following command in the browser console:

```javascript
document.cookie = "user=admin";
```

This sets a cookie named `user` with the value `admin`.

After setting the cookie, I refreshed the webpage.

The website now recognized the user as an administrator and displayed the hidden flag.

## 4. Vulnerability Explained

This is an example of **Broken Access Control** caused by trusting a client-controlled cookie for authorization.

Cookies are stored in the browser and can be modified by users. If an application relies directly on a cookie value such as `user=admin` to determine administrative privileges, a user can manipulate that value and potentially gain unauthorized access.

In this challenge, creating a user cookie with value admin revealed the flag.

## 5. Flag

```text
oswap{11bd801932d9a28940b631d74c4cd564}
```

## 6. Key Takeaways

- `document.cookie` can be used to inspect and manipulate cookies accessible to JavaScript.
- Browser cookies are user-controlled and should not be trusted for authorization.
- Authentication and authorization are different: identifying a user does not automatically determine what they are allowed to access.
- Access control must always be enforced on the server side.

