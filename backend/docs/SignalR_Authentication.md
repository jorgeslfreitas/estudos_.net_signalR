# SignalR Authentication - ASP.NET Core

Autenticação e autorização no ASP.NET Core SignalR.

---

## Visão Geral

O SignalR se integra com o sistema de autenticação do ASP.NET Core, permitindo associar usuários às conexões e controlar acesso aos Hubs.

---

## Autenticação com JWT Bearer

### Configuração no Program.cs

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

var builder = WebApplication.CreateBuilder(args);

// Configurar autenticação JWT
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateAudience = false,
            ValidateIssuer = false,
            ValidateActor = false,
            ValidateLifetime = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["JWT:Key"]!))
        };

        options.Events = new JwtBearerEvents
        {
            OnMessageReceived = context =>
            {
                // Para SignalR, o token pode vir na query string
                var accessToken = context.Request.Query["access_token"];
                var path = context.HttpContext.Request.Path;

                if (!string.IsNullOrEmpty(accessToken) &&
                    (path.StartsWithSegments("/todohub")))
                {
                    context.Token = accessToken;
                }
                
                return Task.CompletedTask;
            }
        };
    });

builder.Services.AddAuthorization();
builder.Services.AddSignalR();

var app = builder.Build();

app.UseAuthentication();
app.UseAuthorization();

app.MapHub<TodoHub>("/todohub");

app.Run();
```

### Configuração no appsettings.json

```json
{
  "JWT": {
    "Key": "SuaChaveSecretaAqui_Minimo32Caracteres",
    "Issuer": "TodoListApi",
    "Audience": "TodoListClient"
  }
}
```

---

## Protegendo Hubs com Autorização

### Atributo [Authorize] no Hub

```csharp
using Microsoft.AspNetCore.Authorization;

namespace TodoList.Api.Hubs;

[Authorize]
public class TodoHub : Hub
{
    // Todos os métodos requerem autenticação
    public async Task SendMessage(string message)
    {
        await Clients.All.SendAsync("ReceiveMessage", message);
    }
}
```

### Atributo [Authorize] em Métodos Específicos

```csharp
public class TodoHub : Hub
{
    // Método público (sem auth)
    [AllowAnonymous]
    public async Task GetPublicInfo()
    {
        await Clients.Caller.SendAsync("PublicInfo", "Informação pública");
    }

    // Método protegido (com auth)
    [Authorize]
    public async Task GetPrivateData()
    {
        var userId = Context.UserIdentifier;
        await Clients.Caller.SendAsync("PrivateData", $"Dados de {userId}");
    }

    // Método com política específica
    [Authorize(Policy = "AdminOnly")]
    public async Task AdminAction()
    {
        await Clients.All.SendAsync("AdminNotification", "Ação administrativa executada");
    }
}
```

### Autorização por Roles

```csharp
public class TodoHub : Hub
{
    [Authorize(Roles = "Admin")]
    public async Task DeleteAllTodos()
    {
        await Clients.All.SendAsync("TodosDeleted");
    }
    
    [Authorize(Roles = "Admin,Manager")]
    public async Task ModerateContent()
    {
        // Admins e Managers podem moderar
    }
}
```

### Autorização por Policy

```csharp
// No Program.cs
builder.Services.AddAuthorization(options =>
{
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));
    
    options.AddPolicy("CanEditTodos", policy =>
        policy.RequireClaim("permission", "todos.edit"));
    
    options.AddPolicy("PremiumUser", policy =>
        policy.RequireAssertion(context =>
            context.User.HasClaim("subscription", "premium") ||
            context.User.HasClaim("role", "Admin")));
});

// No Hub
[Authorize(Policy = "CanEditTodos")]
public async Task EditTodo(TodoDto dto)
{
    // Apenas usuários com permissão "todos.edit"
}
```

---

## Obtendo Informações do Usuário no Hub

### Via Context.User

```csharp
public class TodoHub : Hub
{
    public async Task GetUserInfo()
    {
        var user = Context.User;
        
        var userInfo = new
        {
            Id = Context.UserIdentifier,
            Name = user?.FindFirst("name")?.Value,
            Email = user?.FindFirst("email")?.Value,
            Role = user?.FindFirst("role")?.Value
        };
        
        await Clients.Caller.SendAsync("UserInfo", userInfo);
    }
}
```

### Obtendo Claims Específicos

```csharp
public class TodoHub : Hub
{
    public async Task GetTodoPermissions()
    {
        var canCreate = Context.User?.HasClaim("permission", "todos.create") ?? false;
        var canEdit = Context.User?.HasClaim("permission", "todos.edit") ?? false;
        var canDelete = Context.User?.HasClaim("permission", "todos.delete") ?? false;
        
        await Clients.Caller.SendAsync("Permissions", new
        {
            CanCreate = canCreate,
            CanEdit = canEdit,
            CanDelete = canDelete
        });
    }
}
```

---

## Exemplo Completo: Todo Hub com Auth

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.SignalR;

namespace TodoList.Api.Hubs;

[Authorize]
public class TodoHub : Hub<ITodoClient>
{
    private readonly ITodoRepository _repository;

    public TodoHub(ITodoRepository repository)
    {
        _repository = repository;
    }

    public override async Task OnConnectedAsync()
    {
        var userId = Context.UserIdentifier;
        
        // Adiciona ao grupo pessoal do usuário
        await Groups.AddToGroupAsync(Context.ConnectionId, $"user_{userId}");
        
        // Envia lista atual para o usuário
        var todos = await _repository.GetUserTodosAsync(userId!);
        await Clients.Caller.ReceiveTodos(todos);
        
        await base.OnConnectedAsync();
    }

    [Authorize(Policy = "CanCreateTodos")]
    public async Task CreateTodo(CreateTodoDto dto)
    {
        var userId = Context.UserIdentifier!;
        
        var todo = new Todo
        {
            Id = Guid.NewGuid(),
            Title = dto.Title,
            Description = dto.Description,
            UserId = userId,
            CreatedAt = DateTime.UtcNow
        };

        await _repository.AddAsync(todo);
        
        var todoDto = MapToDto(todo);
        await Clients.Caller.TodoCreated(todoDto);
    }

    [Authorize(Policy = "CanEditTodos")]
    public async Task UpdateTodo(TodoDto dto)
    {
        var userId = Context.UserIdentifier!;
        var existing = await _repository.GetByIdAsync(dto.Id);
        
        if (existing == null || existing.UserId != userId)
        {
            throw new HubException("Todo não encontrado ou sem permissão");
        }
        
        existing.Title = dto.Title;
        existing.Description = dto.Description;
        existing.IsCompleted = dto.IsCompleted;
        
        await _repository.UpdateAsync(existing);
        
        await Clients.Caller.TodoUpdated(MapToDto(existing));
    }

    [Authorize(Policy = "CanDeleteTodos")]
    public async Task DeleteTodo(Guid todoId)
    {
        var userId = Context.UserIdentifier!;
        var existing = await _repository.GetByIdAsync(todoId);
        
        if (existing == null || existing.UserId != userId)
        {
            throw new HubException("Todo não encontrado ou sem permissão");
        }
        
        await _repository.DeleteAsync(todoId);
        await Clients.Caller.TodoDeleted(todoId);
    }
    
    private static TodoDto MapToDto(Todo todo) => new()
    {
        Id = todo.Id,
        Title = todo.Title,
        Description = todo.Description,
        IsCompleted = todo.IsCompleted,
        CreatedAt = todo.CreatedAt
    };
}
```

---

## CORS para SignalR

### Configuração no Program.cs

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddCors(options =>
{
    options.AddPolicy("SignalRPolicy", policy =>
    {
        policy.WithOrigins("http://localhost:4200") // Angular dev
              .AllowAnyHeader()
              .AllowAnyMethod()
              .AllowCredentials(); // Necessário para SignalR
    });
});

var app = builder.Build();

// IMPORTANTE: UseCors DEVE vir antes de MapHub
app.UseCors("SignalRPolicy");

app.UseAuthentication();
app.UseAuthorization();

app.MapHub<TodoHub>("/todohub");

app.Run();
```

---

## Fluxo de Autenticação

```
┌─────────────┐         ┌─────────────┐
│  Cliente     │         │  Servidor   │
│  (Angular)   │         │  (ASP.NET)  │
└──────┬──────┘         └──────┬──────┘
       │                       │
       │  1. Conectar com      │
       │  token na query       │
       │  ?access_token=xxx    │
       │──────────────────────►│
       │                       │
       │  2. Validar token     │
       │  (OnMessageReceived)  │
       │                       │
       │  3. Conexão aceita    │
       │◄──────────────────────│
       │                       │
       │  4. Métodos Hub       │
       │  (autenticados)       │
       │──────────────────────►│
       │                       │
       │  5. Resposta          │
       │◄──────────────────────│
```

---

## Referência Rápida

| Atributo/Método | Descrição |
|-----------------|-----------|
| `[Authorize]` | Requer autenticação |
| `[AllowAnonymous]` | Permite acesso sem auth |
| `[Authorize(Roles = "Admin")]` | Requer role específica |
| `[Authorize(Policy = "X")]` | Requer política específica |
| `Context.User` | ClaimsPrincipal do usuário |
| `Context.UserIdentifier` | ID do usuário |
| `Context.User?.FindFirst("claim")` | Buscar claim específica |

---

## Próximos Documentos

- `SignalR_Scaling_and_Deployment.md` - Escala e deploy
- `SignalR_Todo_Project_Guide.md` - Guia completo do projeto
