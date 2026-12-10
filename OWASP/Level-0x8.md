# Level 0x8 – PHP is the best programming language

**Category:** Web
**Vulnerability:** Sensitive Information Disclosure – Source Code Exposure
**Difficulty:** Beginner

## Overview

The challenge presents a password-protected page with the message:

> PHP is the best programming language. Getting to the next level is easy. Just give me the password.

There is also a **View Source** option that reveals the PHP code responsible for password verification.

## Approach

1. Open the Level 0x8 challenge.
2. Notice the password input field and the View Source option.
3. Inspect the PHP source code to understand how the submitted password is verified.
4. Identify the transformations applied to the password before comparison.

The important part of the source code is:

```php
$to_check = "62444e6d58327777614639304d476466646d64665a585a306457636849513d3d";

$converted = bin2hex(base64_encode(str_rot13($password)));

if(strcmp($to_check, $converted)==0){
    echo $flag;
}
```

## Finding the Flag

The application transforms the password using three operations:

1. `str_rot13()` – applies ROT13 substitution.
2. `base64_encode()` – encodes the resulting string into Base64.
3. `bin2hex()` – converts the Base64 output into hexadecimal.

Since these transformations are reversible, we can work backwards.

**Step 1: Hexadecimal decoding**

Original value:

```text
62444e6d58327777614639304d476466646d64665a585a306457636849513d3d
```

Decode it from hexadecimal:

```text
bDNmX2wwaF90MGdfdmdfZXZ0dWchIQ==
```

**Step 2: Base64 decoding**

Decode the Base64 string:

```text
l3f_l0h_t0g_vg_evtug!!
```

**Step 3: Reverse ROT13**

Applying ROT13 again gives us the original password:

```text
y3s_y0u_g0t_it_right!!
```

We can perform all three operations directly from the terminal:

```bash
echo -n "62444e6d58327777614639304d476466646d64665a585a306457636849513d3d" | xxd -r -p | base64 -d | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

Enter the recovered password into the password field and submit it.

The server returns the flag:

```text
oswap{46e9c3154393f4be5d83110884df44a7}
```

## Vulnerability Explanation

**Vulnerability:** Sensitive Information Disclosure – Source Code Exposure

The application exposes its PHP source code, revealing the complete password verification mechanism and the encoded value against which the password is compared.

The transformations used are encoding and simple substitution, not secure encryption. Since all three operations are reversible, anyone with access to the source code can recover the password without brute-forcing it.

## Flag

```text
oswap{46e9c3154393f4be5d83110884df44a7}
```

## Key Takeaways

- Source code can reveal important details about an application's internal logic.
- Reversing a sequence of transformations requires applying their inverse operations in reverse order.
- Password verification should use secure password-hashing functions rather than reversible encoding techniques.
