# OWASP Level 0xC – Note Keeping Service

**Category:** Web  
**Vulnerability:** Local File Read – Path Traversal  
**Difficulty:** Beginner

## Overview

The challenge presents a note-keeping service that allows users to retrieve notes by supplying their names through a GET parameter called `file`.

The objective is to exploit the file-reading functionality to access a local file containing the flag.

## Approach

### 1. Identify the file parameter

The application accepts a filename through the URL:

```text
http://51.20.129.205:5012/?file=note1
```

Since user input determines which file the server reads, we investigated whether we could access files outside the intended notes directory.

### 2. Trigger a PHP warning

We first accessed the page without providing a filename:

```text
http://51.20.129.205:5012/?file
```

This produced a PHP warning:

```text
file_get_contents(): Read of 8192 bytes failed
with errno=21 Is a directory
in /var/www/html/index.php on line 44
```

This revealed that the application was using `file_get_contents()` and disclosed the location of the main PHP file.

### 3. Confirm Local File Read

Next, we attempted to access a system file using path traversal:

```text
?file=../../../../etc/passwd
```

The application returned the contents of `/etc/passwd`, which contains information about local Linux users.

For example:

```text
root:x:0:0:root:/root:/bin/bash
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
```

This confirmed that we could read local files outside the intended notes directory.

## Finding the Flag

After confirming the vulnerability, we needed to identify a likely location for the flag.

The PHP warning had revealed the application directory:

```text
/var/www/html/
```

We suspected that the flag might be stored in a separate PHP file named `flag.php`.

Since the application was reading files from the notes directory, we used `../` to move one directory upwards.

We submitted:

```text
http://51.20.129.205:5012/?file=../flag.php
```

The normal webpage appeared blank, so we inspected the response using **View Page Source** (`Ctrl + U`).

There, we found the PHP source containing:

```php
$flag="oswap{6b08c661c76897fef617092f9686ea10}";
```

This exposed the flag.

## Vulnerability Explanation

**Vulnerability:** Local File Read – Path Traversal  
**Technique:** Directory Traversal using `../`  
**CWE:** CWE-22 (Improper Limitation of a Pathname to a Restricted Directory)

The application accepted a user-controlled filename and used it to read files without properly restricting access to the intended notes directory.

By supplying `../`, we traversed outside that directory and accessed `flag.php`.

The application used `file_get_contents()`, which reads file contents as data rather than executing PHP code. The retrieved source was present in the HTTP response, even though the normal rendered webpage appeared blank.

## Flag

```text
oswap{6b08c661c76897fef617092f9686ea10}
```

## Key Takeaways

- User-controlled file paths can introduce path traversal vulnerabilities.
- `../` moves one directory level upwards.
- PHP warnings can disclose useful implementation details and filesystem paths.
- `/etc/passwd` is useful for testing local file-read vulnerabilities on Linux.
- `file_get_contents()` reads file contents, whereas `include()` executes PHP files.
- Always inspect the page source when the rendered page appears blank or does not show the retrieved content.
- Applications should validate filenames and restrict file access to an intended directory.
