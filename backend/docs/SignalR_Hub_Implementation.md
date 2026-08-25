# SignalR Hub Implementation - ASP.NET Core

Guia completo para criação e configuração de Hubs no ASP.NET Core SignalR.

---

## Criando um Hub Básico

### Estrutura Base

```csharp
using Microsoft.AspNetCore.SignalR;

namespace TodoList.Api.Hubs;

public class TodoHub : Hub
{
    // Métodos públicos são chamáveis pelo cliente
    public async Task SendMessage(string user, string message)
    {
        await Clients.All.SendAsync("ReceiveMessage", user, message);
    }
}
```

### Registrando o Hub no Program.cs

```csharp
using TodoList.Api.Hubs;

var builder = WebApplication.CreateBuilder(args);

// Adicionar serviços SignalR
builder.Services.AddSignalR();

var app = builder.Build();

// Mapear endpoint do Hub
app.MapHub<TodoHub>("/todohub");

app.Run();
```

---

## Propriedades do Context

O objeto `Context` fornece informações sobre a conexão atual.

| Propriedade | Descrição |
|-------------|-----------|
| `Context.ConnectionId` | ID único da conexão |
| `Context.UserIdentifier` | Identificador do usuário |
| `Context.User` | ClaimsPrincipal do usuário |
| `Context.Items` | Coleção chave/valor persistente na conexão |
| `Context.ConnectionAborted` | CancellationToken para notificar aborto |

### Exemplo de Uso

```csharp
public class TodoHub : Hub
{
    public async Task SendMessage(string message)
    {
        var connectionId = Context.ConnectionId;
        var userId = Context.UserIdentifier;
        
        await Clients.All.SendAsync("ReceiveMessage", userId, message);
    }
}
```

### Obtendo HttpContext

```csharp
public class TodoHub : Hub
{
    public async Task SendMessage(string message)
    {
        var httpContext = Context.GetHttpContext();
        var userAgent = httpContext?.Request.Headers["User-Agent"].ToString();
        
        await Clients.All.SendAsync("ReceiveMessage", message);
    }
}
```

---

## Enviando Mensagens para Clientes

### Propriedades do Clients

| Propriedade/Método | Descrição |
|---------------------|-----------|
| `Clients.All` | Todos os clientes conectados |
| `Clients.Caller` | Apenas o cliente que invocou o método |
| `Clients.Others` | Todos exceto o que invocou |
| `Clients.Client(connectionId)` | Cliente específico por ID |
| `Clients.Clients(connectionIds)` | Múltiplos clientes por IDs |
| `Clients.Group(groupName)` | Todos os clientes de um grupo |
| `Clients.OthersInGroup(groupName)` | Grupo exceto o remetente |
| `Clients.User(userId)` | Todas as conexões de um usuário |
| `Clients.Users(userIds)` | Múltiplos usuários |

### Exemplos

#### Broadcast para Todos

```csharp
public async Task BroadcastMessage(string message)
{
    await Clients.All.SendAsync("ReceiveMessage", message);
}
```

#### Responder ao Caller

```csharp
public async Task SendMessageToCaller(string message)
{
    await Clients.Caller.SendAsync("ReceiveConfirmation", message);
}
```

#### Enviar para Grupo

```csharp
public async Task SendMessageToGroup(string groupName, string message)
{
    await Clients.Group(groupName).SendAsync("ReceiveGroupMessage", message);
}
```

#### Enviar para Usuário Específico

```csharp
public async Task SendPrivateMessage(string userId, string message)
{
    await Clients.User(userId).SendAsync("ReceivePrivateMessage", message);
}
```

---

## Strongly Typed Hubs

Strongly typed hubs eliminam o uso de strings mágicos para nomes de métodos, proporcionando verificação em tempo de compilação.

### Definindo a Interface do Cliente

```csharp
namespace TodoList.Api.Hubs;

public interface ITodoClient
{
    Task ReceiveTodoCreated(TodoDto todo);
    Task ReceiveTodoUpdated(TodoDto todo);
    Task ReceiveTodoDeleted(Guid todoId);
    Task ReceiveMessage(string message);
}
```

### Implementando o Hub Tipado

```csharp
using Microsoft.AspNetCore.SignalR;

namespace TodoList.Api.Hubs;

public class TodoHub : Hub<ITodoClient>
{
    public async Task CreateTodo(CreateTodoDto dto)
    {
        // Lógica de criação...
        var todo = new TodoDto { Id = Guid.NewGuid(), Title = dto.Title };
        
        // Chamada tipada - verificação em tempo de compilação
        await Clients.All.ReceiveTodoCreated(todo);
    }

    public async Task UpdateTodo(TodoDto dto)
    {
        // Lógica de atualização...
        await Clients.All.ReceiveTodoUpdated(dto);
    }

    public async Task DeleteTodo(Guid id)
    {
        // Lógica de exclusão...
        await Clients.All.ReceiveTodoDeleted(id);
    }
}
```

### Vantagens

- **Verificação em tempo de compilação**: Erros detectados antes da execução
- **Intellisense**: Sugestões de métodos disponíveis
- **Refactoring seguro**: Renomear métodos atualiza todas as referências
- **Documentação**: A interface serve como documentação

> **Nota**: Ao usar `Hub<T>`, o método `SendAsync` é desabilitado. Use apenas métodos da interface.

---

## Eventos de Conexão

### OnConnectedAsync

Executado quando um cliente se conecta ao Hub.

```csharp
public class TodoHub : Hub
{
    public override async Task OnConnectedAsync()
    {
        // Ação ao conectar
        await Clients.All.SendAsync("UserConnected", Context.ConnectionId);
        
        await base.OnConnectedAsync();
    }
}
```

### OnDisconnectedAsync

Executado quando um cliente se desconecta.

```csharp
public class TodoHub : Hub
{
    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        // exception é null se desconexão foi intencional
        if (exception != null)
        {
            // Desconexão devido a erro
            Console.WriteLine($"Connection lost due to error: {exception.Message}");
        }
        
        await Clients.All.SendAsync("UserDisconnected", Context.ConnectionId);
        
        await base.OnDisconnectedAsync(exception);
    }
}
```

### Exemplo Completo com Conexão

```csharp
public class TodoHub : Hub
{
    private static readonly HashSet<string> _connectedUsers = new();
    
    public override async Task OnConnectedAsync()
    {
        _connectedUsers.Add(Context.ConnectionId);
        
        await Clients.All.SendAsync("UpdateOnlineCount", _connectedUsers.Count);
        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        _connectedUsers.Remove(Context.ConnectionId);
        
        await Clients.All.SendAsync("UpdateOnlineCount", _connectedUsers.Count);
        await base.OnDisconnectedAsync(exception);
    }
}
```

---

## Requesting Client Results

O servidor pode solicitar resultados de clientes usando `InvokeAsync`.

### No Servidor

```csharp
public class TodoHub : Hub
{
    public async Task<string> WaitForConfirmation(string connectionId)
    {
        // Envia mensagem ao cliente e aguarda resposta
        var result = await Clients.Client(connectionId)
            .InvokeAsync<string>("GetUserInput");
        
        return result;
    }
}
```

### No Cliente (JavaScript)

```javascript
connection.on("GetUserInput", async () => {
    // Retorna valor ao servidor
    return "confirmed";
});
```

---

## Renomeando Métodos

Use o atributo `HubMethodName` para mudar o nome do método exposto ao cliente.

```csharp
using Microsoft.AspNetCore.SignalR;

public class TodoHub : Hub
{
    [HubMethodName("createTodo")]
    public async Task CreateTodoInternal(CreateTodoDto dto)
    {
        // Implementação...
        await Clients.All.SendAsync("TodoCreated", dto);
    }
}
```

O cliente chamará `createTodo` em vez de `CreateTodoInternal`.

---

## Injetando Serviços

### Via Construtor

```csharp
public class TodoHub : Hub
{
    private readonly ITodoRepository _repository;
    
    public TodoHub(ITodoRepository repository)
    {
        _repository = repository;
    }
    
    public async Task GetTodos()
    {
        var todos = await _repository.GetAllAsync();
        await Clients.Caller.SendAsync("ReceiveTodos", todos);
    }
}
```

### Via Parâmetros do Método

```csharp
public class TodoHub : Hub
{
    public async Task SendMessage(
        string message, 
        [FromServices] IMessageService messageService)
    {
        await messageService.ProcessAsync(message);
        await Clients.All.SendAsync("ReceiveMessage", message);
    }
}
```

---

## Streaming

### Server to Client Streaming

```csharp
public class TodoHub : Hub
{
    public async IAsyncEnumerable<TodoDto> StreamTodos(
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        var todos = GetAllTodos();
        
        foreach (var todo in todos)
        {
            cancellationToken.ThrowIfCancellationRequested();
            yield return todo;
            await Task.Delay(100, cancellationToken); // Simula processamento
        }
    }
}
```

### Client to Server Streaming

```csharp
public class TodoHub : Hub
{
    public async Task UploadTodos(IAsyncEnumerable<TodoDto> todos)
    {
        await foreach (var todo in todos)
        {
            // Processar cada todo recebido
            Console.WriteLine($"Received: {todo.Title}");
        }
    }
}
```

### Limitando Streams Concorrentes

```csharp
using System.Collections.Concurrent;

public class TodoHub : Hub
{
    private static readonly ConcurrentDictionary<string, int> _activeStreams = new();
    private const int MaxConcurrentStreams = 5;

    public async IAsyncEnumerable<TodoDto> StreamWithLimit(
        [EnumeratorCancellation] CancellationToken cancellationToken)
    {
        var current = _activeStreams.AddOrUpdate(
            Context.ConnectionId,
            addValue: 1,
            updateValueFactory: (_, count) => count + 1);

        if (current > MaxConcurrentStreams)
        {
            _activeStreams.AddOrUpdate(
                Context.ConnectionId,
                addValue: 0,
                updateValueFactory: (_, _) => 0);
            
            throw new HubException(
                $"Limite de {MaxConcurrentStreams} streams atingido.");
        }

        try
        {
            await foreach (var todo in GetTodosStream(cancellationToken))
            {
                yield return todo;
            }
        }
        finally
        {
            DecrementStreamCount(Context.ConnectionId);
        }
    }

    private static void DecrementStreamCount(string connectionId)
    {
        while (_activeStreams.TryGetValue(connectionId, out var current))
        {
            if (current <= 1)
            {
                _activeStreams.TryRemove(connectionId, out _);
                return;
            }
            else if (_activeStreams.TryUpdate(connectionId, current - 1, current))
            {
                return;
            }
        }
    }
}
```

---

## Tratamento de Erros

### Enviando Erros ao Cliente

```csharp
public class TodoHub : Hub
{
    public async Task CreateTodo(CreateTodoDto dto)
    {
        if (string.IsNullOrWhiteSpace(dto.Title))
        {
            // HubException envia a mensagem inteira ao cliente
            throw new HubException("O título do todo é obrigatório");
        }
        
        // Processar...
    }
}
```

### Capturando Erros no Cliente

```javascript
try {
    await connection.invoke("CreateTodo", { title: "" });
} catch (err) {
    console.error("Erro ao criar todo:", err);
}
```

### Exceções vs HubException

| Tipo | Comportamento |
|------|---------------|
| Exceção genérica | Mensagem genérica enviada ao cliente (por segurança) |
| `HubException` | Mensagem completa enviada ao cliente |

---

## Configurações do Hub

```csharp
builder.Services.AddSignalR(options =>
{
    // Máximo de hubs por conexão
    options.MaximumParallelInvocationsPerClient = 10;
    
    // HabilitarDetailedErrors (apenas desenvolvimento)
    options.EnableDetailedErrors = builder.Environment.IsDevelopment();
    
    // KeepAliveInterval
    options.KeepAliveInterval = TimeSpan.FromSeconds(15);
    
    // ClientTimeoutInterval
    options.ClientTimeoutInterval = TimeSpan.FromSeconds(60);
    
    // DisableImplicitFromServicesParameters
    options.DisableImplicitFromServicesParameters = false;
});
```

---

## Checklist de Implementação

- [ ] Criar classe Hub herdando de `Hub` ou `Hub<T>`
- [ ] Registrar Hub no Program.cs com `MapHub<T>("/rota")`
- [ ] Adicionar `builder.Services.AddSignalR()`
- [ ] Implementar `OnConnectedAsync` e `OnDisconnectedAsync`
- [ ] Definir interface de cliente para strongly typed hub
- [ ] Configurar tratamento de erros
- [ ] Testar com cliente JavaScript ou .NET

---

## Próximos Documentos

- `SignalR_Client_Connect.md` - Conexão de clientes
- `SignalR_Groups_and_Users.md` - Grupos e usuários
- `SignalR_Authentication.md` - Autenticação
