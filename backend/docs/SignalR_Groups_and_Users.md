# SignalR Groups and Users - ASP.NET Core

Gerenciamento de grupos e usuários no ASP.NET Core SignalR.

---

## Usuários no SignalR

Um único usuário pode ter múltiplas conexões com o app (desktop, celular, etc.). Cada dispositivo possui uma conexão separada, mas todas estão associadas ao mesmo usuário.

### Obtendo o Identificador do Usuário

```csharp
public class TodoHub : Hub
{
    public async Task SendMessage(string message)
    {
        // Obtém o identificador do usuário da conexão atual
        var userId = Context.UserIdentifier;
        
        await Clients.All.SendAsync("ReceiveMessage", userId, message);
    }
}
```

### Enviando Mensagem para Usuário Específico

```csharp
public class TodoHub : Hub
{
    public async Task SendPrivateMessage(string targetUserId, string message)
    {
        await Clients.User(targetUserId)
            .SendAsync("ReceivePrivateMessage", Context.UserIdentifier, message);
    }
}
```

### Enviando para Múltiplos Usuários

```csharp
public class TodoHub : Hub
{
    public async Task SendNotification(List<string> userIds, string message)
    {
        await Clients.Users(userIds)
            .SendAsync("ReceiveNotification", message);
    }
}
```

### Identificador de Usuário Padrão

Por padrão, o SignalR usa `ClaimTypes.NameIdentifier` do `ClaimsPrincipal` associado à conexão. Para personalizar:

```csharp
// No Program.cs
builder.Services.AddSignalR(options =>
{
    options.ClaimsProvider = context => context.User?.Claims;
});

// Ou customizar o UserIdentifier
builder.Services.AddSignalR(options =>
{
    options.ClaimTypesByMethod["GetUserId"] = "custom_claim_type";
});
```

---

## Grupos no SignalR

Um grupo é uma coleção de conexões associadas a um nome. Grupos são a forma recomendada de enviar mensagens para conexões específicas.

### Características dos Grupos

- Uma conexão pode pertencer a múltiplos grupos
- Grupos são mantidos **em memória** (não persistidos)
- Nomes de grupos são **case-sensitive**
- Grupos **não são preservados** em reconexões

### Adicionando a um Grupo

```csharp
public class TodoHub : Hub
{
    public async Task JoinRoom(string roomName)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, roomName);
        
        await Clients.Group(roomName)
            .SendAsync("SystemMessage", $"{Context.UserIdentifier} entrou na sala");
    }
}
```

### Removendo de um Grupo

```csharp
public class TodoHub : Hub
{
    public async Task LeaveRoom(string roomName)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, roomName);
        
        await Clients.Group(roomName)
            .SendAsync("SystemMessage", $"{Context.UserIdentifier} saiu da sala");
    }
}
```

### Enviando para Grupo

```csharp
public class TodoHub : Hub
{
    public async Task SendMessageToRoom(string roomName, string message)
    {
        await Clients.Group(roomName)
            .SendAsync("ReceiveRoomMessage", Context.UserIdentifier, message);
    }
    
    public async Task SendMessageToRoomExceptSelf(string roomName, string message)
    {
        await Clients.OthersInGroup(roomName)
            .SendAsync("ReceiveRoomMessage", Context.UserIdentifier, message);
    }
}
```

### Exemplo Completo: Chat Room

```csharp
public class ChatHub : Hub
{
    public async Task JoinRoom(string roomName)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, roomName);
        
        await Clients.Group(roomName)
            .SendAsync("UserJoined", Context.UserIdentifier, roomName);
    }

    public async Task LeaveRoom(string roomName)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, roomName);
        
        await Clients.Group(roomName)
            .SendAsync("UserLeft", Context.UserIdentifier, roomName);
    }

    public async Task SendToRoom(string roomName, string message)
    {
        await Clients.Group(roomName)
            .SendAsync("ReceiveMessage", Context.UserIdentifier, message);
    }
    
    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        // Grupos são removidos automaticamente na desconexão
        // Não é necessário chamar RemoveFromGroupAsync explicitamente
        await base.OnDisconnectedAsync(exception);
    }
}
```

---

## Exemplo Prático: Todo List com Grupos

### Estrutura do Cenário

Cada usuário tem sua própria lista de tarefas. Ao criar/deletar uma tarefa, apenas o usuário autorizado é notificado.

```csharp
public class TodoHub : Hub
{
    private const string UserGroupPrefix = "user_";

    public override async Task OnConnectedAsync()
    {
        // Adiciona o usuário ao seu grupo pessoal
        var userId = Context.UserIdentifier;
        if (!string.IsNullOrEmpty(userId))
        {
            await Groups.AddToGroupAsync(
                Context.ConnectionId, 
                $"{UserGroupPrefix}{userId}");
        }
        
        await base.OnConnectedAsync();
    }

    public async Task CreateTodo(CreateTodoDto dto)
    {
        var userId = Context.UserIdentifier;
        
        // Lógica de criação...
        var todo = new TodoDto
        {
            Id = Guid.NewGuid(),
            Title = dto.Title,
            UserId = userId
        };
        
        // Envia apenas para o grupo do usuário
        await Clients.Group($"{UserGroupPrefix}{userId}")
            .SendAsync("TodoCreated", todo);
    }

    public async Task UpdateTodo(TodoDto dto)
    {
        var userId = Context.UserIdentifier;
        
        // Lógica de atualização...
        
        await Clients.Group($"{UserGroupPrefix}{userId}")
            .SendAsync("TodoUpdated", dto);
    }

    public async Task DeleteTodo(Guid todoId)
    {
        var userId = Context.UserIdentifier;
        
        // Lógica de exclusão...
        
        await Clients.Group($"{UserGroupPrefix}{userId}")
            .SendAsync("TodoDeleted", todoId);
    }
    
    public async Task BroadcastToAll(string message)
    {
        // Mensagem para todos os conectados
        await Clients.All.SendAsync("BroadcastMessage", message);
    }
}
```

---

## Groups com Strongly Typed Hubs

### Interface do Cliente

```csharp
public interface ITodoClient
{
    Task TodoCreated(TodoDto todo);
    Task TodoUpdated(TodoDto todo);
    Task TodoDeleted(Guid todoId);
    Task UserJoined(string userId);
    Task UserLeft(string userId);
}
```

### Hub Tipado

```csharp
public class TodoHub : Hub<ITodoClient>
{
    public async Task JoinTodoRoom(string roomName)
    {
        await Groups.AddToGroupAsync(Context.ConnectionId, roomName);
        await Clients.Group(roomName)
            .UserJoined(Context.UserIdentifier);
    }

    public async Task LeaveTodoRoom(string roomName)
    {
        await Groups.RemoveFromGroupAsync(Context.ConnectionId, roomName);
        await Clients.Group(roomName)
            .UserLeft(Context.UserIdentifier);
    }
}
```

---

## Padrões de Mensagens

### Pattern 1: Notification (Notificação)

```csharp
// Servidor envia notificação para todos
public async Task NotifyAll(string title, string message)
{
    await Clients.All.SendAsync("Notification", new
    {
        Title = title,
        Message = message,
        Timestamp = DateTime.UtcNow
    });
}
```

### Pattern 2: Request-Response (Solicitação-Resposta)

```csharp
// Servidor solicita dados do cliente
public async Task<string> RequestUserConfirmation(string connectionId)
{
    var result = await Clients.Client(connectionId)
        .InvokeAsync<string>("ConfirmAction", "Deseja excluir esta tarefa?");
    
    return result;
}
```

### Pattern 3: Broadcast com Filtro

```csharp
// Enviar apenas para usuários com permissão
public async Task SendAdminMessage(string message)
{
    var adminUsers = GetAdminUserIds();
    await Clients.Users(adminUsers)
        .SendAsync("AdminMessage", message);
}
```

---

## Referência Rápida

| Método | Descrição |
|--------|-----------|
| `Groups.AddToGroupAsync(connectionId, groupName)` | Adiciona conexão ao grupo |
| `Groups.RemoveFromGroupAsync(connectionId, groupName)` | Remove conexão do grupo |
| `Clients.Group(groupName)` | Todos do grupo |
| `Clients.OthersInGroup(groupName)` | Grupo exceto remetente |
| `Clients.User(userId)` | Todas as conexões do usuário |
| `Clients.Users(userIds)` | Múltiplos usuários |

---

## Cuidados Importantes

1. **Grupos não persistem**: Após reconexão, o cliente deve reassumir seu grupo
2. **Nomes case-sensitive**: `room1` ≠ `Room1`
3. **Grupos não são contados**: Não é possível obter contagem de membros
4. **Memória volátil**: Grupos não sobrevivem a restart do servidor
5. **Autenticação necessária**: Use auth para controlar quem entra nos grupos

---

## Próximos Documentos

- `SignalR_Authentication.md` - Autenticação e autorização
- `SignalR_Scaling_and_Deployment.md` - Escala com Redis/Azure
