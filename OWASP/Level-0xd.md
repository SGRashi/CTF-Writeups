# OWASP Level 0xd – Insecure Direct Object Reference (IDOR)

**Category:** Web
**Vulnerability:** Insecure Direct Object Reference (IDOR) – Broken Access Control
**CWE:** CWE-639 – Authorization Bypass Through User-Controlled Key
**Difficulty:** Beginner

## 1. Overview

The challenge introduced Peter, who had supposedly left his credentials somewhere.

After inspecting the page source, I found a comment containing Peter's credentials:

```html
<!-- peter:1'm_s0m3th1ng_0f_a_sc13nt1st_mys3lf -->
```

Using these credentials led me to a page that provided a URL for accessing user notes:

```text
http://51.20.129.205:5013/user.php?usernote=peter
```

## 2. Approach

I noticed that the URL contained a GET parameter named `usernote`, whose value was `peter`.

This suggested that the application was using the username supplied in the URL to determine which user's note to display.

I first accessed Peter's note. The application displayed a webpage about Quentin, so I tried that in the parameter.

```text
http://51.20.129.205:5013/user.php?usernote=quentin
```

This indicated that changing the username in the URL allowed me to access different users' notes.

## 3. Exploiting the IDOR

After, Quentin I got the webpage mentioning tony stark so tried changing the parameter to tony.

```text
http://51.20.129.205:5013/user.php?usernote=tony
```

The application returned another webpage:

```text
Welcome Back

Note for tony:

I am Iron Man, and ILY 3000.
Here's your flag: oswap{7ba46e7382cee162f86f396ddaf69fc0}
```

This confirmed that I could retrieve another user's note simply by modifying the username in the URL.

The sequence was:

1. `usernote=peter` → Quentin webpage
2. `usernote=quentin` → Tony webpage
3. `usernote=tony` → Tony's note containing the flag.

## 4. Vulnerability Explanation

The application trusted the user-controlled `usernote` parameter to identify which note to retrieve.

However, it failed to properly verify whether the requester was authorized to access that user's note.

As a result, changing the parameter from `peter` to `quentin` and then `tony` allowed unauthorized access to other users' private information.

This vulnerability is known as **Insecure Direct Object Reference (IDOR)**, a type of Broken Access Control.

## 5. Flag

```text
oswap{7ba46e7382cee162f86f396ddaf69fc0}
```

## 6. Key Takeaways

- Never trust user-controlled identifiers for authorization.
- GET parameters can expose object references that attackers may manipulate.
- Every request to access a private resource must undergo server-side authorization checks.
- Hiding or guessing an identifier is not a substitute for access control.
