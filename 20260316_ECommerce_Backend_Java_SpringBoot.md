type: Atomic_Note
tags: [java, spring-boot, backend, architecture, interview-prep, e-commerce]
links: ["[[20260316_Backend_Interview_Tasks_Java_CSharp]]", "[[20260316_OOP_First_Principles]]", "[[Index_Languages]]"]

# Java Spring Boot E-Commerce Reference Architecture

> Context: A readable, complete 3-Tier Architecture backend sample in Java (Spring Boot) covering DTOs, Dependency Injection, Service logic, and Exception Handling.

This is the "Gold Standard" architectural template you should memorize for Java backend interviews. It perfectly demonstrates the **Single Responsibility Principle (SRP)** and **Dependency Inversion Principle (DIP)**.

We are building the `POST /api/orders` endpoint for an E-Commerce app.

---

### 1. The DTOs (Data Transfer Objects)
*Rule: Never expose your raw database Entity to the user.*

```java
package com.example.ecommerce.dto;

import java.util.UUID;

// What the user sends us
public record OrderRequest(
    Long userId,
    Long productId,
    int quantity,
    String idempotencyKey // Prevents double charging!
) {}

// What we send back to the user
public record OrderResponse(
    UUID orderId,
    String status,
    double totalAmount
) {}
```

### 2. The Exception Handler (Global Interceptor)
*Rule: Never throw raw 500 stack traces to the client.*

```java
package com.example.ecommerce.exception;

import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.ControllerAdvice;
import org.springframework.web.bind.annotation.ExceptionHandler;

import java.util.Map;

@ControllerAdvice // Intercepts exceptions across ALL controllers
public class GlobalExceptionHandler {

    // Custom Exception Class
    public static class OutOfStockException extends RuntimeException {
        public OutOfStockException(String message) { super(message); }
    }

    @ExceptionHandler(OutOfStockException.class)
    public ResponseEntity<Map<String, String>> handleOutOfStock(OutOfStockException ex) {
        // Automatically returns a 400 Bad Request with a clean JSON message
        return ResponseEntity.badRequest().body(Map.of("error", ex.getMessage()));
    }
}
```

### 3. The Repository (Database Layer)
*Rule: The repository only talks to the database. No business logic here.*

```java
package com.example.ecommerce.repository;

import org.springframework.stereotype.Repository;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.UUID;

@Repository // Tells Spring this handles data storage
public class OrderRepository {
    
    // Fake thread-safe database for the interview
    private final Map<UUID, Double> ordersDatabase = new ConcurrentHashMap<>();
    private final Map<String, UUID> idempotencyDatabase = new ConcurrentHashMap<>();

    public boolean hasIdempotencyKey(String key) {
        return idempotencyDatabase.containsKey(key);
    }

    public UUID getOrderIdByKey(String key) {
        return idempotencyDatabase.get(key);
    }

    public void saveOrder(UUID orderId, double amount, String idempotencyKey) {
        ordersDatabase.put(orderId, amount);
        idempotencyDatabase.put(idempotencyKey, orderId);
    }
}
```

### 4. The Service (Business Logic Layer)
*Rule: The Service executes business rules. It doesn't know about HTTP or JSON.*

```java
package com.example.ecommerce.service;

import com.example.ecommerce.dto.OrderRequest;
import com.example.ecommerce.dto.OrderResponse;
import com.example.ecommerce.exception.GlobalExceptionHandler.OutOfStockException;
import com.example.ecommerce.repository.OrderRepository;
import org.springframework.stereotype.Service;

import java.util.UUID;

@Service // Tells Spring to instantiate this as a Singleton
public class OrderService {

    private final OrderRepository orderRepository;

    // DEPENDENCY INJECTION: We ask Spring to give us the Repository.
    // This allows us to easily pass a MockRepository during unit testing!
    public OrderService(OrderRepository orderRepository) {
        this.orderRepository = orderRepository;
    }

    public OrderResponse processOrder(OrderRequest request) {
        // 1. Check Idempotency (Did the user double-click the buy button?)
        if (orderRepository.hasIdempotencyKey(request.idempotencyKey())) {
            UUID existingId = orderRepository.getOrderIdByKey(request.idempotencyKey());
            return new OrderResponse(existingId, "ALREADY_PROCESSED", 0.0);
        }

        // 2. Business Logic: Check Inventory (Fake logic for example)
        if (request.quantity() > 10) {
            throw new OutOfStockException("Not enough inventory for Product ID: " + request.productId());
        }

        // 3. Process Payment & Save
        double totalCost = request.quantity() * 99.99;
        UUID newOrderId = UUID.randomUUID();
        
        // 4. Save to Database
        orderRepository.saveOrder(newOrderId, totalCost, request.idempotencyKey());

        return new OrderResponse(newOrderId, "SUCCESS", totalCost);
    }
}
```

### 5. The Controller (HTTP Routing Layer)
*Rule: The Controller ONLY handles HTTP. It parses JSON, calls the Service, and returns HTTP Status Codes.*

```java
package com.example.ecommerce.controller;

import com.example.ecommerce.dto.OrderRequest;
import com.example.ecommerce.dto.OrderResponse;
import com.example.ecommerce.service.OrderService;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("/api/orders")
public class OrderController {

    private final OrderService orderService;

    // DEPENDENCY INJECTION
    public OrderController(OrderService orderService) {
        this.orderService = orderService;
    }

    @PostMapping
    public ResponseEntity<OrderResponse> createOrder(@RequestBody OrderRequest request) {
        // The Controller does ZERO business logic. It delegates strictly to the Service.
        OrderResponse response = orderService.processOrder(request);
        
        // Return 201 Created
        return ResponseEntity.status(201).body(response);
    }
}
```