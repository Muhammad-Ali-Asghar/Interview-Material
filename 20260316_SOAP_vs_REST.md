type: Atomic_Note
tags: [api-design, soap, rest, xml, distributed-systems]
links: ["[[20260316_RESTful_API_Architecture]]", "[[Index_API_Design]]"]

# SOAP vs RESTful APIs

> Context: What are SOAP APIs, how do they work, and how do they differ fundamentally from REST?

From the perspective of enterprise systems integration (and the history of web services), SOAP (Simple Object Access Protocol) was the industry standard before REST took over. 

While REST is an *architectural style* that relies heavily on existing HTTP mechanics (URLs, Verbs, Status Codes), SOAP is a strict, highly formalized **protocol** designed to act as an envelope for sending structured messages across *any* transport layer (HTTP, SMTP, TCP).

## 1. The Anatomy of a SOAP Message

A SOAP API strictly requires **XML**. You cannot use JSON, YAML, or plain text. Every single SOAP request and response is wrapped in a standardized XML "Envelope", which contains a "Header" (for security/routing) and a "Body" (for the actual payload).

Here is a typical SOAP Request:
```xml
<?xml version="1.0"?>
<soap:Envelope xmlns:soap="http://www.w3.org/2003/05/soap-envelope">
  <soap:Header>
    <!-- Security credentials, transaction IDs go here -->
    <m:Trans xmlns:m="http://www.w3schools.com/transaction">234</m:Trans>
  </soap:Header>
  <soap:Body>
    <!-- The actual remote procedure call -->
    <m:GetUserDetails xmlns:m="http://www.example.com/users">
      <m:UserID>123</m:UserID>
    </m:GetUserDetails>
  </soap:Body>
</soap:Envelope>
```

### The Key Differences from REST

1. **Protocol vs Architecture:** SOAP is a strict protocol with rigid rules defined by the W3C. REST is a flexible architectural style.
2. **Payload Format:** SOAP is strictly XML. REST can return XML, JSON, HTML, or plain text.
3. **Transport Independence:** REST is completely bound to HTTP. SOAP can operate over HTTP, but it can also be sent via email (SMTP) or message queues (JMS/RabbitMQ).
4. **Verbs vs Nouns:** 
   - In REST, you use HTTP Verbs on Nouns: `GET /users/123`.
   - In SOAP, you use HTTP `POST` for *everything*. The URL is usually just one endpoint (`/api/soapService`), and the XML Body tells the server what *verb* (function) to execute (e.g., `<GetUserDetails>`). This is an RPC (Remote Procedure Call) model.
5. **Statefulness:** REST is strictly stateless. SOAP *can* be designed to be stateful, maintaining a continuous session across multiple requests (which is heavily discouraged in modern distributed systems).
6. **Error Handling:** REST uses native HTTP status codes (e.g., 404, 500). SOAP returns a 200 OK (or 500) and buries the actual error details inside a standardized `<soap:Fault>` XML block in the response body.

## 2. Why Use SOAP Today? (The Enterprise Superpowers)

REST won the "API Wars" because it is lightweight, easy to parse in JavaScript (JSON), and uses native web infrastructure. So why do banks, telecom companies, and massive legacy systems still rely heavily on SOAP?

Because SOAP has built-in, standardized enterprise extensions (the **WS-*** specifications) that REST lacks:

- **WS-Security:** In REST, if you encrypt a payload with SSL/TLS, the entire message is encrypted while in transit, but unencrypted once it hits the server. WS-Security allows you to cryptographically sign and encrypt *specific pieces* of the XML payload itself. This means the message remains secure even if it passes through 5 different intermediary servers before reaching its final destination.
- **WS-ReliableMessaging:** REST over HTTP is "fire and forget." If the network drops, the client must retry. SOAP has built-in protocols to guarantee delivery exactly once, even if the connection drops or the server crashes mid-flight.
- **WS-AtomicTransaction:** If you need to update a database in Microservice A, and a database in Microservice B, and guarantee that they *both* succeed or *both* roll back (Two-Phase Commit), SOAP handles this natively across distributed systems. REST has no native standard for distributed transactions (you have to build the Saga pattern yourself).
- **The WSDL (Web Services Description Language):** Every SOAP API comes with a massive XML document (the WSDL) that acts as an iron-clad contract. It strictly defines every single endpoint, input type, output type, and error. In statically-typed languages (Java, C#), you point your IDE at the WSDL URL, and it automatically generates thousands of lines of perfectly typed client code in seconds. (REST eventually invented OpenAPI/Swagger to replicate this feature).

## Summary

Use **REST** (with JSON) for 95% of modern web development, mobile apps, and microservices because it is fast, lightweight, and uses native browser caching.

Use **SOAP** only when integrating with highly secure, legacy enterprise systems (banking, healthcare, telecom) that absolutely require WS-Security, guaranteed message delivery, and strict distributed transaction compliance out of the box.