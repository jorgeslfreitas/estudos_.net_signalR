# Guia Completo: Projeto Todo List com SignalR

Guia passo a passo para criar um projeto completo de Lista de Tarefas em tempo real usando ASP.NET Core SignalR com Angular 21 no frontend.

---

## Visão Geral do Projeto

```
TodoList.SignalR/
├── backend/
│   ├── TodoList.Api/
│   │   ├── Controllers/
│   │   ├── Hubs/
│   │   │   └── TodoHub.cs
│   │   ├── Extensions/
│   │   ├── Middleware/
│   │   └── Program.cs
│   ├── TodoList.Application/
│   │   ├── DTOs/
│   │   ├── UseCases/
│   │   └── Interfaces/
│   ├── TodoList.Domain/
│   │   ├── Entities/
│   │   └── Interfaces/
│   └── TodoList.Infrastructure/
│       ├── Data/
│       └── Repositories/
├── frontend/
│   └── src/
│       ├── app/
│       │   ├── services/
│       │   │   └── signalr.service.ts
│       │   ├── components/
│       │   │   └── todo-list/
│       │   └── models/
│       │       └── todo.model.ts
│       └── environments/
└── docs/
```

---

## Etapa 1: Criar Estrutura do Projeto

### 1.1 Criar Solução e Projetos

```bash
# Criar solução
dotnet new sln -n TodoList.SignalR

# Criar projetos
dotnet new webapi -n TodoList.Api -o backend/TodoList.Api
dotnet new classlib -n TodoList.Domain -o backend/TodoList.Domain
dotnet new classlib -n TodoList.Application -o backend/TodoList.Application
dotnet new classlib -n TodoList.Infrastructure -o backend/TodoList.Infrastructure
dotnet new xunit -n TodoList.Tests -o backend/TodoList.Tests

# Vincular à solução
dotnet sln add backend/TodoList.Api/TodoList.Api.csproj
dotnet sln add backend/TodoList.Domain/TodoList.Domain.csproj
dotnet sln add backend/TodoList.Application/TodoList.Application.csproj
dotnet sln add backend/TodoList.Infrastructure/TodoList.Infrastructure.csproj
dotnet sln add backend/TodoList.Tests/TodoList.Tests.csproj

# Adicionar referências
dotnet add backend/TodoList.Application/TodoList.Application.csproj reference backend/TodoList.Domain/TodoList.Domain.csproj
dotnet add backend/TodoList.Api/TodoList.Api.csproj reference backend/TodoList.Application/TodoList.Application.csproj
dotnet add backend/TodoList.Api/TodoList.Api.csproj reference backend/TodoList.Infrastructure/TodoList.Infrastructure.csproj
dotnet add backend/TodoList.Infrastructure/TodoList.Infrastructure.csproj reference backend/TodoList.Domain/TodoList.Domain.csproj
dotnet add backend/TodoList.Tests/TodoList.Tests.csproj reference backend/TodoList.Application/TodoList.Application.csproj
```

### 1.2 Adicionar Pacotes NuGet

```bash
# API
dotnet add backend/TodoList.Api/TodoList.Api.csproj package Microsoft.AspNetCore.SignalR.Protocols.MessagePack
dotnet add backend/TodoList.Api/TodoList.Api.csproj package Microsoft.AspNetCore.Authentication.JwtBearer

# Infrastructure
dotnet add backend/TodoList.Infrastructure/TodoList.Infrastructure.csproj package Microsoft.EntityFrameworkCore.Sqlite

# Tests
dotnet add backend/TodoList.Tests/TodoList.Tests.csproj package Moq
dotnet add backend/TodoList.Tests/TodoList.Tests.csproj package FluentAssertions
```

---

## Etapa 2: Domain Layer

### 2.1 Entidade Todo

```csharp
// backend/TodoList.Domain/Entities/Todo.cs
namespace TodoList.Domain.Entities;

public class Todo
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string? Description { get; set; }
    public bool IsCompleted { get; set; }
    public string UserId { get; set; } = string.Empty;
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }

    public Todo() { }

    public Todo(string title, string userId, string? description = null)
    {
        Id = Guid.NewGuid();
        Title = title;
        UserId = userId;
        Description = description;
        IsCompleted = false;
        CreatedAt = DateTime.UtcNow;
    }

    public void MarkComplete()
    {
        IsCompleted = true;
        UpdatedAt = DateTime.UtcNow;
    }

    public void MarkIncomplete()
    {
        IsCompleted = false;
        UpdatedAt = DateTime.UtcNow;
    }

    public void Update(string title, string? description)
    {
        Title = title;
        Description = description;
        UpdatedAt = DateTime.UtcNow;
    }
}
```

### 2.2 Interface de Repositório

```csharp
// backend/TodoList.Domain/Interfaces/ITodoRepository.cs
using TodoList.Domain.Entities;

namespace TodoList.Domain.Interfaces;

public interface ITodoRepository
{
    Task<IEnumerable<Todo>> GetUserTodosAsync(string userId);
    Task<Todo?> GetByIdAsync(Guid id);
    Task<Todo> AddAsync(Todo todo);
    Task UpdateAsync(Todo todo);
    Task DeleteAsync(Guid id);
}
```

---

## Etapa 3: Application Layer

### 3.1 DTOs

```csharp
// backend/TodoList.Application/DTOs/TodoDto.cs
namespace TodoList.Application.DTOs;

public class TodoDto
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string? Description { get; set; }
    public bool IsCompleted { get; set; }
    public DateTime CreatedAt { get; set; }
    public DateTime? UpdatedAt { get; set; }
}

public class CreateTodoDto
{
    public string Title { get; set; } = string.Empty;
    public string? Description { get; set; }
}

public class UpdateTodoDto
{
    public Guid Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string? Description { get; set; }
    public bool IsCompleted { get; set; }
}
```

---

## Etapa 4: Infrastructure Layer

### 4.1 Contexto do Entity Framework

```csharp
// backend/TodoList.Infrastructure/Data/TodoDbContext.cs
using Microsoft.EntityFrameworkCore;
using TodoList.Domain.Entities;

namespace TodoList.Infrastructure.Data;

public class TodoDbContext : DbContext
{
    public DbSet<Todo> Todos { get; set; } = null!;

    public TodoDbContext(DbContextOptions<TodoDbContext> options)
        : base(options) { }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Todo>(entity =>
        {
            entity.HasKey(t => t.Id);
            entity.Property(t => t.Title).IsRequired().HasMaxLength(200);
            entity.Property(t => t.UserId).IsRequired();
            entity.HasIndex(t => t.UserId);
        });
    }
}
```

### 4.2 Implementação do Repositório

```csharp
// backend/TodoList.Infrastructure/Repositories/TodoRepository.cs
using Microsoft.EntityFrameworkCore;
using TodoList.Domain.Entities;
using TodoList.Domain.Interfaces;
using TodoList.Infrastructure.Data;

namespace TodoList.Infrastructure.Repositories;

public class TodoRepository : ITodoRepository
{
    private readonly TodoDbContext _context;

    public TodoRepository(TodoDbContext context)
    {
        _context = context;
    }

    public async Task<IEnumerable<Todo>> GetUserTodosAsync(string userId)
    {
        return await _context.Todos
            .Where(t => t.UserId == userId)
            .OrderByDescending(t => t.CreatedAt)
            .ToListAsync();
    }

    public async Task<Todo?> GetByIdAsync(Guid id)
    {
        return await _context.Todos.FindAsync(id);
    }

    public async Task<Todo> AddAsync(Todo todo)
    {
        _context.Todos.Add(todo);
        await _context.SaveChangesAsync();
        return todo;
    }

    public async Task UpdateAsync(Todo todo)
    {
        _context.Todos.Update(todo);
        await _context.SaveChangesAsync();
    }

    public async Task DeleteAsync(Guid id)
    {
        var todo = await _context.Todos.FindAsync(id);
        if (todo != null)
        {
            _context.Todos.Remove(todo);
            await _context.SaveChangesAsync();
        }
    }
}
```

---

## Etapa 5: Criar o Hub SignalR

### 5.1 Interface do Cliente

```csharp
// backend/TodoList.Api/Hubs/ITodoClient.cs
using TodoList.Application.DTOs;

namespace TodoList.Api.Hubs;

public interface ITodoClient
{
    Task ReceiveTodos(IEnumerable<TodoDto> todos);
    Task TodoCreated(TodoDto todo);
    Task TodoUpdated(TodoDto todo);
    Task TodoDeleted(Guid todoId);
    Task ReceiveError(string message);
}
```

### 5.2 Implementação do Hub

```csharp
// backend/TodoList.Api/Hubs/TodoHub.cs
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.SignalR;
using TodoList.Application.DTOs;
using TodoList.Domain.Entities;
using TodoList.Domain.Interfaces;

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
        
        // Envia lista atual de todos
        var todos = await _repository.GetUserTodosAsync(userId!);
        var todosDto = todos.Select(MapToDto);
        await Clients.Caller.ReceiveTodos(todosDto);
        
        await base.OnConnectedAsync();
    }

    public async Task CreateTodo(CreateTodoDto dto)
    {
        var userId = Context.UserIdentifier!;

        var todo = new Todo(dto.Title, userId, dto.Description);
        await _repository.AddAsync(todo);

        var todoDto = MapToDto(todo);
        await Clients.Caller.TodoCreated(todoDto);
    }

    public async Task UpdateTodo(UpdateTodoDto dto)
    {
        var userId = Context.UserIdentifier!;
        var existing = await _repository.GetByIdAsync(dto.Id);

        if (existing == null || existing.UserId != userId)
        {
            await Clients.Caller.ReceiveError("Todo não encontrado");
            return;
        }

        existing.Update(dto.Title, dto.Description);
        
        if (dto.IsCompleted)
            existing.MarkComplete();
        else
            existing.MarkIncomplete();

        await _repository.UpdateAsync(existing);

        var todoDto = MapToDto(existing);
        await Clients.Caller.TodoUpdated(todoDto);
    }

    public async Task DeleteTodo(Guid todoId)
    {
        var userId = Context.UserIdentifier!;
        var existing = await _repository.GetByIdAsync(todoId);

        if (existing == null || existing.UserId != userId)
        {
            await Clients.Caller.ReceiveError("Todo não encontrado");
            return;
        }

        await _repository.DeleteAsync(todoId);
        await Clients.Caller.TodoDeleted(todoId);
    }

    public async Task ToggleTodo(Guid todoId)
    {
        var userId = Context.UserIdentifier!;
        var existing = await _repository.GetByIdAsync(todoId);

        if (existing == null || existing.UserId != userId)
        {
            await Clients.Caller.ReceiveError("Todo não encontrado");
            return;
        }

        if (existing.IsCompleted)
            existing.MarkIncomplete();
        else
            existing.MarkComplete();

        await _repository.UpdateAsync(existing);

        var todoDto = MapToDto(existing);
        await Clients.Caller.TodoUpdated(todoDto);
    }

    private static TodoDto MapToDto(Todo todo) => new()
    {
        Id = todo.Id,
        Title = todo.Title,
        Description = todo.Description,
        IsCompleted = todo.IsCompleted,
        CreatedAt = todo.CreatedAt,
        UpdatedAt = todo.UpdatedAt
    };
}
```

---

## Etapa 6: Configurar Program.cs

```csharp
// backend/TodoList.Api/Program.cs
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.EntityFrameworkCore;
using Microsoft.IdentityModel.Tokens;
using TodoList.Api.Hubs;
using TodoList.Domain.Interfaces;
using TodoList.Infrastructure.Data;
using TodoList.Infrastructure.Repositories;

var builder = WebApplication.CreateBuilder(args);

// Banco de dados
builder.Services.AddDbContext<TodoDbContext>(options =>
    options.UseSqlite(builder.Configuration.GetConnectionString("DefaultConnection")));

// Repositório
builder.Services.AddScoped<ITodoRepository, TodoRepository>();

// Autenticação JWT
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateAudience = false,
            ValidateIssuer = false,
            ValidateLifetime = true,
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["JWT:Key"]!))
        };

        options.Events = new JwtBearerEvents
        {
            OnMessageReceived = context =>
            {
                var accessToken = context.Request.Query["access_token"];
                var path = context.HttpContext.Request.Path;

                if (!string.IsNullOrEmpty(accessToken) &&
                    path.StartsWithSegments("/todohub"))
                {
                    context.Token = accessToken;
                }
                return Task.CompletedTask;
            }
        };
    });

builder.Services.AddAuthorization();

// SignalR
builder.Services.AddSignalR()
    .AddMessagePackProtocol();

// Controllers
builder.Services.AddControllers();

// CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("AngularApp", policy =>
    {
        policy
            .WithOrigins("http://localhost:4200")
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowCredentials();
    });
});

var app = builder.Build();

// Migrar banco de dados
using (var scope = app.Services.CreateScope())
{
    var dbContext = scope.ServiceProvider.GetRequiredService<TodoDbContext>();
    dbContext.Database.Migrate();
}

// Middleware
app.UseCors("AngularApp");
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.MapHub<TodoHub>("/todohub");

app.Run();
```

---

## Etapa 7: Configurações

### appsettings.json

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Data Source=todolist.db"
  },
  "JWT": {
    "Key": "SuaChaveSecretaAqui_Minimo32Caracteres!"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

---

## Etapa 8: Testes

### Teste Unitário do Hub

```csharp
// backend/TodoList.Tests/TodoHubTests.cs
using FluentAssertions;
using Microsoft.AspNetCore.SignalR;
using Moq;
using TodoList.Api.Hubs;
using TodoList.Application.DTOs;
using TodoList.Domain.Entities;
using TodoList.Domain.Interfaces;
using Xunit;

namespace TodoList.Tests;

public class TodoHubTests
{
    private readonly Mock<ITodoRepository> _repositoryMock;
    private readonly Mock<HubCallerContext> _contextMock;
    private readonly Mock<IGroupManager> _groupsMock;
    private readonly TodoHub _hub;

    public TodoHubTests()
    {
        _repositoryMock = new Mock<ITodoRepository>();
        _contextMock = new Mock<HubCallerContext>();
        _groupsMock = new Mock<IGroupManager>();

        _hub = new TodoHub(_repositoryMock.Object)
        {
            Context = _contextMock.Object,
            Groups = _groupsMock.Object
        };
    }

    [Fact]
    public async Task CreateTodo_ValidDto_ShouldCallRepository()
    {
        // Arrange
        var dto = new CreateTodoDto
        {
            Title = "Test Todo",
            Description = "Test Description"
        };

        _contextMock.Setup(c => c.UserIdentifier).Returns("user123");
        _repositoryMock
            .Setup(r => r.AddAsync(It.IsAny<Todo>()))
            .ReturnsAsync((Todo t) => t);

        // Act
        await _hub.CreateTodo(dto);

        // Assert
        _repositoryMock.Verify(
            r => r.AddAsync(It.IsAny<Todo>()), 
            Times.Once);
    }

    [Fact]
    public async Task DeleteTodo_ExistingTodo_ShouldCallRepository()
    {
        // Arrange
        var todoId = Guid.NewGuid();
        var todo = new Todo("Test", "user123") { Id = todoId };

        _contextMock.Setup(c => c.UserIdentifier).Returns("user123");
        _repositoryMock
            .Setup(r => r.GetByIdAsync(todoId))
            .ReturnsAsync(todo);

        // Act
        await _hub.DeleteTodo(todoId);

        // Assert
        _repositoryMock.Verify(
            r => r.DeleteAsync(todoId), 
            Times.Once);
    }
}
```

---

## Etapa 9: Criar Frontend Angular 21

```bash
# Criar projeto Angular
ng new todo-list-frontend --standalone --style=scss --routing=false

# Instalar pacote SignalR
npm install @microsoft/signalr
```

Consulte o diretório `frontend/docs` para o guia completo do cliente Angular.

---

## Fluxo Completo de Dados

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Angular      │     │ ASP.NET Core│     │   SQLite     │
│ Frontend     │     │   API       │     │   Database   │
└──────┬───────┘     └──────┬───────┘     └──────┬───────┘
       │                    │                    │
       │ 1. Criar Todo      │                    │
       │ ──────────────────►│                    │
       │                    │ 2. Salvar no DB    │
       │                    │ ──────────────────►│
       │                    │                    │
       │                    │ 3. Confirmar       │
       │                    │ ◄──────────────────│
       │ 4. Receber         │                    │
       │    via SignalR     │                    │
       │ ◄──────────────────│                    │
       │                    │                    │
       │ 5. Atualizar UI    │                    │
       │ (lista em tempo    │                    │
       │  real)             │                    │
```

---

## Checklist do Projeto

### Backend
- [ ] Criar estrutura de solução e projetos
- [ ] Criar entidade Todo no Domain
- [ ] Criar interface de repositório
- [ ] Criar DTOs
- [ ] Implementar repositório com EF Core
- [ ] Criar TodoHub com strongly typed interface
- [ ] Configurar autenticação JWT
- [ ] Configurar SignalR com MessagePack
- [ ] Configurar CORS para Angular
- [ ] Criar testes unitários
- [ ] Testar com cliente

### Frontend
- [ ] Criar projeto Angular 21
- [ ] Criar SignalR service
- [ ] Criar componente de lista
- [ ] Implementar CRUD em tempo real
- [ ] Testar conexão

---

## Referências

- [Documentação oficial SignalR](https://learn.microsoft.com/aspnet/core/signalr)
- [Angular SignalR Client](frontend/docs/)
- [Exemplo no GitHub](https://github.com/dotnet/AspNetCore.Docs.Samples/tree/main/signalr)
