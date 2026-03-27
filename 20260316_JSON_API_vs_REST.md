type: Atomic_Note
tags: [api-design, json-api, rest, specifications]
links: ["[[20260316_RESTful_API_Architecture]]", "[[Index_API_Design]]"]

# JSON:API vs REST API

> Context: What is a "JSON API", and how does it differ from a standard REST API?

From the perspective of API architects who maintain massive microservice ecosystems (like those at Ember.js, who originally drafted the spec), there is a massive point of friction in building APIs: **Bikeshedding.**

When building a standard REST API, developers spend hours debating trivial formatting questions:
- *Should the list of items be wrapped in a `"data": []` key, or just return the array directly?*
- *How should we format pagination links?*
- *Should we include related child-objects in the same payload (Compound Documents), or force the client to make a second request?*
- *Should error messages be an array of strings, or an object with error codes?*

**JSON:API** (capitalized, with a colon) is an opinionated, strict specification (found at jsonapi.org) that eliminates all these debates. It is a highly formalized flavor of REST.

## 1. REST is an Architectural Style; JSON:API is a Format Specification

- **REST** tells you *how to behave*: Use HTTP verbs correctly, be stateless, use nouns for URIs, and return representations. It does not care *what* your payload looks like (it could be XML, HTML, or any arbitrary JSON structure).
- **JSON:API** tells you *exactly what your JSON payload must look like down to the exact key names.* It is an implementation of REST that enforces the Uniform Interface constraint flawlessly.

## 2. The Anatomy of a JSON:API Payload

If you make a `GET /articles/1` request to a standard REST API, you might get this:
```json
{
  "id": 1,
  "title": "REST APIs",
  "author_id": 9,
  "comments": [ { "id": 5, "body": "Great post!" } ]
}
```

If you make a request to a **JSON:API** compliant server, you *must* receive this exact, standardized structure:

```json
{
  "data": {
    "type": "articles",
    "id": "1",
    "attributes": {
      "title": "JSON:API Specification"
    },
    "relationships": {
      "author": {
        "links": {
          "self": "/articles/1/relationships/author",
          "related": "/articles/1/author"
        },
        "data": { "type": "people", "id": "9" }
      }
    }
  },
  "included": [
    {
      "type": "people",
      "id": "9",
      "attributes": {
        "firstName": "Dan"
      }
    }
  ]
}
```

### Key Differences & Features of JSON:API:

1. **The Top-Level `data` Key:** Every primary resource must be wrapped in a `"data"` object (or array for collections).
2. **Explicit Types and IDs:** Every resource must explicitly declare its `"type"` and `"id"` as sibling keys.
3. **The `attributes` Object:** The actual business data (title, body, timestamps) is isolated inside an `"attributes"` object, separating it from metadata or relationships.
4. **The `included` Array (Compound Documents):** This is JSON:API's superpower. Instead of nesting related objects deeply inside the main object (which causes massive duplication if 10 articles share the same author), all related objects are placed flatly in an `"included"` array at the bottom. The client stitches them together using the IDs. This drastically reduces payload size.
5. **Built-in HATEOAS:** JSON:API explicitly mandates how to format `links` for pagination and self-discovery, satisfying the hardest constraint of REST.
6. **Sparse Fieldsets:** JSON:API defines a standard query parameter format for clients to request only specific fields (e.g., `GET /articles?fields[articles]=title,body`), saving bandwidth.

## Summary

All JSON:APIs are REST APIs, but not all REST APIs are JSON:APIs. 

If you want to move fast on a small project, build a standard REST API with whatever JSON format feels natural. If you are building a massive enterprise system consumed by multiple teams, and you want to use off-the-shelf client libraries (like Ember Data or Redux JSON:API) that automatically parse relationships and handle caching without writing boilerplate, you adopt the strict **JSON:API** specification.