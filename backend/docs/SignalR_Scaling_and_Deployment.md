# SignalR Scaling and Deployment - ASP.NET Core

Estratégias de escala e deploy para aplicações ASP.NET Core SignalR.

---

## Desafios de Escala

Quando executando múltiplas instâncias do servidor SignalR (load balancer), os clientes podem estar conectados a instâncias diferentes, impedindo a comunicação entre eles.

```
┌──────────┐
│ Cliente 1 │──┐
└──────────┘  │   ┌──────────────┐
              ├──►│ Servidor 1   │ ← Clientes 1 e 3 aqui
┌──────────┐  │   └──────────────┘
│ Cliente 2 │──┤
└──────────┘  │   ┌──────────────┐
              ├──►│ Servidor 2   │ ← Clientes 2 e 4 aqui
┌──────────┐  │   └──────────────┘
│ Cliente 3 │──┤
└──────────┘  │
              │   ❌ Mensagem de Cliente 1 não chega ao Cliente 2
┌──────────┐  │
│ Cliente 4 │──┘
└──────────┘
```

---

## Soluções de Escala

### 1. Azure SignalR Service (Recomendado)

Serviço gerenciado da Azure que resolve todos os problemas de escala automaticamente.

**Instalação:**

```bash
dotnet add package Microsoft.Azure.SignalR
```

**Configuração no Program.cs:**

```csharp
builder.Services.AddSignalR()
    .AddAzureSignalR(builder.Configuration["Azure:SignalR:ConnectionString"]!);
```

**appsettings.json:**

```json
{
  "Azure": {
    "SignalR": {
      "ConnectionString": "Endpoint=https://xxx.service.signalr.net;AccessKey=xxx;Version=1.0;"
    }
  }
}
```

**Vantagens:**
- Gerenciado pela Azure (sem infraestrutura)
- Escala automática
- Suporte a múltiplos hubs
- Integração com Azure Functions

---

### 2. Redis Backplane

Distribui mensagens entre múltiplos servidores usando Redis como canal de pub/sub.

**Instalação:**

```bash
dotnet add package Microsoft.AspNetCore.SignalR.StackExchangeRedis
```

**Configuração no Program.cs:**

```csharp
using StackExchange.Redis;

builder.Services.AddSignalR()
    .AddStackExchangeRedis(builder.Configuration["Redis:ConnectionString"]!);
```

**appsettings.json:**

```json
{
  "Redis": {
    "ConnectionString": "localhost:6379"
  }
}
```

**Configuração com Conexão Customizada:**

```csharp
using StackExchange.Redis;

builder.Services.AddSignalR()
    .AddStackExchangeRedis(options =>
    {
        options.ConnectionFactory = async writer =>
        {
            var config = new ConfigurationOptions
            {
                AbortOnConnectFail = false
            };
            config.EndPoints.Add("localhost", 6379);
            config.SetDefaultPorts();
            
            var connection = await ConnectionMultiplexer.ConnectAsync(config, writer);
            
            connection.ConnectionFailed += (_, e) =>
            {
                Console.WriteLine("Conexão com Redis falhou.");
            };

            if (!connection.IsConnected)
            {
                Console.WriteLine("Não conectou ao Redis.");
            }

            return connection;
        };
    });
```

**Arquitetura com Redis Backplane:**

```
┌──────────┐     ┌──────────┐
│ Cliente 1 │     │ Cliente 2 │
└─────┬────┘     └─────┬────┘
      │                │
┌─────▼────┐     ┌─────▼────┐
│ Servidor 1│     │ Servidor 2│
└─────┬────┘     └─────┬────┘
      │                │
      └───────┬────────┘
              │
       ┌──────▼──────┐
       │    Redis     │
       │  (pub/sub)   │
       └──────────────┘
```

---

### 3. sticky Sessions (Load Balancer)

Configurar o load balancer para manter o cliente na mesma instância.

**Configuração Nginx:**

```nginx
upstream signalr {
    ip_hash;  # Sticky sessions por IP
    server localhost:5001;
    server localhost:5002;
}

server {
    listen 80;
    
    location /todohub {
        proxy_pass http://signalr;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

---

## Configuração para Produção

### Program.cs Completo

```csharp
using System.Text;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.AspNetCore.SignalR;
using Microsoft.IdentityModel.Tokens;
using TodoList.Api.Hubs;

var builder = WebApplication.CreateBuilder(args);

// Serviços
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Autenticação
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

// SignalR com Redis (produção)
var redisConnection = builder.Configuration["Redis:ConnectionString"];
if (!string.IsNullOrEmpty(redisConnection))
{
    builder.Services.AddSignalR()
        .AddStackExchangeRedis(redisConnection)
        .AddMessagePackProtocol();
}
else
{
    builder.Services.AddSignalR()
        .AddMessagePackProtocol();
}

// CORS
builder.Services.AddCors(options =>
{
    options.AddPolicy("SignalRPolicy", policy =>
    {
        policy
            .WithOrigins(
                builder.Configuration["Cors:Origins"]?.Split(',') 
                ?? new[] { "http://localhost:4200" })
            .AllowAnyHeader()
            .AllowAnyMethod()
            .AllowCredentials();
    });
});

var app = builder.Build();

// Middleware
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseCors("SignalRPolicy");
app.UseAuthentication();
app.UseAuthorization();

app.MapControllers();
app.MapHub<TodoHub>("/todohub");

app.Run();
```

---

## Health Checks para SignalR

### Configuração

```csharp
builder.Services.AddHealthChecks()
    .AddRedis(builder.Configuration["Redis:ConnectionString"]!, name: "redis");

app.MapHealthChecks("/health");
```

### Verificação de Saúde

```csharp
public class TodoHub : Hub
{
    [AllowAnonymous]
    public async Task Ping()
    {
        await Clients.Caller.SendAsync("Pong", DateTime.UtcNow);
    }
}
```

---

## Logging e Diagnósticos

### Configuração de Log

```csharp
builder.Logging.AddSignalR();
```

### Logs de Conexão

```csharp
public class TodoHub : Hub
{
    private readonly ILogger<TodoHub> _logger;

    public TodoHub(ILogger<TodoHub> logger)
    {
        _logger = logger;
    }

    public override async Task OnConnectedAsync()
    {
        _logger.LogInformation(
            "Cliente conectado: {ConnectionId}, Usuário: {UserId}",
            Context.ConnectionId,
            Context.UserIdentifier);
        
        await base.OnConnectedAsync();
    }

    public override async Task OnDisconnectedAsync(Exception? exception)
    {
        if (exception != null)
        {
            _logger.LogWarning(exception,
                "Cliente desconectado com erro: {ConnectionId}",
                Context.ConnectionId);
        }
        else
        {
            _logger.LogInformation(
                "Cliente desconectado: {ConnectionId}",
                Context.ConnectionId);
        }
        
        await base.OnDisconnectedAsync(exception);
    }
}
```

### Distributed Tracing

```csharp
// No Program.cs
builder.Services.AddOpenTelemetry()
    .WithTracing(tracing =>
    {
        tracing.AddAspNetCoreInstrumentation()
            .AddSignalRInstrumentation();
    });
```

---

## Publicação

### Publicação para Azure App Service

```bash
dotnet publish -c Release -o ./publish

# Copiar para Azure
az webapp deploy --resource-group myRG --name myApp --src-path ./publish --type zip
```

### Publicação Docker

```dockerfile
FROM mcr.microsoft.com/dotnet/aspnet:8.0 AS base
WORKDIR /app
EXPOSE 80
EXPOSE 443

FROM mcr.microsoft.com/dotnet/sdk:8.0 AS build
WORKDIR /src
COPY ["TodoList.Api/TodoList.Api.csproj", "TodoList.Api/"]
RUN dotnet restore "TodoList.Api/TodoList.Api.csproj"
COPY . .
RUN dotnet publish "TodoList.Api/TodoList.Api.csproj" -c Release -o /app/publish

FROM base AS final
WORKDIR /app
COPY --from=build /app/publish .
ENTRYPOINT ["dotnet", "TodoList.Api.dll"]
```

### docker-compose.yml

```yaml
version: '3.8'

services:
  api:
    build: .
    ports:
      - "5000:80"
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - Redis__ConnectionString=redis:6379
      - JWT__Key=your-secret-key-min-32-chars
    depends_on:
      - redis

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"
    volumes:
      - redis-data:/data

volumes:
  redis-data:
```

---

## Monitoramento

### Métricas Essenciais

| Métrica | Descrição | Ferramenta |
|---------|-----------|------------|
| Conexões ativas | Total de conexões simultâneas | Application Insights |
| Mensagens enviadas/sec | Throughput de mensagens | Prometheus |
| Latência de entrega | Tempo de entrega | Application Insights |
| Erros de conexão | Falhas de conexão | Logs |
| Uso de Redis | Memória e CPU do Redis | Redis Monitor |

---

## Checklist de Produção

- [ ] Configurar autenticação JWT
- [ ] Configurar CORS adequado
- [ ] Configurar Redis ou Azure SignalR
- [ ] Adicionar logging estruturado
- [ ] Configurar health checks
- [ ] Implementar graceful shutdown
- [ ] Configurar HTTPS
- [ ] Testar reconexão automática
- [ ] Monitorar métricas
- [ ] Configurar rate limiting

---

## Referência Rápida

| Serviço | Quando Usar |
|---------|-------------|
| Azure SignalR | Produção, sem gerenciar infra |
| Redis Backplane | Controle total, infra própria |
| Sticky Sessions | Ambientes simples, poucos servidores |

---

## Próximo Documento

- `SignalR_Todo_Project_Guide.md` - Guia completo do projeto Todo List
