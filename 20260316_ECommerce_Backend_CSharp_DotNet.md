type: Atomic_Note
tags: [c-sharp, dot-net, backend, architecture, interview-prep, e-commerce]
links: ["[[20260316_Backend_Interview_Tasks_Java_CSharp]]", "[[20260316_OOP_First_Principles]]", "[[Index_Languages]]"]

# C# .NET Core E-Commerce Reference Architecture

> Context: A readable, complete 3-Tier Architecture backend sample in C# (.NET Core) covering DTOs, Dependency Injection, Interface segregation, and Exception Handling.

This is the "Gold Standard" architectural template you should memorize for C# .NET backend interviews. It perfectly demonstrates the **Single Responsibility Principle (SRP)** and the **Dependency Inversion Principle (DIP)**.

Notice how C# aggressively relies on Interfaces (`IOrderRepository`) to decouple components compared to Java's default reliance on concrete classes.

We are building the `POST /api/orders` endpoint for an E-Commerce app.

---

### 1. The DTOs (Data Transfer Objects)
*Rule: Never expose your raw database Entity to the user.*

```csharp
using System;

namespace ECommerceAPI.DTOs
{
    // What the user sends us (C# 9+ Record syntax)
    public record OrderRequestDto(
        long UserId,
        long ProductId,
        int Quantity,
        string IdempotencyKey // Prevents double charging!
    );

    // What we send back to the user
    public record OrderResponseDto(
        Guid OrderId,
        string Status,
        decimal TotalAmount
    );
}
```

### 2. The Exception Handler (Global Middleware)
*Rule: Never throw raw 500 stack traces to the client.*

```csharp
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.Filters;
using System;

namespace ECommerceAPI.Exceptions
{
    // Custom Exception Class
    public class OutOfStockException : Exception
    {
        public OutOfStockException(string message) : base(message) { }
    }

    // Intercepts exceptions across ALL controllers globally
    public class GlobalExceptionFilter : IExceptionFilter
    {
        public void OnException(ExceptionContext context)
        {
            if (context.Exception is OutOfStockException ex)
            {
                // Automatically return a 400 Bad Request with a clean JSON message
                context.Result = new BadRequestObjectResult(new { Error = ex.Message });
                context.ExceptionHandled = true;
            }
        }
    }
}
```

### 3. The Repository (Database Layer)
*Rule: The repository only talks to the database. No business logic here. C# heavily prefers Interfaces for testing.*

```csharp
using System;
using System.Collections.Concurrent;

namespace ECommerceAPI.Repositories
{
    // 1. Define the Contract (Interface Segregation Principle)
    public interface IOrderRepository
    {
        bool HasIdempotencyKey(string key);
        Guid GetOrderIdByKey(string key);
        void SaveOrder(Guid orderId, decimal amount, string idempotencyKey);
    }

    // 2. Implement the Contract
    public class OrderRepository : IOrderRepository
    {
        // Fake thread-safe database for the interview
        private readonly ConcurrentDictionary<Guid, decimal> _ordersDb = new();
        private readonly ConcurrentDictionary<string, Guid> _idempotencyDb = new();

        public bool HasIdempotencyKey(string key) => _idempotencyDb.ContainsKey(key);

        public Guid GetOrderIdByKey(string key) => _idempotencyDb[key];

        public void SaveOrder(Guid orderId, decimal amount, string idempotencyKey)
        {
            _ordersDb.TryAdd(orderId, amount);
            _idempotencyDb.TryAdd(idempotencyKey, orderId);
        }
    }
}
```

### 4. The Service (Business Logic Layer)
*Rule: The Service executes business rules. It doesn't know about HTTP or JSON.*

```csharp
using System;
using ECommerceAPI.DTOs;
using ECommerceAPI.Exceptions;
using ECommerceAPI.Repositories;

namespace ECommerceAPI.Services
{
    public interface IOrderService 
    {
        OrderResponseDto ProcessOrder(OrderRequestDto request);
    }

    public class OrderService : IOrderService
    {
        private readonly IOrderRepository _repository;

        // DEPENDENCY INJECTION: We ask .NET to give us the IOrderRepository.
        // This allows us to easily pass a MockRepository during unit testing!
        public OrderService(IOrderRepository repository)
        {
            _repository = repository;
        }

        public OrderResponseDto ProcessOrder(OrderRequestDto request)
        {
            // 1. Check Idempotency (Did the user double-click the buy button?)
            if (_repository.HasIdempotencyKey(request.IdempotencyKey))
            {
                Guid existingId = _repository.GetOrderIdByKey(request.IdempotencyKey);
                return new OrderResponseDto(existingId, "ALREADY_PROCESSED", 0.0m);
            }

            // 2. Business Logic: Check Inventory (Fake logic for example)
            if (request.Quantity > 10)
            {
                throw new OutOfStockException($"Not enough inventory for Product ID: {request.ProductId}");
            }

            // 3. Process Payment & Save
            decimal totalCost = request.Quantity * 99.99m;
            Guid newOrderId = Guid.NewGuid();
            
            // 4. Save to Database
            _repository.SaveOrder(newOrderId, totalCost, request.IdempotencyKey);

            return new OrderResponseDto(newOrderId, "SUCCESS", totalCost);
        }
    }
}
```

### 5. The Controller (HTTP Routing Layer)
*Rule: The Controller ONLY handles HTTP. It parses JSON, calls the Service, and returns HTTP Status Codes.*

```csharp
using Microsoft.AspNetCore.Mvc;
using ECommerceAPI.DTOs;
using ECommerceAPI.Services;

namespace ECommerceAPI.Controllers
{
    [ApiController]
    [Route("api/orders")]
    public class OrderController : ControllerBase
    {
        private readonly IOrderService _orderService;

        // DEPENDENCY INJECTION
        public OrderController(IOrderService orderService)
        {
            _orderService = orderService;
        }

        [HttpPost]
        public IActionResult CreateOrder([FromBody] OrderRequestDto request)
        {
            // The Controller does ZERO business logic. It delegates strictly to the Service.
            OrderResponseDto response = _orderService.ProcessOrder(request);
            
            // Return 201 Created
            return Created($"/api/orders/{response.OrderId}", response);
        }
    }
}
```

### 6. The Configuration (`Program.cs`)
*Rule: Wire everything up in the IoC container so Dependency Injection actually works.*

```csharp
// Program.cs (.NET 6+ Minimal Hosting)
using ECommerceAPI.Repositories;
using ECommerceAPI.Services;
using ECommerceAPI.Exceptions;

var builder = WebApplication.CreateBuilder(args);

// 1. Add Controllers and our Global Exception Filter
builder.Services.AddControllers(options => {
    options.Filters.Add<GlobalExceptionFilter>();
});

// 2. Register our Dependencies (Dependency Injection)
// Singletons stay alive forever; Transients create a new instance every time.
builder.Services.AddSingleton<IOrderRepository, OrderRepository>();
builder.Services.AddTransient<IOrderService, OrderService>();

var app = builder.Build();

app.MapControllers(); // Wires up the routing
app.Run();
```