# Level 0x4 – Mr. Architect

**Category:** Web
**Vulnerability:** Information Disclosure – Sensitive Resource Discovery through `sitemap.xml`
**Difficulty:** Beginner

## 1. Challenge Overview

The challenge presents a webpage titled **Mr. architect**, with the message:

> My friend has lost the blueprints of this site!!!

The objective is to discover the hidden flag.

## 2. Approach

Since the challenge mentions the website's blueprints, I suspected there might be a sitemap containing information about the website's available resources.

A `sitemap.xml` is an XML file that lists URLs available on a website. It helps search engines discover pages and understand the website's structure.

I visited:

```text
http://51.20.129.205:5004/sitemap.xml
```

The XML file contained the following entries:

```xml
<urlset>
    <url>
        <loc>/index.html</loc>
    </url>
    <url>
        <loc>/flag.html</loc>
    </url>
    <url>
        <loc>/sup3r_s3cr37_d3f1n1t3ly_c4n7_gu3ss.txt</loc>
    </url>
</urlset>
```

The sitemap revealed multiple paths, including an unusual filename that appeared to be hiding something.

## 3. Finding the Flag

First, I visited `/flag.html`, expecting to find the flag. However, it turned out to be a Rickroll!

I then examined the remaining paths and found:

```text
/sup3r_s3cr37_d3f1n1t3ly_c4n7_gu3ss.txt
```

I navigated to the discovered path:

```text
http://51.20.129.205:5004/sup3r_s3cr37_d3f1n1t3ly_c4n7_gu3ss.txt
```

The file contained the hidden flag.

## 4. Vulnerability Explained

This is an example of **Information Disclosure** through an exposed sitemap.

A sitemap is intended to help search engines discover URLs on a website. However, when unintended or sensitive resource paths are included in a publicly accessible sitemap, anyone can inspect it and discover those paths.

A sitemap does not provide access control or protect the listed resources.

## 5. Flag

`oswap{27a598675e756c658f6fb42f58d23de3}`

## 6. Key Takeaways

- Check `/sitemap.xml` during web reconnaissance.
- Sitemaps can reveal pages and resources that are not linked in the website's interface.
- A sitemap is not an access-control mechanism.
- Sensitive files must be protected using proper server-side authentication and access control.
