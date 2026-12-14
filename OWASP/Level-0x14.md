# OWASP Level 0x14 – What Do You Eat With Tea?

**Category:** Web
**Vulnerability:** Cookie Manipulation – Weak XOR Encryption
**CWE:** CWE-327 – Use of a Broken or Risky Cryptographic Algorithm
**Difficulty:** Beginner

## 1. Overview

This challenge involved a cookie named `getFlag`.

The application stored information in this cookie using XOR encryption followed by Base64 encoding.

The objective was to manipulate the cookie so that the application would recognize the correct flag value.

## 2. Inspecting the Source Code

The important part of the source code was:

```php
$defaultdata = array("flag" => "no");

function xor_encrypt($in) {
    $key = "REDACTED";
    $text = $in;
    $out = '';

    for ($i = 0; $i < strlen($text); $i++) {
        $out .= $text[$i] ^ $key[$i % strlen($key)];
    }

    return $out;
}
```

The application used a repeating XOR key to encrypt and decrypt data.

The cookie was generated using:

```php
setcookie("getFlag", base64_encode(xor_encrypt(json_encode($data))));
```

Later, the application decrypted the cookie and checked:

```php
if (strcmp($data["flag"], "yes") == 0) {
    echo $flag;
}
```

So, I needed to modify the cookie such that its decrypted JSON contained:

```json
{"flag":"yes"}
```

## 3. Recovering the XOR Key

I first inspected the browser cookies and found the original `getFlag` value:

```text
CkwEFRAJQENTAA1bDA==
```

I decoded it using the terminal:

```bash
echo -n 'CkwEFRAJQENTAA1bDA==' | base64 -d | xxd
```

The decoded hexadecimal output was:

```text
0a4c04151009404353000d5b0c
```

Since the application initialized the data with:

```json
{"flag":"no"}
```

I already knew the original plaintext.

I converted the plaintext into hexadecimal:

```bash
echo -n '{"flag":"no"}' | xxd
```

Output:

```text
7b22666c6167223a226e6f227d
```

Using the XOR property, I could recover the key:

\\(\text{Key} = \text{Ciphertext} \oplus \text{Plaintext}\\)

I used Python to XOR the two byte sequences:

```bash
python -c 'c=bytes.fromhex("0a4c04151009404353000d5b0c"); p=b"{\"flag\":\"no\"}"; print(bytes(a^b for a,b in zip(c,p)))'
```

The output was:

```text
b'qnbyqnbyqnbyq'
```

This revealed the repeating XOR key:

```text
qnby
```

## 4. Forging the Cookie

Now that I had recovered the key, I could generate a new encrypted value.

My target plaintext was:

```json
{"flag":"yes"}
```

I used the following Python command to XOR the JSON with the recovered key and then Base64-encode the result:

```bash
python -c 'import base64; p=b"{\"flag\":\"yes\"}"; k=b"qnby"; c=bytes(x^k[i%len(k)] for i,x in enumerate(p)); print(base64.b64encode(c).decode())'
```

The terminal generated:

```text
CkwEFRAJQENTFwcKUxM=
```

This was the forged cookie value.

I replaced the original `getFlag` cookie with:

```text
CkwEFRAJQENTFwcKUxM=
```

through **DevTools → Application → Cookies**.

After refreshing the page, the application accepted the modified cookie and revealed the flag.

## 5. Flag

```text
oswap{51bd181f58850cc42eabee62a211385b}
```

## 6. Vulnerability Explanation

The application relied on a repeating-key XOR operation to protect cookie data.

However, the original plaintext was predictable, and the XOR key could be recovered using the known plaintext and ciphertext.

I then used the recovered key to generate a valid cookie containing `"flag":"yes"`.

The server trusted this client-controlled cookie and revealed the flag.

## 7. Key Takeaways

- Base64 is an encoding mechanism, not encryption.
- Repeating-key XOR is not secure encryption.
- Known-plaintext information can reveal an XOR key.
- Client-controlled cookies should never be trusted for authorization decisions.
- Sensitive server-side state should be maintained and verified on the server.
