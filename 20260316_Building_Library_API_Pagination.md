type: Atomic_Note
tags: [java, spring-boot, api-design, filtering, pagination, beginner-task]
links: ["[[20260316_Beginner_API_Cheatsheet_Java_CSharp]]", "[[20260316_Query_Parameters_Java_CSharp]]"]

# Building the Library API (Filtering & Pagination)

> Context: A step-by-step implementation of a read-only API with query parameter filtering and basic pagination in Java Spring Boot.

From an architectural perspective, an API that returns a raw list of 100,000 books is a production disaster. To build a resilient API, you must always paginate the data and allow clients to filter it down using query parameters. 

Here is how we implement the **Library Manager Task** entirely in memory using Spring Boot.

## 1. The Setup (The Fake Database)

First, we create our `BookController` and seed it with a static list of books. We use a simple `Book` inner class (or a record in newer Java versions) to represent the JSON data.

```java
import org.springframework.web.bind.annotation.*;
import org.springframework.http.ResponseEntity;
import java.util.*;
import java.util.stream.Collectors;

@RestController
@RequestMapping("/api/books")
public class BookController {

    // 1. Define our Book model
    record Book(int id, String title, String author) {}

    // 2. Create our fake in-memory database
    private static final List<Book> DATABASE = List.of(
        new Book(1, "The Hobbit", "Tolkien"),
        new Book(2, "1984", "Orwell"),
        new Book(3, "The Fellowship of the Ring", "Tolkien"),
        new Book(4, "Brave New World", "Orwell"),
        new Book(5, "Dune", "Huxley")
    );
```

## 2. The Endpoint (Filtering and Pagination)

We need an endpoint that accepts three optional query parameters:
- `author`: To filter the books (e.g., `?author=Tolkien`).
- `page`: Which page the user is on (default: `1`).
- `size`: How many books per page (default: `2`).

```java
    @GetMapping
    public ResponseEntity<Map<String, Object>> getBooks(
        // The Optional Query Parameters
        @RequestParam(required = false) String author,
        @RequestParam(defaultValue = "1") int page,
        @RequestParam(defaultValue = "2") int size
    ) {
        // 1. FILTERING: If the user provided an author, filter the list.
        List<Book> filteredBooks = DATABASE;
        if (author != null && !author.isBlank()) {
            filteredBooks = DATABASE.stream()
                .filter(b -> b.author().equalsIgnoreCase(author))
                .collect(Collectors.toList());
        }

        // 2. PAGINATION MATH: Calculate the start and end indexes
        int totalBooks = filteredBooks.size();
        int totalPages = (int) Math.ceil((double) totalBooks / size);
        
        // Protect against invalid page numbers (e.g., page 0 or page 99)
        int validPage = Math.max(1, Math.min(page, totalPages > 0 ? totalPages : 1));
        
        // Convert page 1 to index 0, page 2 to index 2, etc.
        int fromIndex = (validPage - 1) * size;
        int toIndex = Math.min(fromIndex + size, totalBooks);

        // 3. SLICE THE LIST: Grab just the requested page
        List<Book> pagedBooks = new ArrayList<>();
        if (fromIndex <= totalBooks) {
            pagedBooks = filteredBooks.subList(fromIndex, toIndex);
        }

        // 4. BUILD THE RESPONSE: Return the data AND the metadata
        Map<String, Object> response = new HashMap<>();
        response.put("data", pagedBooks);
        response.put("current_page", validPage);
        response.put("total_pages", totalPages);
        response.put("total_items", totalBooks);

        return ResponseEntity.ok(response);
    }
}
```

## 3. How to Test It

Once the application is running, you can test the various URL combinations in your browser or Postman.

**Test A: Fetch everything (Paginated to page 1)**
`GET http://localhost:8080/api/books`
Returns items 1 and 2, and tells you there are 3 total pages.

**Test B: Go to Page 2**
`GET http://localhost:8080/api/books?page=2`
Returns items 3 and 4.

**Test C: Filter by Author (And fetch everything on 1 page)**
`GET http://localhost:8080/api/books?author=Tolkien&size=10`
Returns just the two Tolkien books, and says `total_pages: 1`.

## Conclusion
By structuring the response as a `Map` (or a dedicated `ResponseDTO` class), you separate the actual array of books (`data`) from the pagination context (`current_page`). This is the architectural standard for enterprise APIs because it allows the frontend (like React) to easily draw "Next Page" buttons using the metadata.