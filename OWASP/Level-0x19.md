# OWASP Level 0x19 – Mango and SQL

**Category:** Web  
**Vulnerability:** NoSQL Injection  
**Technique:** MongoDB `$ne` Operator  
**CWE:** CWE-943 – Improper Neutralization of Special Elements in Data Query Logic  
**Difficulty:** Beginner

## 1. Understanding the Challenge

The challenge page was titled **Mango and SQL** and displayed the message:

> Mangoes and SQL never go together.

This was our first hint that the challenge might not involve traditional SQL.

The page contained a dropdown labelled **Filter by Role**, with options to filter users according to their roles. It also displayed a table containing four columns:

- Name
- Year
- Position
- Note

The interesting part was the role-based filtering. I suspected that the application was using the selected role to construct a database query.

The challenge URL was:

```text
http://51.20.129.205:5025/
```

The dropdown used the GET parameter `role`.

## 2. Understanding the Normal Filtering Behaviour

Before trying any injection, I tested the available role filters and observed how the results changed.

The records returned were:

| Role | Number of records |
|---|---:|
| All | 17 |
| root | 5 |
| bots | 2 |
| Moderator | 10 |
| Desh Drohi | 0 |
| sys-admin | 0 |

This confirmed that the application was filtering records according to the selected role.

I decided to investigate whether the `role` parameter could be manipulated.

## 3. Testing Traditional SQL Injection

Since the challenge mentioned SQL, I initially tested some basic SQL injection payloads.

I tried:

```text
root' AND '1'='1
```

And:

```text
root' AND '1'='2
```

Both returned zero records.

I also tried injecting a single quote, but it did not produce a useful SQL error.

This suggested that the application might not be using a traditional SQL query.

The challenge title, particularly the reference to mangoes, made me reconsider the database technology. MangoDB is a common play on the name MongoDB, so I decided to investigate NoSQL injection instead.

## 4. Discovering NoSQL Injection

MongoDB supports special query operators. One useful operator is:

```text
$ne
```

It stands for **not equal**.

Instead of supplying an ordinary role value, I tried passing `$ne` as an operator in the `role` parameter.

First, I tested:

```text
role[$ne]=root
```

This returned 14 records.

Next, I tried:

```text
role[$ne]=bots
```

This returned 17 records.

These results were important:

- `$ne=root` returned records whose role was not `root`.
- `$ne=bots` returned records whose role was not `bots`.

The application was interpreting our input as a NoSQL query operator instead of treating it as an ordinary role value.

This confirmed a **NoSQL Injection** vulnerability.

## 5. Bypassing the Role Filter

After confirming that `$ne` worked, I wanted to see whether I could retrieve all records without selecting a particular role.

I tried the operator with an empty value:

```text
role[$ne]=
```

I sent it using `curl`:

```bash
curl -sG "http://51.20.129.205:5025/" --data-urlencode 'role[$ne]='
```

The `$ne` operator checks for values that are not equal to the supplied value. With an empty value, the application returned records that were not available through the normal role filters.

This allowed us to inspect the full set of returned records.

## 6. Finding the Flag

While examining the returned table, I noticed an unusual record:

| Name | Year | Position | Note |
|---|---:|---|---|
| xececot | -1 | www-data | oswap{022f94b2f044865e25d48b1f594af839} |

The `www-data` role and the unusual year value made this record stand out.

The flag was directly exposed in the **Note** column.

## 7. Flag

```text
oswap{022f94b2f044865e25d48b1f594af839}
```

## 8. Understanding the Vulnerability

NoSQL Injection occurs when an application allows user-controlled input to modify the structure or logic of a NoSQL database query.

In this challenge, the application accepted the `role` parameter and used it to filter records.

By supplying:

```text
role[$ne]=root
```

we made the application interpret `$ne` as a MongoDB-style query operator.

We then used:

```text
role[$ne]=
```

to bypass the ordinary role filtering and retrieve additional records, eventually exposing the flag in the `www-data` record.

## 9. Key Takeaways

- Not every database injection vulnerability is SQL Injection.
- MongoDB uses operators such as `$ne` to perform comparisons.
- User-controlled query parameters should not be allowed to introduce arbitrary database operators.
- Input validation and safe query construction are important when working with NoSQL databases.
- Always investigate unusual records and fields when enumerating application data.
