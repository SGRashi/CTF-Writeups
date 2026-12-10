# Level 0x3 – Mr. Robot

**Category:** Web
**Vulnerability:** Information Disclosure – Sensitive Path Disclosure through `robots.txt`
**Difficulty:** Beginner

## 1. Challenge Overview

The challenge presents a webpage titled **Mr. Robot**, with the message:

> Where y'all robots at?!

The objective is to find the hidden flag.

## 2. Approach

I started by checking the website's `robots.txt` file.

`robots.txt` is a publicly accessible text file located in the root directory of a website. It provides instructions to web crawlers about which paths they should or should not crawl.

I visited:

```text
http://51.20.129.205:5003/robots.txt
```

The file contained:

```text
User-agent: *
Disallow: /i_am_not_a_robot.txt
```

## 3. Finding the Flag

The `Disallow` directive revealed another path:

```text
/i_am_not_a_robot.txt
```

I navigated to this path:

```text
http://51.20.129.205:5003/i_am_not_a_robot.txt
```

The file contained the hidden flag.

## 4. Vulnerability Explained

This is an example of **Information Disclosure** through sensitive resource discovery using `robots.txt`.

The `robots.txt` file is intended to guide web crawlers. However, it is publicly accessible and does not restrict access to the paths mentioned in it.

The `Disallow` directive is not an access-control mechanism. It only requests that crawlers avoid visiting a particular path.

Consequently, anyone can inspect this file and manually access the paths listed in it.

## 5. Flag

```
oswap{29196696228ab3103bf4ac16530b6a9a}
```

## 6. Key Takeaways

- Always check `/robots.txt` during web reconnaissance.
- The `Disallow` directive does not prevent users from accessing a resource.
- Sensitive files and directories should never rely on obscurity for protection.
- Proper server-side authentication and access control should be used to protect sensitive resources.
