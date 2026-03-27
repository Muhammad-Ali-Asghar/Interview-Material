type: Atomic_Note
tags: [java, c-sharp, spring-boot, dot-net, query-parameters, api-design]
links: ["[[20260316_Beginner_API_Cheatsheet_Java_CSharp]]", "[[20260316_Processing_Query_Parameters]]"]

# Fetching Query Parameters (Java & C#)

> Context: How do you programmatically extract query parameters (e.g., `?role=admin&age=30`) from a URL in Spring Boot (Java) and .NET Core (C#)?

From a mechanical perspective, query parameters are designed for **filtering, sorting, and optional data**, whereas Path Variables (like `/users/{id}`) are used to identify a specific resource. 

Both Java and C# handle query parameters by binding the URL keys directly to the parameters of your controller method using specific annotations.

## 1. Java (Spring Boot): `@RequestParam`

In Spring Boot, you use the `@RequestParam` annotation. 

If a user navigates to: `GET /api/search?keyword=Batman&limit=10`

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;

@RestController
@RequestMapping("/api")
public class SearchController {

    @GetMapping("/search")
    public ResponseEntity<String> searchUsers(
        // Maps "?keyword=..." to this variable
        @RequestParam String keyword, 
        
        // Maps "?limit=..." to this variable. 
        // We set required=false and a defaultValue so it doesn't crash if omitted!
        @RequestParam(required = false, defaultValue = "5") int limit 
    ) {
        String response = "Searching for '" + keyword + "' with a limit of " + limit;
        return ResponseEntity.ok(response);
    }
}
```

### The Java "Gotcha"
By default, `@RequestParam` makes the parameter **mandatory**. If the client forgets to send `?keyword=...`, Spring Boot will instantly throw an HTTP 400 Bad Request error. To make it optional, you must explicitly declare `@RequestParam(required = false)`.

---

## 2. C# (.NET Core): `[FromQuery]`

In C#, you use the `[FromQuery]` attribute. The logic is almost identical to Java.

If a user navigates to: `GET /api/search?keyword=Batman&limit=10`

```csharp
using Microsoft.AspNetCore.Mvc;

[ApiController]
[Route("api")]
public class SearchController : ControllerBase {

    [HttpGet("search")]
    public IActionResult SearchUsers(
        // Maps "?keyword=..." to this variable
        [FromQuery] string keyword, 
        
        // Making the int nullable (?) makes it optional in C#
        [FromQuery] int? limit = 5 
    ) {
        string response = $"Searching for '{keyword}' with a limit of {limit}";
        return Ok(response);
    }
}
```

### The C# "Gotcha"
Unlike Java, C# method parameters are generally optional by default in API controllers if they are nullable types (like `int?` or `string`). You provide default values directly in the method signature (`int? limit = 5`). If you want to force the user to provide a parameter, you must add the `[Required]` data annotation above it.

---

## Summary of URL Data Extraction

| Data Type | Example URL | Java (Spring) | C# (.NET) |
| :--- | :--- | :--- | :--- |
| **Path Variable** | `/users/5` | `@PathVariable int id` | `[FromRoute] int id` |
| **Query Param** | `/users?id=5` | `@RequestParam int id` | `[FromQuery] int id` |
| **JSON Body** | `POST { "id": 5 }` | `@RequestBody User user` | `[FromBody] User user` |