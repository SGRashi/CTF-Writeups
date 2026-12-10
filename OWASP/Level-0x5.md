# Level 0x5 – It's Meme Time!

**Category:** Web
**Vulnerability:** Security Misconfiguration – Directory Listing Enabled
**Difficulty:** Beginner

## 1. Challenge Overview

The challenge presents a webpage with the title **It's meme time!** and the description:

> Lmao ded

The page displays a meme. The objective is to find the hidden flag.

## 2. Approach

I started by inspecting the webpage using Developer Tools (`F12`) and navigated to the **Elements** tab.

While inspecting the HTML, I noticed the following image element:

```html
<img src="./images/meme_1.png" height="60%" width="100%">
```

This revealed that the webpage was loading its image from the `/images/` directory.

I decided to visit that directory directly:

```text
http://51.20.129.205:5005/images/
```

## 3. Finding the Flag

Instead of displaying an error, the server returned a directory listing:

```text
Index of /images/

Name
Parent Directory
flag.txt
meme_1.png
```

The directory listing exposed the files present inside `/images/`, including an interesting file named `flag.txt`.

I opened:

```text
http://51.20.129.205:5005/images/flag.txt
```

The file contained the flag.

## 4. Vulnerability Explained

This vulnerability is known as **Directory Listing** or **Directory Indexing**.

When directory listing is enabled on a web server, visiting a directory without specifying a particular file can display an automatically generated list of its contents.

In this challenge, the Apache web server exposed the contents of the `/images/` directory, allowing us to discover `flag.txt`.

This is a security misconfiguration because files that were not intended to be easily discoverable can become accessible through directory browsing.

## 5. Flag

```text
oswap{27a598675e756c658f6fb42f58d23de3}
```

## 6. Key Takeaways

- Inspecting HTML can reveal the directories from which webpage resources are loaded.
- Directory listing can expose files that are not linked directly on a webpage.
- Apache and other web servers should be configured to disable unnecessary directory indexing.
- Sensitive files should never be placed in publicly accessible directories without appropriate access controls.
