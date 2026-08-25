# SignalR Fundamentals - ASP.NET Core

Visão completa dos fundamentos do ASP.NET Core SignalR para comunicação em tempo real.

---

## O que é SignalR?

ASP.NET Core SignalR é uma biblioteca open-source que simplifica a adição de funcionalidades web em tempo real em aplicações. Permite que o código do servidor envie conteúdo para clientes instantaneamente, sem necessidade de polling manual.

### Casos de Uso

| Cenário | Exemplos |
|---------|----------|
| Atualizações de alta frequência | Gaming, Redes sociais, Leilões, Mapas, GPS |
| Dashboards e monitoramento | Dashboards de empresa, Vendas em tempo real |
| Aplicações colaborativas | Whiteboard, Software de reunião |
| Notificações | Chat, Email, Jogos, Alertas de viagem |

---

## Arquitetura

```
┌─────────────────────────────────────────────────┐
│                   CLIENTE                        │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐      │
│  │   Web    │  │  Mobile  │  │  .NET    │      │
│  │ Browser  │  │   App    │  │  Client  │      │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘      │
│       │              │              │            │
└───────┼──────────────┼──────────────┼────────────┘
        │              │              │
   ┌────▼──────────────▼──────────────▼────┐
   │         Transport Layer               │
   │  ┌─────────┐ ┌──────────┐ ┌────────┐ │
   │  │WebSocket│ │Server-Sent│ │  Long  │ │
   │  │         │ │  Events   │ │Polling │ │
   │  └─────────┘ └──────────┘ └────────┘ │
   └────────────────┬──────────────────────┘
                    │
   ┌────────────────▼──────────────────────┐
   │              SignalR Hub               │
   │                                        │
   │  ┌──────────────────────────────────┐  │
   │  │  Hub Class (Server-side)         │  │
   │  │  - Métodos públicos              │  │
   │  │  - OnConnectedAsync              │  │
   │  │  - OnDisconnectedAsync           │  │
   │  └──────────────────────────────────┘  │
   └────────────────────────────────────────┘
```

---

## Transportes

O SignalR suporta as seguintes técnicas para comunicação em tempo real, com fallback automático:

| Transporte | Descrição | Performance |
|------------|-----------|-------------|
| **WebSockets** | Conexão bidirecional via WebSocket API | Melhor |
| **Server-Sent Events (SSE)** | Fluxo unidirecional do servidor para o cliente | Boa |
| **Long Polling** | Requisição HTTP que aguarda resposta do servidor | Aceitável |

### Ordem de Prioridade

```
1. WebSockets (preferido)
2. Server-Sent Events (fallback)
3. Long Polling (último recurso)
```

O SignalR escolhe automaticamente o melhor transporte disponível entre servidor e cliente.

---

## Hub (Centro de Comunicação)

Um Hub é um pipeline de alto nível que clientes e servidores usam para chamar métodos entre si. O SignalR gerencia automaticamente o dispatching entre limites de máquina.

### Características

- **Bidirecional**: Servidor e cliente podem chamar métodos um do outro
- **Strongly Typed**: Suporte a interfaces tipadas para verificação em tempo de compilação
- **Transient**: Cada chamada de método é executada em uma nova instância do Hub
- **Protocolos**: Suporta JSON (padrão) e MessagePack (binário)

### Ciclo de Vida do Hub

```
┌──────────────┐
│ Conexão      │
│ Estabelecida │
└──────┬───────┘
       │
       ▼
┌──────────────┐     ┌──────────────┐
│ OnConnected  │────►│ Métodos      │
│ Async        │     │ Públicos     │
└──────────────┘     └──────┬───────┘
                            │
                            ▼
                     ┌──────────────┐
                     │ OnDisconnected│
                     │ Async         │
                     └──────────────┘
```

---

## Protocolos de Mensagem

### JSON Protocol (Padrão)

Protocolo baseado em texto, legível e fácil de debugar.

```json
{
  "type": 1,
  "target": "ReceiveMessage",
  "arguments": ["user1", "Hello World"]
}
```

### MessagePack Protocol

Protocolo binário que gera mensagens menores que JSON.

**Instalação no servidor:**

```bash
dotnet add package Microsoft.AspNetCore.SignalR.Protocols.MessagePack
```

**Configuração:**

```csharp
builder.Services.AddSignalR()
    .AddMessagePackProtocol();
```

**Instalação no cliente JavaScript:**

```bash
npm install @microsoft/signalr-protocol-msgpack
```

---

## Estrutura de Projeto

```
TodoList.SignalR/
├── src/
│   ├── TodoList.Api/              # Projeto ASP.NET Core
│   │   ├── Controllers/
│   │   ├── Hubs/                  # ← Hubs SignalR aqui
│   │   ├── Extensions/            # Configuração DI
│   │   ├── Middleware/
│   │   └── Program.cs
│   ├── TodoList.Application/      # Lógica de negócio
│   │   ├── DTOs/
│   │   ├── UseCases/
│   │   └── Interfaces/
│   ├── TodoList.Domain/           # Entidades
│   │   ├── Entities/
│   │   └── Interfaces/
│   └── TodoList.Infrastructure/   # Acesso a dados
│       ├── Data/
│       └── Repositories/
└── tests/
```

---

## Pacotes NuGet Essenciais

| Pacote | Propósito |
|--------|-----------|
| `Microsoft.AspNetCore.SignalR` | Core do SignalR (já incluído no framework) |
| `Microsoft.AspNetCore.SignalR.Protocols.MessagePack` | Protocolo MessagePack |
| `Microsoft.AspNetCore.SignalR.Client` | Cliente .NET |
| `Microsoft.AspNetCore.Authentication.JwtBearer` | Autenticação JWT |

---

## Comandos de Setup

```bash
# Criar projeto Web API com SignalR
dotnet new webapi -n TodoList.Api

# Adicionar pacote SignalR (se necessário para projetos mais antigos)
dotnet add package Microsoft.AspNetCore.SignalR.Core

# Adicionar protocolo MessagePack
dotnet add package Microsoft.AspNetCore.SignalR.Protocols.MessagePack
```

---

## Comparação com Outras Tecnologias

| Feature | SignalR | WebSockets puro | gRPC Streaming |
|---------|---------|-----------------|----------------|
| Fallback automático | Sim | Não | Não |
| Groups/Rooms | Built-in | Não | Não |
| Reconnecção | Automática | Manual | Manual |
| Load balancing | Suportado | Complexo | Suportado |
| Protocolo | JSON/MessagePack | Customizado | Protobuf |
| Ecossistema | ASP.NET Core nativo | Universal | ASP.NET Core |

---

## Referências

- [Documentação oficial ASP.NET Core SignalR](https://learn.microsoft.com/aspnet/core/signalr/introduction)
- [Repositório GitHub do SignalR](https://github.com/dotnet/AspNetCore/tree/main/src/SignalR)
- [Hub Protocol Specification](https://github.com/dotnet/aspnetcore/blob/main/src/SignalR/docs/specs/HubProtocol.md)

---

## Próximos Documentos

- `SignalR_Hub_Implementation.md` - Como criar e configurar Hubs
- `SignalR_Client_Connect.md` - Conexão de clientes (JavaScript/Angular)
- `SignalR_Groups_and_Users.md` - Gerenciamento de grupos e usuários
- `SignalR_Authentication.md` - Autenticação e autorização
- `SignalR_Scaling_and_Deployment.md` - Escala e deploy
