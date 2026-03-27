type: Atomic_Note
tags: [java, c-sharp, backend, api-design, interview-tasks]
links: ["[[20260316_Languages_and_Web]]", "[[20260316_RESTful_API_Architecture]]", "[[Index_Interview_Prep]]"]

# Backend Interview Tasks (Java & C# API Design)

> Context: What are the standard, take-home, or live-coding tasks asked in backend engineering interviews for Java (Spring Boot) and C# (.NET Core)?

From the perspective of senior engineering hiring managers, technical assessments for backend roles (especially in Enterprise Java and C#) rarely focus on solving obscure math puzzles. Instead, they test your ability to architect a standard, production-ready REST API.

Here are the 4 fundamental mechanics they test, along with 3 sample tasks you should practice coding from scratch.

---

## 1. What Interviewers Are Actually Looking For

When they ask you to "Build an API," they are secretly grading you on these four things:

1. **Layered Architecture:** Did you separate your code into `Controllers` (HTTP routing), `Services` (Business Logic), and `Repositories` (Database access)? Or did you write massive SQL queries directly inside your HTTP route handler?
2. **DTOs (Data Transfer Objects):** Did you return the raw Database Entity straight to the user (exposing passwords and internal IDs), or did you map it cleanly to a safe `ResponseDTO` first?
3. **Exception Handling:** If the user asks for `GET /users/999` and it doesn't exist, did your app throw a raw 500 Stack Trace, or did you write a Global Exception Handler (`@ControllerAdvice` in Java, or a Middleware in C#) that cleanly returns a `404 Not Found` with a formatted JSON error message?
4. **Dependency Injection:** Did you use the framework's IoC container to inject your database dependencies, or did you hardcode `new DatabaseRepository()` everywhere (making the code impossible to unit test)?

---

## 2. Sample Task 1: The Idempotent E-Commerce API (Intermediate)

**The Scenario:** Build a simplified API for placing an order in an e-commerce system.
**Tech Stack:** Spring Boot (Java) or ASP.NET Core (C#). You can use an in-memory database (H2 or Entity Framework In-Memory) so you don't have to set up Postgres.

**The Endpoints:**
1. `POST /api/orders`: Accepts a JSON payload containing `userId`, `productId`, and `quantity`. Returns a `201 Created` with the new Order ID.
2. `GET /api/orders/{id}`: Returns the specific order details.

**The "Gotchas" (What to focus on):**
- **Idempotency (The Trap):** If the user clicks the "Buy" button twice in 100 milliseconds, how do you prevent charging them twice? *Solution: Add an `idempotency-key` UUID in the HTTP headers. In your service layer, check the database to see if an order with that exact key already exists before processing.*
- **Validation:** Use Bean Validation (Java `@Valid`) or DataAnnotations (C#) to ensure `quantity` is strictly greater than 0 before the code even reaches your Controller.

---

## 3. Sample Task 2: The Rate-Limited Library API (Advanced)

**The Scenario:** Build a public API for searching books in a library, but protect it from getting DDOS'd by malicious users.

**The Endpoints:**
1. `GET /api/books`: Returns a list of all books.
2. `GET /api/books?author=Tolkien&sort=desc`: Returns a filtered, sorted list.

**The "Gotchas" (What to focus on):**
- **Query Parameters:** Correctly parse the optional query strings and map them to your database query dynamically.
- **Pagination (Crucial):** Never return 100,000 books in one response. Implement pagination (e.g., `?page=1&size=20`). Return metadata in the response detailing the `total_pages` and `current_page`.
- **Rate Limiting:** Implement a basic in-memory Token Bucket or Leaky Bucket algorithm. If a single IP address hits the `/api/books` endpoint more than 5 times in 10 seconds, return an HTTP `429 Too Many Requests` status code. *(Hint: Do this in a Filter/Middleware, not in the Controller).*

---

## 4. Sample Task 3: The Transactional Banking API (Architectural)

**The Scenario:** Build a money transfer system between two users.

**The Endpoints:**
1. `POST /api/transfers`: Accepts `fromAccountId`, `toAccountId`, and `amount`.

**The "Gotchas" (What to focus on):**
- **ACID Transactions:** You must use `@Transactional` (Java) or wrap the Entity Framework `SaveChanges` in a transaction (C#). If you deduct $50 from Account A, but Account B doesn't exist, the entire database operation MUST roll back automatically.
- **Concurrency (Race Conditions):** What happens if User A has $100, and sends two requests simultaneously to transfer $100 to two different people? If you aren't careful, the database might read $100 for both requests, allowing a double-spend. 
  *Solution: Implement Optimistic Locking. Add a `@Version` (Java) or `[Timestamp]` (C#) column to your Account entity. If two threads try to update the exact same row simultaneously, the database will throw a `ConcurrencyException`, which your Global Exception Handler catches and returns as a `409 Conflict`.*