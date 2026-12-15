---
tags:
  - learning/note
분야: "보안"
자료유형: "문서"
출처: "PortSwigger Web Security Academy"
저자:
URL: https://portswigger.net/web-security/sql-injection
학습일: 2026-12-15
복습일: 2026-12-22
이해도:
한줄:
---

# SQL injection(SQLi)

## 🗒️ Notes — 핵심 내용

### What is SQL injection?
> - SQL injection (SQLi) is a web security vulnerability that allows an attacker to interfere with the queries that an application makes to its database.
> - In many cases, an attacker can modify or delete this data, causing persistent changes to the application's content or behavior.

내 설명: 

### How to detect SQL injection vulnerability?
> - The single quote character `'` and look for errors or other anomalies.
> - Some SQL-specific syntax that evaluates to the base (original) value of the entry point, and to a different value, and look for systematic differences in the application responses.
> - Boolean conditions such as `OR 1=1` and `OR 1=2`, and look for differences in the application's responses.
> - Payloads designed to trigger time delays when executed within a SQL query, and look for differences in the time taken to respond.
> - OAST payloads designed to trigger an out-of-band network interaction when executed within a SQL query, and monitor any resulting interactions.

내 설명: 

### SQL injection in different parts of the query?
> - Most SQL injection vulnerabilities occur within the `WHERE` clause of a `SELECT` query.

내 설명: 

### Retrieving hidden data
> The application doesn't implement any defenses against SQL injection attacks. This means an attacker can construct the following attack, for example:

```text
https://insecure-website.com/products?category=Gifts'--
```

> This results in the SQL query:

```sql
SELECT * FROM products WHERE category = 'Gifts'--' AND released = 1
```

> Crucially, note that -- is a comment indicator in SQL. This means that the rest of the query is interpreted as a comment, effectively removing it. In this example, this means the query no longer includes AND released = 1. As a result, all products are displayed, including those that are not yet released.

> You can use a similar attack to cause the application to display all the products in any category, including categories that they don't know about:

```text
https://insecure-website.com/products?category=Gifts'+OR+1=1--
```

> This results is the SQL query:

```sql
SELECT * FROM products WHERE category = 'Gifts' OR 1=1--' AND released = 1
```

> The modified query returns all items where either the `category` is `Gifts`, or `1` is equal to `1`. As `1=1` is always true, the query returns all items.

내 설명: 

### SQL injection UNION attacks
> When an application is vulnerable to SQL injection, and the results of the query are returned within the application's responses, you can use the `UNION` keyword to retrieve data from other tables within the database. This is commonly known as a SQL injection UNION attack.
>
> To carry out a SQL injection UNION attack, make sure that your attack meets these two requirements. This normally involves finding out:
> - How many columns are being returned from the original query.
> - Which columns returned from the original query are of a suitable data type to hold the results from the injected query.

내 설명: 

## ❓ Questions — 복습용 질문
- [ ] 

## 🔑 Key concepts — 핵심 개념
| 용어 | 내 말로 설명 | 예시 |
| --- | --- | --- |
|  |  |  |

## 🧑‍🏫 Explain it simply — 처음 듣는 사람에게 설명하기
- **설명**: 
- **설명하다 막힌 부분**: 
- **다시 확인한 내용**: 

## 📌 Summary — 3줄 요약
1. 
2. 
3. 

## 🚀 Apply — 적용
- **어디에 써먹나 (업무 · 프로젝트 · 투자)**: 
- **더 조사할 주제**: 

## 🔗 연결
- **관련 노트**: 
- **관련 write-up · 문제 풀이**: 
