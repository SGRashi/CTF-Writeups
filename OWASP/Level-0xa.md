# Level 0xa – Is this even possible?

**Category:** Web
**Vulnerability:** PHP Type Juggling – MD5 Magic Hash Authentication Bypass
**Difficulty:** Beginner

## Overview

The challenge presents a password-protected page with the message:

> You can't send the password directly. But, if you don't send the password, md5 won't match. Paradoxical xD

The page also provides a View Source option, which reveals the PHP authentication logic.

## Approach

1. Open the Level 0xa challenge.
2. Notice the password input field and the View Source option.
3. Inspect the PHP source code to understand how the password is verified.
4. Identify the use of strict comparison (`===`) and loose comparison (`==`) in the authentication logic.

The important part of the PHP code is:

```php
$password = "cyberlabs_9Wu4RUuK=))ZuH<fdT;*";

if ($input === $password) {
    echo("Lmao! n00b");
}
else {
    if (md5($input) == md5($password)) {
        echo($flag);
    }
}
```

The application first checks whether the submitted password is exactly equal to the original password. If it isn't, it compares their MD5 hashes using loose equality (`==`).

## Finding the Flag

This challenge can be solved using a PHP vulnerability called **Type Juggling**, specifically an MD5 Magic Hash attack.

First, calculate the MD5 hash of the original password:

```text
0e398304031950107563811107152234
```

Notice that the hash starts with `0e` followed entirely by digits.

PHP may interpret such strings as scientific notation when using loose comparison (`==`). Consequently, the hash is treated as a numeric zero.

We need a different input whose MD5 hash also starts with `0e` followed entirely by digits.

One such known Magic Hash is:

**Password:**

```text
QNKCDZO
```

Its MD5 hash is:

```text
0e830400451993494058024219903391
```

Since both hashes are interpreted as numeric zero during PHP's loose comparison, the condition evaluates to TRUE.

Enter `QNKCDZO` in the password field and submit it.

## Vulnerability Explanation

**Vulnerability:** PHP Type Juggling
**Technique:** MD5 Magic Hash / Loose Comparison Bypass
**CWE:** CWE-704 (Incorrect Type Conversion or Cast)

PHP supports both strict (`===`) and loose (`==`) comparisons.

- `===` checks both value and type.
- `==` performs type conversion when comparing values.

When two MD5 hashes follow the `0e` followed by digits pattern, PHP can interpret both as zero during loose comparison.

This allows an attacker to bypass the password verification without knowing the original password.

## Flag

```text
[Insert the retrieved flag here]
```

## Key Takeaways

- PHP has two commonly used comparison operators: `==` and `===`.
- Loose comparison can introduce unexpected type-conversion behaviour.
- MD5 Magic Hashes exploit this behaviour using specially crafted hash values.
- MD5 should not be used for secure password storage.
