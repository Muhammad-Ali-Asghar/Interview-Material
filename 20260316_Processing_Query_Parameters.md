type: Atomic_Note
tags: [http, web-architecture, query-parameters, routing]
links: ["[[20260316_Query_Params_vs_Request_Body]]", "[[20260316_Languages_and_Web]]", "[[Index_HTTP_Protocol]]"]

# How Query Parameters are Processed

> Context: When a browser sends a URL with query parameters (e.g., `?sort=desc&page=2`), how exactly do they get processed from the client to the server code?

From the perspective of HTTP protocol engineering and backend routing mechanisms (like Express.js or Spring Boot), query parameters travel through a very specific text-parsing pipeline.

## 1. The Client (Serialization & Encoding)
When you build a URL with parameters on the frontend, the browser (or your HTTP client like Axios) takes the raw data and serializes it.
- **The Delimiters:** It appends a `?` to signify the start of the query string. It separates key-value pairs with an `&` (ampersand), and joins keys to values with an `=` (equals sign).
- **URL Encoding:** Because URLs can only contain a specific subset of ASCII characters, the client must encode special characters. For example, a space becomes `%20` or `+`, and an ampersand inside a value becomes `%26`.
- **Result:** `https://api.example.com/shoes?brand=Nike&color=red%20and%20black`

## 2. The Network (The Raw HTTP Request)
The browser opens a TCP connection to the server and sends the raw HTTP text block. The query string is completely visible in the first line of the request (the Request Line).

```http
GET /shoes?brand=Nike&color=red%20and%20black HTTP/1.1
Host: api.example.com
Accept: application/json
```

## 3. The Web Server / Reverse Proxy (e.g., Nginx)
When Nginx (or Apache) receives the request, it looks at the Request Line.
- It logs the *entire* path (`/shoes?brand=Nike...`) in the `access.log`.
- It can use the query parameters for routing (e.g., "If `?debug=true`, route this to the staging server instead of production").
- If it doesn't intercept it, it passes the exact same HTTP string down to the application server (Node.js, Java, Python).

## 4. The Application Server (Parsing)
This is where the raw string becomes usable code. Every backend framework has an internal HTTP parser (like Node's native `http` module or Java's Tomcat).

1. **Extraction:** The parser splits the URI at the `?`. The left side (`/shoes`) is sent to the Router to find the correct controller function. The right side (`brand=Nike&color=red%20and%20black`) is sent to the Query Parser.
2. **Decoding:** The parser runs URL-decoding on the string, turning `%20` back into a space.
3. **Splitting:** It splits the string by `&` to get an array: `["brand=Nike", "color=red and black"]`.
4. **Mapping:** It splits each array item by `=` and builds an in-memory Hash Map / Dictionary object.

## 5. The Application Code (Controller)
Finally, the framework hands that Hash Map to your specific endpoint function. 

In Express.js (Node), it attaches it to the `req` object:
```javascript
app.get('/shoes', (req, res) => {
    console.log(req.query.brand); // "Nike"
    console.log(req.query.color); // "red and black"
});
```

In Spring Boot (Java), it binds it via annotations:
```java
@GetMapping("/shoes")
public List<Shoe> getShoes(
    @RequestParam String brand,
    @RequestParam String color
) {
    // brand = "Nike", color = "red and black"
}
```

### Edge Case: Arrays
What happens if the client sends `?tags=sale&tags=summer`? 
The HTTP specification doesn't strictly define how arrays should look in a query string. It is up to the backend framework's parser.
- Some parsers (like Express with `qs`) will map it to an array: `tags: ["sale", "summer"]`.
- Some require bracket notation: `?tags[]=sale&tags[]=summer`.
- Some will simply overwrite the first value and only output `tags: "summer"`.