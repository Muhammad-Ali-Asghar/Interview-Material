type: Atomic_Note
tags: [api-design, json-api, rest, performance, over-fetching]
links: ["[[20260316_JSON_API_vs_REST]]", "[[Index_API_Design]]"]

# Why We Needed JSON:API (The Failures of Normal REST)

> Context: Weren't normal REST APIs fine? Why add all this JSON:API complexity? And why was the author in that payload?

From the perspective of **Yehuda Katz** (co-creator of Ember.js and one of the primary authors of the JSON:API spec), "normal" REST APIs *were* fine for simple websites. However, when building highly interactive, data-heavy Single Page Applications (SPAs) running on mobile networks, traditional REST broke down in three catastrophic ways:

## 1. The N+1 Network Problem (Under-fetching)
Imagine building a Blog homepage. You ask the server for 10 articles (`GET /articles`). The server returns an array of 10 articles, but only includes the `author_id` for each.
Now, to display the author's name on the screen next to each article, the frontend client has to make 10 *more* HTTP requests: `GET /authors/1`, `GET /authors/2`, etc.
This is 11 separate network trips. On a slow 3G mobile connection, your app takes 10 seconds to load.

## 2. The Payload Bloat Problem (Over-fetching)
To fix the N+1 problem, backend developers started nesting data. When you ask for `GET /articles`, the backend nests the entire author object inside each article.
```json
[
  { "title": "Article 1", "author": { "id": 9, "name": "Dan", "bio": "..." } },
  { "title": "Article 2", "author": { "id": 9, "name": "Dan", "bio": "..." } },
  { "title": "Article 3", "author": { "id": 9, "name": "Dan", "bio": "..." } }
]
```
If Dan wrote all 10 articles on the page, the backend sends Dan's name and bio over the network **10 times in the same payload**. This creates massive, bloated JSON files that kill mobile bandwidth and eat up RAM on the user's phone.

## 3. The Custom Parsing Nightmare
Because there was no standard for how to shape nested JSON, every single API did it differently. Frontend developers spent 30% of their time writing custom JavaScript logic just to parse API responses, normalize them, and push them into local state managers like Redux or Vuex.

---

## How JSON:API Fixes It (The `included` Array)

This answers your second question: **Why was the author passed in the sample payload?**

First, a crucial clarification: **You (the client) didn't pass the author.** The payload shown in the previous example was a **Response** returned *from the server*. The server passed the author to *you*.

Here is why the server structured it that way:

JSON:API invented **Compound Documents** (the `included` array at the bottom of the payload). 

1. **It solves Under-fetching (N+1):** When you ask for an article, the server knows you probably want the author's name too. So it sends the author in the same HTTP response. One network request, all the data.
2. **It solves Over-fetching (Bloat):** Even if the server returns 10 articles written by Dan, it only puts the article titles in the `data` array. Then, at the very bottom in the `included` array, it puts Dan's profile exactly **one time**. The frontend stitches them together using the `id: "9"`. No duplicated data!
3. **It solves Custom Parsing:** Because JSON:API is a strict standard, frontend developers stopped writing custom parsers. You install a library like `jsonapi-client`, and it automatically understands the `included` array, normalizes it, and builds a perfect relational database right inside your browser's memory with zero code.

In short: JSON:API adds complexity on the backend to guarantee maximum performance and zero custom parsing on the frontend.