
# 🔷 .NET 2026 — Complete Go-To Guide for APIs & Microservices

> **Vibe:** Not a textbook. This is "oh yeah, THAT thing!" — fast recall capsules.

---

## 🧱 THE BIG PICTURE FIRST

```
Old World                         New World
─────────────────────────────     ────────────────────────────────
.NET Framework (Windows only)  →  .NET 8/9 (cross-platform, fast)
IIS mandatory                  →  Kestrel (built-in), IIS optional
Web Forms (.aspx)              →  Minimal APIs / Razor Pages / Blazor
WCF / ASMX                    →  REST APIs / gRPC
Monolith                       →  Microservices / Containers
```

---

## 🏛️ LEGACY LAND (The Old Job Stuff)

### IIS (Internet Information Services)

- Windows web server. Hosts your `.dll` (compiled app). You deploy, it serves.
- Had **Application Pools** — isolated worker processes (w3wp.exe). Crash one, others survive.
- Config via `web.config` (XML). IIS reads it, applies transforms per environment.
- **Virtual Directory** = maps a URL path to a folder on disk.
- Still used in enterprises. In .NET 8+, IIS acts as a _reverse proxy_ to Kestrel.

### .aspx (Web Forms)

- Page-based framework. Each page = `.aspx` (HTML-like markup) + `.aspx.cs` (code-behind).
- **Postback model** — form submits back to same page, server rebuilds state. Very stateful.
- ViewState = hidden field storing page state between postbacks. (Bloated but magic at the time.)
- Nobody writes new Web Forms. You might maintain old ones.

### .ascx (User Controls)

- Reusable UI snippets for Web Forms. Like a component. Dragged into `.aspx` pages.
- Has its own `.ascx.cs` code-behind.

### .asmx (Web Services)

- Old-school SOAP XML web services. `[WebMethod]` attribute exposes a method over HTTP.
- Dead tech. REST killed it. You'll only see it in legacy codebases.

### DLL (Dynamic Link Library)

- Compiled output of any .NET project. Your code → compiler → `.dll`.
- In .NET, even EXEs contain a `.dll` internally. The runtime loads them.
- **GAC** (Global Assembly Cache) — old .NET Framework's way of sharing DLLs globally. Gone in .NET Core+.

### web.config

- XML config file for IIS + ASP.NET apps. Connection strings, app settings, HTTP handlers, auth.
- In .NET Core+, replaced by `appsettings.json`. But IIS still reads `web.config` for hosting config.

### Global.asax

- Application lifecycle events: `Application_Start`, `Session_Start`, `Application_Error`.
- In modern .NET, replaced by `Program.cs` middleware pipeline.

---

## 🚀 MODERN .NET (Where You Want To Be)

### .NET 8 / .NET 9 (2026 reality)

- .NET 8 = LTS (Long Term Support, until 2026). .NET 9 = current. .NET 10 LTS coming.
- Unified platform — one .NET for web, desktop, mobile, cloud, IoT.
- Massive perf gains. Benchmarks beat Node, Go in many HTTP scenarios.

### Kestrel

- Built-in cross-platform HTTP server in .NET. Runs your app without IIS.
- In production: often sit Nginx/IIS in front as reverse proxy (SSL termination, static files).
- Directly handles HTTP/1.1, HTTP/2, HTTP/3 (QUIC).

### Program.cs (The new entry point)

```csharp
var builder = WebApplication.CreateBuilder(args);
// Register services (DI container)
builder.Services.AddControllers();

var app = builder.Build();
// Middleware pipeline
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

- Top-level statements. No `Main()` ceremony.
- `builder` = configure services. `app` = configure middleware pipeline.

### Minimal APIs (introduced .NET 6+)

```csharp
app.MapGet("/products/{id}", (int id, IProductService svc) => svc.Get(id));
```

- No controller class. Lambda = endpoint. Great for microservices.
- Handlers can be async, return `IResult`, `TypedResults`, etc.

### Controllers (Classic REST API style)

```csharp
[ApiController]
[Route("api/[controller]")]
public class ProductsController : ControllerBase {
    [HttpGet("{id}")]
    public ActionResult<Product> Get(int id) { ... }
}
```

- `ControllerBase` (no views) vs `Controller` (with views/Razor).
- `[ApiController]` auto-validates model, returns 400 on bad input.

---

## 💉 DEPENDENCY INJECTION (DI)

The spine of modern .NET. Built-in, no third-party needed.

```csharp
// Register
builder.Services.AddScoped<IOrderService, OrderService>();
builder.Services.AddSingleton<IConfig, AppConfig>();
builder.Services.AddTransient<IEmailSender, SmtpSender>();

// Inject (constructor injection)
public class OrderController(IOrderService orders) { ... }
```

|Lifetime|Created|Destroyed|Use for|
|---|---|---|---|
|**Singleton**|Once, app lifetime|App shutdown|Config, caches, heavy shared objects|
|**Scoped**|Per HTTP request|End of request|DB contexts, per-request services|
|**Transient**|Every injection|After use|Lightweight, stateless helpers|

---

## 🛠️ MIDDLEWARE PIPELINE

Request flows through middleware like a chain. Order matters!

```
Request → Logging → Auth → Rate Limit → Routing → Controller → Response
                                                              ↓
Response ←──────────────────────────────────────────────────←┘
```

```csharp
app.UseExceptionHandler();   // outermost — catch all errors
app.UseHttpsRedirection();
app.UseAuthentication();     // WHO are you?
app.UseAuthorization();      // WHAT can you do?
app.UseRateLimiter();
app.MapControllers();
```

Custom middleware:

```csharp
app.Use(async (context, next) => {
    // Before
    await next(context);
    // After
});
```

---

## 🔐 AUTH

### Authentication vs Authorization

- **AuthN** = Who are you? (JWT, Cookie, API Key)
- **AuthZ** = What are you allowed to do? (Roles, Policies, Claims)

### JWT (JSON Web Token)

- Stateless token. Header.Payload.Signature (base64 encoded).
- Client sends in `Authorization: Bearer <token>` header.
- Server validates signature — no DB lookup needed.
- Expiry in payload (`exp` claim). Use short-lived access + refresh tokens.

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => {
        options.TokenValidationParameters = new() {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            IssuerSigningKey = new SymmetricSecurityKey(key)
        };
    });
```

### Identity

- ASP.NET Core Identity = full user management (users, roles, claims, passwords, lockout).
- Stores in DB (EF Core backed). Overkill for microservices, great for monoliths.

### OAuth2 / OIDC

- **OAuth2** = delegated authorization (let app X access your Y data).
- **OIDC** (OpenID Connect) = identity layer on OAuth2. You get an ID token (who you are).
- Providers: Azure AD (Entra ID), Keycloak, Auth0, Okta.

### Policies & Claims

```csharp
builder.Services.AddAuthorization(opt => {
    opt.AddPolicy("AdminOnly", p => p.RequireRole("Admin"));
    opt.AddPolicy("IndiaOnly", p => p.RequireClaim("country", "IN"));
});

[Authorize(Policy = "AdminOnly")]
public IActionResult Delete() { ... }
```

---

## 🗄️ DATA ACCESS

### Entity Framework Core (EF Core)

- ORM. Write C# classes → EF generates SQL.
- **DbContext** = unit of work. Has `DbSet<T>` for each table.
- **Code First** = define C# models → `dotnet ef migrations add` → `dotnet ef database update`.
- **Database First** = scaffold from existing DB (`dotnet ef dbcontext scaffold`).

```csharp
// DbContext
public class AppDbContext : DbContext {
    public DbSet<Product> Products { get; set; }
}

// Query
var products = await db.Products
    .Where(p => p.Price > 100)
    .OrderBy(p => p.Name)
    .ToListAsync();
```

Key concepts:

- **Migrations** = versioned DB schema changes. Like git for your schema.
- **Lazy loading** = related data fetched on access (N+1 problem lurking!). Use **eager loading** (`Include()`) instead.
- **AsNoTracking()** = read-only queries, faster, no change tracking overhead.
- **Owned entities** = Value objects embedded in same table.

### Dapper

- Micro-ORM. Write raw SQL, map to objects. Fast. Simple.
- Great when you need control or EF is overkill.

```csharp
var users = await conn.QueryAsync<User>("SELECT * FROM Users WHERE Active = 1");
```

### Repository Pattern

- Abstraction over data access. Controller → IRepository → EF/Dapper.
- Debated — EF DbContext is already a unit of work/repository. But helps with testing.

---

## 📡 API DESIGN

### RESTful Conventions

```
GET    /api/orders          → list
GET    /api/orders/{id}     → get one
POST   /api/orders          → create
PUT    /api/orders/{id}     → full update
PATCH  /api/orders/{id}     → partial update
DELETE /api/orders/{id}     → delete
```

### Response Codes to Know

|Code|Meaning|
|---|---|
|200|OK|
|201|Created (POST success)|
|204|No Content (DELETE success)|
|400|Bad Request (validation fail)|
|401|Unauthorized (not logged in)|
|403|Forbidden (logged in, no permission)|
|404|Not Found|
|409|Conflict (duplicate)|
|422|Unprocessable Entity|
|500|Server Error|

### Problem Details (RFC 7807)

- Standardized error response format. `ProblemDetails` object.
- `title`, `status`, `detail`, `instance`, `type`.
- `AddProblemDetails()` in .NET 8 handles this automatically.

### Versioning

```csharp
// URL versioning: /api/v1/products
// Header versioning: api-version: 1.0
// Query: /api/products?api-version=1.0
builder.Services.AddApiVersioning();
```

### OpenAPI / Swagger

- In .NET 9: `builder.Services.AddOpenApi()` (no Swashbuckle needed anymore).
- Generates API docs + interactive UI at `/swagger`.
- Annotations: `[ProducesResponseType]`, XML comments for descriptions.

---

## 🏗️ MICROSERVICES CONCEPTS

### What Makes a Microservice?

- Single business capability. Independent deploy. Own DB. Communicates over network.
- Trade-offs: distributed system complexity, network failures, eventual consistency.

### Communication Patterns

**Sync (direct call):**

- HTTP/REST — simple, universal
- gRPC — binary (protobuf), fast, typed contracts, great for internal services

**Async (message-based):**

- Message Queue (RabbitMQ, Azure Service Bus, Kafka)
- Producer publishes event → Consumer processes independently
- Decoupled. If consumer is down, message waits.

### Service Discovery

- How does Service A find Service B's URL?
- Kubernetes: DNS-based (service name resolves automatically)
- Consul, Eureka: service registry patterns
- In cloud: use managed service URLs + env vars / config service

### API Gateway

- Single entry point for all client requests. Routes to right microservice.
- Handles: auth, rate limiting, SSL termination, logging, caching.
- Options: YARP (Microsoft's reverse proxy), Ocelot, Kong, AWS API GW, Azure APIM.

### YARP (Yet Another Reverse Proxy)

```csharp
builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
```

- Pure .NET. Config-driven routing. Can be code-driven too.

### Saga Pattern

- Distributed transactions across microservices. No 2PC.
- **Choreography**: services react to events (decentralized).
- **Orchestration**: central saga orchestrator tells each service what to do.
- Compensating transactions for rollback.

### Circuit Breaker

- If Service B keeps failing, stop hammering it. Open the circuit.
- After cooldown, try again (half-open). If success, close circuit.
- **Polly** library in .NET for retry, circuit breaker, timeout, fallback.

```csharp
services.AddHttpClient<IOrderService, OrderService>()
    .AddPolicyHandler(Policy.Handle<HttpRequestException>()
        .CircuitBreakerAsync(3, TimeSpan.FromSeconds(30)));
```

### Outbox Pattern

- Problem: Save to DB + publish event — not atomic. What if publish fails?
- Solution: Save event to `Outbox` table in same DB transaction. Background worker publishes.
- Guarantees at-least-once delivery.

---

## ⚙️ CONFIGURATION & SECRETS

### appsettings.json hierarchy

```
appsettings.json
  ↓ overridden by
appsettings.Development.json
  ↓ overridden by
Environment Variables
  ↓ overridden by
User Secrets (dev only)
  ↓ overridden by
Azure Key Vault / AWS SSM (prod)
```

```csharp
// Access config
var connStr = config.GetConnectionString("Default");
var timeout = config.GetValue<int>("Settings:TimeoutSeconds");

// Strongly typed options
builder.Services.Configure<MySettings>(config.GetSection("MySettings"));
// Inject: IOptions<MySettings> or IOptionsSnapshot<>
```

### Secrets

- Dev: `dotnet user-secrets set "Db:Password" "secret"` → stored outside project
- Prod: Azure Key Vault, AWS Secrets Manager, HashiCorp Vault
- **Never** commit secrets to git. Use `.gitignore` for `appsettings.local.json`.

---

## 🐳 CONTAINERS & DEPLOYMENT

### Docker

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 8080

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
COPY . .
RUN dotnet publish -c Release -o /app/publish

FROM base AS final
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "MyApp.dll"]
```

- Multi-stage build = small final image (only runtime, not SDK).
- .NET 8 has **chiseled images** (distroless) — even smaller, more secure.

### Kubernetes (K8s) Essentials

- **Pod** = one or more containers. Smallest deployable unit.
- **Deployment** = manages pod replicas, rolling updates.
- **Service** = stable DNS/IP for a set of pods. Types: ClusterIP, NodePort, LoadBalancer.
- **Ingress** = HTTP routing rules. Nginx/Traefik as ingress controller.
- **ConfigMap** = config as K8s object. **Secret** = base64 encoded sensitive config.
- **HPA** (Horizontal Pod Autoscaler) = scale pods based on CPU/memory/custom metrics.

### Health Checks

```csharp
builder.Services.AddHealthChecks()
    .AddDbContextCheck<AppDbContext>()
    .AddRedis(redisConnStr);

app.MapHealthChecks("/health/live");   // is app running?
app.MapHealthChecks("/health/ready");  // is app ready for traffic?
```

- K8s uses liveness (restart if dead) and readiness (route traffic or not) probes.

---

## 📊 OBSERVABILITY

### The Three Pillars

1. **Logs** — what happened (Serilog → Seq/Elasticsearch/CloudWatch)
2. **Metrics** — how much/how fast (Prometheus → Grafana)
3. **Traces** — where time was spent across services (OpenTelemetry → Jaeger/Zipkin)

### Serilog (logging)

```csharp
Log.Logger = new LoggerConfiguration()
    .WriteTo.Console()
    .WriteTo.Seq("http://localhost:5341")
    .Enrich.FromLogContext()
    .CreateLogger();
```

### OpenTelemetry (.NET native in .NET 8+)

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t.AddAspNetCoreInstrumentation().AddHttpClientInstrumentation())
    .WithMetrics(m => m.AddAspNetCoreInstrumentation());
```

- Traces propagate via `traceparent` HTTP header across services.
- One trace = full journey of a request across microservices.

---

## 🧪 TESTING

### Test Types

|Type|Tool|What|
|---|---|---|
|Unit|xUnit, NUnit|Single class, mock dependencies|
|Integration|WebApplicationFactory|Full pipeline, real DB (TestContainers)|
|Contract|Pact.NET|API consumer/provider contracts|
|Load|k6, NBomber|Performance under load|

### Key Tools

- **Moq / NSubstitute** — mock interfaces
- **FluentAssertions** — readable assertions (`result.Should().Be(42)`)
- **TestContainers** — spin up real Docker DB in tests
- **WebApplicationFactory** — in-memory test server for integration tests

```csharp
public class ProductsTests : IClassFixture<WebApplicationFactory<Program>> {
    [Fact]
    public async Task Get_Returns200() {
        var client = _factory.CreateClient();
        var response = await client.GetAsync("/api/products/1");
        response.StatusCode.Should().Be(HttpStatusCode.OK);
    }
}
```

---

## 🔄 CQRS & CLEAN ARCHITECTURE

### CQRS (Command Query Responsibility Segregation)

- **Commands** = write operations (change state). **Queries** = read operations (no side effects).
- Separate models/handlers for each. Often separate DB read model.
- With **MediatR**: controller sends command → MediatR routes to handler.

```csharp
// Command
public record CreateOrderCommand(string CustomerId, List<OrderItem> Items) : IRequest<Guid>;

// Handler
public class CreateOrderHandler : IRequestHandler<CreateOrderCommand, Guid> {
    public async Task<Guid> Handle(CreateOrderCommand cmd, CancellationToken ct) { ... }
}

// Controller
var id = await mediator.Send(new CreateOrderCommand(customerId, items));
```

### Clean Architecture layers

```
Domain         → Entities, Value Objects, Domain Events (no dependencies)
Application    → Use Cases, Commands, Queries, Interfaces
Infrastructure → EF Core, external APIs, email, file storage
API/Web        → Controllers, Minimal APIs, SignalR hubs
```

- Dependencies point inward. Domain knows nothing about EF or HTTP.

---

## 📬 BACKGROUND JOBS

### Hosted Services

```csharp
public class MyWorker : BackgroundService {
    protected override async Task ExecuteAsync(CancellationToken ct) {
        while (!ct.IsCancellationRequested) {
            await DoWork();
            await Task.Delay(TimeSpan.FromMinutes(5), ct);
        }
    }
}
builder.Services.AddHostedService<MyWorker>();
```

### Hangfire

- Persistent background jobs. Dashboard UI. Retry, schedule, recurring.
- Backed by SQL Server, Redis, etc.
- `BackgroundJob.Enqueue(() => SendEmail(userId));`
- `RecurringJob.AddOrUpdate("daily-report", () => GenerateReport(), Cron.Daily);`

---

## ⚡ CACHING

### In-Memory Cache

```csharp
builder.Services.AddMemoryCache();
// IMemoryCache injected, set expiry policies
cache.Set("key", value, TimeSpan.FromMinutes(10));
```

### Distributed Cache (Redis)

```csharp
builder.Services.AddStackExchangeRedisCache(opt => opt.Configuration = redisConn);
// IDistributedCache injected, serialize/deserialize yourself
```

### Output Caching (.NET 7+)

```csharp
builder.Services.AddOutputCache();
app.UseOutputCache();

app.MapGet("/products", GetProducts).CacheOutput(p => p.Expire(TimeSpan.FromMinutes(5)));
```

### Response Caching

- Cache-Control headers. CDN + browser caching. Good for public, rarely-changed data.

---

## 🔌 REAL-TIME: SignalR

- Persistent connection: WebSocket (fallback: SSE, long-polling).
- **Hub** = server-side class clients connect to.

```csharp
public class NotificationHub : Hub {
    public async Task SendToAll(string message) =>
        await Clients.All.SendAsync("ReceiveMessage", message);
}
app.MapHub<NotificationHub>("/hubs/notifications");
```

- Scale-out: Redis backplane (messages across multiple server instances).

---

## 🧰 TOOLING & CLI

```bash
dotnet new webapi -n MyService       # scaffold project
dotnet run                           # run locally
dotnet watch                         # hot reload
dotnet test                          # run tests
dotnet publish -c Release            # build for deploy
dotnet ef migrations add InitialCreate
dotnet ef database update
dotnet user-secrets set "Key" "Val"
dotnet tool install -g dotnet-ef     # install EF tool
```

### Project Types

|Template|Use|
|---|---|
|`webapi`|REST API (controllers)|
|`web`|Razor Pages / MVC|
|`worker`|Background service|
|`grpc`|gRPC service|
|`blazorwasm`|Blazor client-side|

---

## ☁️ CLOUD & AZURE (Common in .NET shops)

|Azure Service|What it is|
|---|---|
|**App Service**|PaaS to host web apps/APIs (no container management)|
|**AKS**|Managed Kubernetes|
|**Azure Functions**|Serverless, event-triggered code|
|**Service Bus**|Enterprise message queue (topics, subscriptions)|
|**Key Vault**|Secrets & certs management|
|**API Management**|API gateway + developer portal|
|**Entra ID**|Azure AD — identity provider (OIDC/OAuth2)|
|**Cosmos DB**|NoSQL, global distribution|
|**Azure SQL**|Managed SQL Server|
|**Redis Cache**|Managed Redis|
|**Event Grid**|Event routing (pub/sub)|
|**Application Insights**|Logs + metrics + APM (OpenTelemetry compatible)|

---

## 🗺️ QUICK DECISION MAP

```
Need a simple API endpoint?            → Minimal API
Need complex routing/filters?          → Controller + [ApiController]
Need to talk between services (sync)?  → HttpClient + gRPC
Need async/decouple services?          → Message Queue (RabbitMQ/Service Bus)
Need real-time push to clients?        → SignalR
Need complex queries, typed ORM?       → EF Core
Need raw SQL performance?              → Dapper
Need background jobs with dashboard?   → Hangfire
Need simple recurring worker?          → BackgroundService
Need distributed cache?                → Redis
Need API versioning/gateway?           → YARP or Azure APIM
Need cross-service tracing?            → OpenTelemetry
```

---

## 🧠 TERMS GLOSSARY (Quick Recall)

|Term|One-liner|
|---|---|
|**CLR**|Common Language Runtime — .NET's VM/engine|
|**IL / MSIL**|Intermediate Language — what compiler produces, CLR runs|
|**AOT**|Ahead-of-time compile → native binary, fast startup (used in containers/MAUI)|
|**Nuget**|.NET package manager (like npm)|
|**GAC**|Global Assembly Cache — old .NET Framework DLL sharing. Gone in .NET Core|
|**PDB**|Debug symbols file. Maps IL back to source lines|
|**Assembly**|Unit of deployment — a `.dll` or `.exe`|
|**Namespace**|Logical grouping of types. Like Java packages|
|**Record**|Immutable value-type class. `public record Person(string Name, int Age)`|
|**Nullable**|`string?` = can be null. `string` = non-nullable. C# 8+ null safety|
|**LINQ**|Language Integrated Query. `Where`, `Select`, `GroupBy` on any IEnumerable|
|**Async/Await**|Non-blocking IO. `await` releases thread during wait. No thread wasted|
|**ValueTask**|Lighter than `Task` for hot paths that often complete synchronously|
|**Span<T>**|Stack-allocated slice of memory. Zero allocation. High perf parsing|
|**IOptions<T>**|DI-injectable strongly typed config|
|**ActionFilter**|AOP-style hook around controller actions (logging, validation, caching)|
|**Razor**|Templating syntax. `@Model.Name` in `.cshtml` files|
|**gRPC**|Binary RPC protocol over HTTP/2. Uses `.proto` contract files|
|**Protobuf**|Google's binary serialization. Smaller + faster than JSON|
|**MediatR**|In-process mediator. Decouples sender from handler (CQRS pattern)|
|**FluentValidation**|Rule-based model validation. Clean separation of validation logic|
|**Polly**|Resilience library: retry, circuit breaker, timeout, bulkhead|
|**YARP**|Yet Another Reverse Proxy — .NET native API gateway/proxy|
|**Kestrel**|Built-in .NET HTTP server|
|**HSTS**|Forces HTTPS via header. `UseHsts()` in prod|
|**CORS**|Cross-Origin Resource Sharing. Allow/deny browser cross-domain calls|
|**Middleware**|Pipeline component. Request passes through each in order|
|**Endpoint**|Final handler in pipeline. Controller action or Minimal API lambda|
|**Route template**|`/api/{controller}/{id?}` — pattern matching for URLs|

---

_Last updated: 2026 | Stack: .NET 8/9 | Suitable for: APIs, Microservices, Cloud-native_