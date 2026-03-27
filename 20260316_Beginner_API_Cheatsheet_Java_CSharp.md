type: Atomic_Note
tags: [java, c-sharp, spring-boot, dot-net, beginner, backend, api-design]
links: ["[[20260316_Backend_Interview_Tasks_Java_CSharp]]", "[[20260316_RESTful_API_Architecture]]", "[[Index_Languages]]"]

# Beginner Backend API Cheatsheet (Java & C#)

> Context: The foundational building blocks, syntax, and starter tasks for building a REST API in Java (Spring Boot) and C# (.NET Core).

From a purely mechanical perspective, modern Java (Spring Boot) and C# (.NET Core) are virtually identical. They both use a strictly typed, object-oriented, annotation-driven architecture. Once you learn the concepts in one, you can easily translate them to the other.

## 1. The Anatomy of a Basic API (The 3 Layers)

Both frameworks enforce a strict 3-tier architecture:
1. **Controller Layer:** The bouncer. It takes the incoming HTTP Request (like `GET /users`), parses the JSON, and hands it down.
2. **Service Layer:** The brain. It contains the actual "Business Logic" (e.g., checking if a user is old enough to register).
3. **Repository Layer:** The filing cabinet. It actually talks to the Database.

*For these beginner tasks, we will skip the database and just use an in-memory `List` to focus entirely on HTTP and routing.*

---

## 2. Java (Spring Boot) Cheat Codes

In Spring Boot, you use **Annotations** (`@`) to wire up the API.

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;
import java.util.*;

@RestController // Tells Spring this class handles HTTP API requests
@RequestMapping("/api/todos") // The base URL for everything in this class
public class TodoController {

    // A fake "database" for our beginner tasks
    private List<String> todos = new ArrayList<>(Arrays.asList("Learn Java", "Learn C#"));

    // GET /api/todos
    @GetMapping
    public ResponseEntity<List<String>> getAllTodos() {
        return ResponseEntity.ok(todos); // Returns 200 OK + the JSON list
    }

    // POST /api/todos
    @PostMapping
    public ResponseEntity<String> createTodo(@RequestBody String newTodo) {
        todos.add(newTodo);
        return ResponseEntity.ok("Added successfully!");
    }

    // GET /api/todos/1
    @GetMapping("/{index}")
    public ResponseEntity<String> getSingleTodo(@PathVariable int index) {
        if (index < 0 || index >= todos.size()) {
            return ResponseEntity.notFound().build(); // Returns 404 Not Found
        }
        return ResponseEntity.ok(todos.get(index));
    }
}
```

---

## 3. C# (.NET Core) Cheat Codes

In C#, you use **Attributes** (`[]`) to do the exact same thing. Notice how similar the structure is.

```csharp
using Microsoft.AspNetCore.Mvc;
using System.Collections.Generic;

[ApiController] // Tells .NET this class handles HTTP API requests
[Route("api/todos")] // The base URL
public class TodoController : ControllerBase {

    // A fake "database" (using static so it survives across requests)
    private static List<string> todos = new List<string> { "Learn Java", "Learn C#" };

    // GET /api/todos
    [HttpGet]
    public IActionResult GetAllTodos() {
        return Ok(todos); // Returns 200 OK + the JSON list
    }

    // POST /api/todos
    [HttpPost]
    public IActionResult CreateTodo([FromBody] string newTodo) {
        todos.Add(newTodo);
        return Ok("Added successfully!");
    }

    // GET /api/todos/1
    [HttpGet("{index}")]
    public IActionResult GetSingleTodo([FromRoute] int index) {
        if (index < 0 || index >= todos.Count) {
            return NotFound(); // Returns 404 Not Found
        }
        return Ok(todos[index]);
    }
}
```

---

## 4. Beginner Practice Tasks (No Database Required)

Here are three simple, progressive tasks you can build right now using only lists/variables in memory. Try them in whichever language you prefer.

### Task 1: The Echo API (Teaches Routing & Path Variables)
- **Goal:** Build an endpoint that greets a specific user.
- **Endpoint:** `GET /api/hello/{name}`
- **Expected Behavior:** If I navigate to `localhost:8080/api/hello/Alice`, the server should return the string `"Welcome back, Alice!"`.
- **What you learn:** How to extract a variable from the URL path (`@PathVariable` in Java, `[FromRoute]` in C#).

### Task 2: The Fake Login (Teaches POST & Status Codes)
- **Goal:** Build an endpoint that checks a password.
- **Endpoint:** `POST /api/login`
- **Expected Behavior:** The user sends a JSON body: `{ "username": "admin", "password": "123" }`. In your controller method, check if the password equals `"123"`. If it does, return `200 OK` and a success message. If it does not, return `401 Unauthorized` and an error message.
- **What you learn:** How to parse a JSON body (`@RequestBody` in Java, `[FromBody]` in C#) and how to return different HTTP status codes.

### Task 3: The Library Manager (Teaches CRUD Operations)
- **Goal:** Build a basic CRUD (Create, Read, Update, Delete) system for a list of books.
- **Setup:** Create a static `List<String>` in your controller to act as the database.
- **Endpoints:**
  - `GET /api/books` -> Returns the whole list.
  - `POST /api/books` -> Adds a new book string to the list.
  - `DELETE /api/books/{index}` -> Removes the book at that index from the list.
- **What you learn:** You will have built a complete, fully functioning REST API from scratch.