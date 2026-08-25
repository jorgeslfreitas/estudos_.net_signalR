# Angular 21 SignalR Client - Guia Completo

Guia completo para integração do ASP.NET Core SignalR com Angular 21.

---

## Instalação

### Instalar Pacote SignalR

```bash
npm install @microsoft/signalr
```

### Instalar Protocolo MessagePack (Opcional)

```bash
npm install @microsoft/signalr-protocol-msgpack
```

---

## Modelo de Dados

### Todo Model

```typescript
// src/app/models/todo.model.ts
export interface Todo {
  id: string;
  title: string;
  description?: string;
  isCompleted: boolean;
  createdAt: string;
  updatedAt?: string;
}

export interface CreateTodo {
  title: string;
  description?: string;
}

export interface UpdateTodo {
  id: string;
  title: string;
  description?: string;
  isCompleted: boolean;
}
```

---

## SignalR Service

### Implementação Completa

```typescript
// src/app/services/signalr.service.ts
import { Injectable, OnDestroy } from '@angular/core';
import { Subject, Observable } from 'rxjs';
import * as signalR from '@microsoft/signalr';
import { Todo } from '../models/todo.model';

@Injectable({
  providedIn: 'root'
})
export class SignalrService implements OnDestroy {
  private hubConnection!: signalR.HubConnection;
  private todosSubject = new Subject<Todo[]>();
  private todoCreatedSubject = new Subject<Todo>();
  private todoUpdatedSubject = new Subject<Todo>();
  private todoDeletedSubject = new Subject<string>();
  private connectionStateSubject = new Subject<string>();
  private errorSubject = new Subject<string>();

  // Observables públicos
  public todos$ = this.todosSubject.asObservable();
  public todoCreated$ = this.todoCreatedSubject.asObservable();
  public todoUpdated$ = this.todoUpdatedSubject.asObservable();
  public todoDeleted$ = this.todoDeletedSubject.asObservable();
  public connectionState$ = this.connectionStateSubject.asObservable();
  public errors$ = this.errorSubject.asObservable();

  constructor() {}

  /**
   * Inicia a conexão com o Hub SignalR
   */
  async startConnection(token: string): Promise<void> {
    this.hubConnection = new signalR.HubConnectionBuilder()
      .withUrl('http://localhost:5000/todohub', {
        accessTokenFactory: () => token,
        // Para MessagePack:
        // .addMessageProtocol(new signalR.MessagePackHubProtocol())
      })
      .withAutomaticReconnect([0, 2000, 5000, 10000, 30000])
      .configureLogging(signalR.LogLevel.Information)
      .build();

    // Eventos de conexão
    this.hubConnection.onreconnecting(() => {
      console.log('SignalR: Reconectando...');
      this.connectionStateSubject.next('reconnecting');
    });

    this.hubConnection.onreconnected((connectionId) => {
      console.log('SignalR: Reconectado. ConnectionId:', connectionId);
      this.connectionStateSubject.next('connected');
    });

    this.hubConnection.onclose((error) => {
      console.log('SignalR: Conexão fechada', error);
      this.connectionStateSubject.next('disconnected');
    });

    // Registrar handlers de mensagens
    this.registerHandlers();

    // Iniciar conexão
    try {
      await this.hubConnection.start();
      console.log('SignalR: Conectado com sucesso');
      this.connectionStateSubject.next('connected');
    } catch (err) {
      console.error('SignalR: Erro ao conectar', err);
      this.connectionStateSubject.next('error');
      
      // Tentar reconectar após 5 segundos
      setTimeout(() => this.startConnection(token), 5000);
    }
  }

  /**
   * Registra os handlers para mensagens do servidor
   */
  private registerHandlers(): void {
    // Receber lista de todos
    this.hubConnection.on('ReceiveTodos', (todos: Todo[]) => {
      this.todosSubject.next(todos);
    });

    // Todo criado
    this.hubConnection.on('TodoCreated', (todo: Todo) => {
      this.todoCreatedSubject.next(todo);
    });

    // Todo atualizado
    this.hubConnection.on('TodoUpdated', (todo: Todo) => {
      this.todoUpdatedSubject.next(todo);
    });

    // Todo deletado
    this.hubConnection.on('TodoDeleted', (todoId: string) => {
      this.todoDeletedSubject.next(todoId);
    });

    // Erro do servidor
    this.hubConnection.on('ReceiveError', (message: string) => {
      this.errorSubject.next(message);
    });
  }

  /**
   * Cria um novo todo via SignalR
   */
  async createTodo(title: string, description?: string): Promise<void> {
    if (this.hubConnection.state === signalR.HubConnectionState.Connected) {
      await this.hubConnection.invoke('CreateTodo', { title, description });
    }
  }

  /**
   * Atualiza um todo via SignalR
   */
  async updateTodo(todo: Todo): Promise<void> {
    if (this.hubConnection.state === signalR.HubConnectionState.Connected) {
      await this.hubConnection.invoke('UpdateTodo', {
        id: todo.id,
        title: todo.title,
        description: todo.description,
        isCompleted: todo.isCompleted
      });
    }
  }

  /**
   * Deleta um todo via SignalR
   */
  async deleteTodo(todoId: string): Promise<void> {
    if (this.hubConnection.state === signalR.HubConnectionState.Connected) {
      await this.hubConnection.invoke('DeleteTodo', todoId);
    }
  }

  /**
   * Alterna o estado de conclusão de um todo
   */
  async toggleTodo(todoId: string): Promise<void> {
    if (this.hubConnection.state === signalR.HubConnectionState.Connected) {
      await this.hubConnection.invoke('ToggleTodo', todoId);
    }
  }

  /**
   * Entra em uma sala/grupo
   */
  async joinGroup(groupName: string): Promise<void> {
    if (this.hubConnection.state === signalR.HubConnectionState.Connected) {
      await this.hubConnection.invoke('JoinGroup', groupName);
    }
  }

  /**
   * Sai de uma sala/grupo
   */
  async leaveGroup(groupName: string): Promise<void> {
    if (this.hubConnection.state === signalR.HubConnectionState.Connected) {
      await this.hubConnection.invoke('LeaveGroup', groupName);
    }
  }

  /**
   * Para a conexão SignalR
   */
  async stopConnection(): Promise<void> {
    if (this.hubConnection) {
      await this.hubConnection.stop();
      this.connectionStateSubject.next('disconnected');
    }
  }

  /**
   * Verifica se está conectado
   */
  get isConnected(): boolean {
    return this.hubConnection?.state === signalR.HubConnectionState.Connected;
  }

  /**
   * Retorna o estado atual da conexão
   */
  get connectionState(): signalR.HubConnectionState | undefined {
    return this.hubConnection?.state;
  }

  ngOnDestroy(): void {
    this.stopConnection();
  }
}
```

---

## Componente Todo List

### Implementação Completa

```typescript
// src/app/components/todo-list/todo-list.component.ts
import { Component, OnInit, OnDestroy } from '@angular/core';
import { CommonModule } from '@angular/common';
import { FormsModule } from '@angular/forms';
import { Subject, takeUntil } from 'rxjs';
import { SignalrService } from '../../services/signalr.service';
import { Todo, CreateTodo } from '../../models/todo.model';

@Component({
  selector: 'app-todo-list',
  standalone: true,
  imports: [CommonModule, FormsModule],
  templateUrl: './todo-list.component.html',
  styleUrls: ['./todo-list.component.scss']
})
export class TodoListComponent implements OnInit, OnDestroy {
  todos: Todo[] = [];
  newTodoTitle = '';
  newTodoDescription = '';
  connectionState = 'disconnected';
  error = '';
  
  private destroy$ = new Subject<void>();

  constructor(private signalrService: SignalrService) {}

  ngOnInit(): void {
    // Inscrever nos eventos do SignalR
    this.signalrService.todos$
      .pipe(takeUntil(this.destroy$))
      .subscribe(todos => {
        this.todos = todos;
      });

    this.signalrService.todoCreated$
      .pipe(takeUntil(this.destroy$))
      .subscribe(todo => {
        this.todos.unshift(todo);
      });

    this.signalrService.todoUpdated$
      .pipe(takeUntil(this.destroy$))
      .subscribe(todo => {
        const index = this.todos.findIndex(t => t.id === todo.id);
        if (index !== -1) {
          this.todos[index] = todo;
        }
      });

    this.signalrService.todoDeleted$
      .pipe(takeUntil(this.destroy$))
      .subscribe(todoId => {
        this.todos = this.todos.filter(t => t.id !== todoId);
      });

    this.signalrService.connectionState$
      .pipe(takeUntil(this.destroy$))
      .subscribe(state => {
        this.connectionState = state;
      });

    this.signalrService.errors$
      .pipe(takeUntil(this.destroy$))
      .subscribe(error => {
        this.error = error;
        setTimeout(() => this.error = '', 3000);
      });

    // Conectar ao SignalR
    this.connect();
  }

  async connect(): Promise<void> {
    const token = localStorage.getItem('auth_token') || '';
    await this.signalrService.startConnection(token);
  }

  async addTodo(): Promise<void> {
    if (!this.newTodoTitle.trim()) return;

    await this.signalrService.createTodo(
      this.newTodoTitle,
      this.newTodoDescription || undefined
    );

    this.newTodoTitle = '';
    this.newTodoDescription = '';
  }

  async toggleTodo(todo: Todo): Promise<void> {
    await this.signalrService.toggleTodo(todo.id);
  }

  async deleteTodo(todoId: string): Promise<void> {
    if (confirm('Tem certeza que deseja excluir?')) {
      await this.signalrService.deleteTodo(todoId);
    }
  }

  async editTodo(todo: Todo): Promise<void> {
    const newTitle = prompt('Novo título:', todo.title);
    if (newTitle !== null && newTitle.trim()) {
      await this.signalrService.updateTodo({
        ...todo,
        title: newTitle
      });
    }
  }

  get completedCount(): number {
    return this.todos.filter(t => t.isCompleted).length;
  }

  get pendingCount(): number {
    return this.todos.filter(t => !t.isCompleted).length;
  }

  ngOnDestroy(): void {
    this.destroy$.next();
    this.destroy$.complete();
  }
}
```

### Template

```html
<!-- src/app/components/todo-list/todo-list.component.html -->
<div class="todo-container">
  <!-- Status da Conexão -->
  <div class="connection-status" [class]="connectionState">
    <span class="status-dot"></span>
    <span>{{ getConnectionText() }}</span>
  </div>

  <!-- Erro -->
  @if (error) {
    <div class="error-message">
      {{ error }}
    </div>
  }

  <!-- Formulário de Criação -->
  <div class="todo-form">
    <input
      type="text"
      [(ngModel)]="newTodoTitle"
      placeholder="Nova tarefa..."
      (keyup.enter)="addTodo()"
      class="todo-input"
    />
    <input
      type="text"
      [(ngModel)]="newTodoDescription"
      placeholder="Descrição (opcional)"
      (keyup.enter)="addTodo()"
      class="todo-input description"
    />
    <button (click)="addTodo()" class="btn-add" [disabled]="!newTodoTitle.trim()">
      Adicionar
    </button>
  </div>

  <!-- Estatísticas -->
  <div class="stats">
    <span>Total: {{ todos.length }}</span>
    <span>Pendentes: {{ pendingCount }}</span>
    <span>Concluídas: {{ completedCount }}</span>
  </div>

  <!-- Lista de Todos -->
  <div class="todo-list">
    @for (todo of todos; track todo.id) {
      <div class="todo-item" [class.completed]="todo.isCompleted">
        <input
          type="checkbox"
          [checked]="todo.isCompleted"
          (change)="toggleTodo(todo)"
          class="todo-checkbox"
        />
        
        <div class="todo-content">
          <span class="todo-title">{{ todo.title }}</span>
          @if (todo.description) {
            <span class="todo-description">{{ todo.description }}</span>
          }
          <span class="todo-date">
            {{ todo.createdAt | date:'dd/MM/yyyy HH:mm' }}
          </span>
        </div>

        <div class="todo-actions">
          <button (click)="editTodo(todo)" class="btn-edit" title="Editar">
            ✏️
          </button>
          <button (click)="deleteTodo(todo.id)" class="btn-delete" title="Excluir">
            🗑️
          </button>
        </div>
      </div>
    } @empty {
      <div class="empty-state">
        <p>Nenhuma tarefa encontrada</p>
        <p>Adicione uma nova tarefa acima</p>
      </div>
    }
  </div>
</div>
```

### Estilos

```scss
// src/app/components/todo-list/todo-list.component.scss
.todo-container {
  max-width: 600px;
  margin: 0 auto;
  padding: 20px;
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
}

.connection-status {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 8px 12px;
  border-radius: 6px;
  margin-bottom: 16px;
  font-size: 14px;

  &.connected {
    background-color: #d4edda;
    color: #155724;
  }

  &.reconnecting {
    background-color: #fff3cd;
    color: #856404;
  }

  &.disconnected, &.error {
    background-color: #f8d7da;
    color: #721c24;
  }

  .status-dot {
    width: 8px;
    height: 8px;
    border-radius: 50%;
    background-color: currentColor;
  }
}

.error-message {
  background-color: #f8d7da;
  color: #721c24;
  padding: 12px;
  border-radius: 6px;
  margin-bottom: 16px;
}

.todo-form {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-bottom: 16px;

  .todo-input {
    padding: 12px;
    border: 1px solid #ddd;
    border-radius: 6px;
    font-size: 16px;

    &.description {
      font-size: 14px;
      color: #666;
    }
  }

  .btn-add {
    padding: 12px;
    background-color: #007bff;
    color: white;
    border: none;
    border-radius: 6px;
    font-size: 16px;
    cursor: pointer;

    &:hover:not(:disabled) {
      background-color: #0056b3;
    }

    &:disabled {
      background-color: #ccc;
      cursor: not-allowed;
    }
  }
}

.stats {
  display: flex;
  gap: 16px;
  margin-bottom: 16px;
  font-size: 14px;
  color: #666;
}

.todo-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.todo-item {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 12px;
  background-color: #f8f9fa;
  border-radius: 6px;
  transition: background-color 0.2s;

  &:hover {
    background-color: #e9ecef;
  }

  &.completed {
    opacity: 0.7;

    .todo-title {
      text-decoration: line-through;
      color: #666;
    }
  }

  .todo-checkbox {
    width: 20px;
    height: 20px;
    cursor: pointer;
  }

  .todo-content {
    flex: 1;
    display: flex;
    flex-direction: column;
    gap: 4px;

    .todo-title {
      font-size: 16px;
      font-weight: 500;
    }

    .todo-description {
      font-size: 14px;
      color: #666;
    }

    .todo-date {
      font-size: 12px;
      color: #999;
    }
  }

  .todo-actions {
    display: flex;
    gap: 8px;

    button {
      padding: 6px;
      border: none;
      border-radius: 4px;
      cursor: pointer;
      background: transparent;
      font-size: 16px;

      &:hover {
        background-color: #dee2e6;
      }
    }
  }
}

.empty-state {
  text-align: center;
  padding: 40px;
  color: #666;

  p:first-child {
    font-size: 18px;
    margin-bottom: 8px;
  }
}
```

---

## Autenticação com JWT

### Interceptor HTTP

```typescript
// src/app/interceptors/auth.interceptor.ts
import { HttpInterceptorFn } from '@angular/common/http';

export const authInterceptor: HttpInterceptorFn = (req, next) => {
  const token = localStorage.getItem('auth_token');
  
  if (token) {
    const cloned = req.clone({
      setHeaders: {
        Authorization: `Bearer ${token}`
      }
    });
    return next(cloned);
  }
  
  return next(req);
};
```

### Configuração no App Config

```typescript
// src/app/app.config.ts
import { ApplicationConfig, provideZoneChangeDetection } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { routes } from './app.routes';
import { authInterceptor } from './interceptors/auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideZoneChangeDetection({ eventCoalescing: true }),
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor]))
  ]
};
```

### Serviço de Autenticação

```typescript
// src/app/services/auth.service.ts
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Observable, tap } from 'rxjs';

@Injectable({
  providedIn: 'root'
})
export class AuthService {
  private apiUrl = 'http://localhost:5000/api/auth';

  constructor(private http: HttpClient) {}

  login(email: string, password: string): Observable<{ token: string }> {
    return this.http.post<{ token: string }>(`${this.apiUrl}/login`, {
      email,
      password
    }).pipe(
      tap(response => {
        localStorage.setItem('auth_token', response.token);
      })
    );
  }

  logout(): void {
    localStorage.removeItem('auth_token');
  }

  get token(): string | null {
    return localStorage.getItem('auth_token');
  }

  get isAuthenticated(): boolean {
    return !!this.token;
  }
}
```

---

## Reconnecção Automática

### Configuração Avançada

```typescript
// Reconnecção com política personalizada
this.hubConnection = new signalR.HubConnectionBuilder()
  .withUrl('http://localhost:5000/todohub', {
    accessTokenFactory: () => this.getToken()
  })
  .withAutomaticReconnect({
    nextRetryDelayInMilliseconds: (retryContext) => {
      if (retryContext.elapsedMilliseconds < 60000) {
        // primeiros 60 segundos: reconnect aleatório
        return Math.random() * 5000;
      } else if (retryContext.elapsedMilliseconds < 300000) {
        // de 1 a 5 minutos: a cada 10 segundos
        return 10000;
      } else {
        // após 5 minutos: parar reconexão
        return null;
      }
    }
  })
  .build();
```

### Tratamento de Estados

```typescript
// Estados da conexão
this.hubConnection.onreconnecting(() => {
  this.connectionState = 'reconnecting';
  this.showNotification('Conexão perdida. Reconectando...', 'warning');
});

this.hubConnection.onreconnected((connectionId) => {
  this.connectionState = 'connected';
  this.showNotification('Conexão restabelecida!', 'success');
  
  // Re-entrar em grupos se necessário
  this.rejoinGroups();
});

this.hubConnection.onclose((error) => {
  this.connectionState = 'disconnected';
  if (error) {
    this.showNotification('Conexão fechada. Tentando reconectar...', 'error');
  }
});
```

---

## Testes

### Teste do SignalR Service

```typescript
// src/app/services/signalr.service.spec.ts
import { TestBed } from '@angular/core/testing';
import { SignalrService } from './signalr.service';

describe('SignalrService', () => {
  let service: SignalrService;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(SignalrService);
  });

  it('should be created', () => {
    expect(service).toBeTruthy();
  });

  it('should not be connected initially', () => {
    expect(service.isConnected).toBeFalse();
  });
});
```

### Teste do Componente

```typescript
// src/app/components/todo-list/todo-list.component.spec.ts
import { ComponentFixture, TestBed } from '@angular/core/testing';
import { TodoListComponent } from './todo-list.component';
import { SignalrService } from '../../services/signalr.service';
import { of } from 'rxjs';

describe('TodoListComponent', () => {
  let component: TodoListComponent;
  let fixture: ComponentFixture<TodoListComponent>;
  let signalrServiceSpy: jasmine.SpyObj<SignalrService>;

  beforeEach(async () => {
    const spy = jasmine.createSpyObj('SignalrService', [
      'startConnection',
      'createTodo',
      'deleteTodo',
      'toggleTodo'
    ], {
      todos$: of([]),
      todoCreated$: of(),
      todoUpdated$: of(),
      todoDeleted$: of(),
      connectionState$: of('connected'),
      errors$: of()
    });

    await TestBed.configureTestingModule({
      imports: [TodoListComponent],
      providers: [
        { provide: SignalrService, useValue: spy }
      ]
    }).compileComponents();

    fixture = TestBed.createComponent(TodoListComponent);
    component = fixture.componentInstance;
    signalrServiceSpy = TestBed.inject(SignalrService) as jasmine.SpyObj<SignalrService>;
    fixture.detectChanges();
  });

  it('should create', () => {
    expect(component).toBeTruthy();
  });

  it('should call createTodo on signalrService', async () => {
    component.newTodoTitle = 'Test Todo';
    await component.addTodo();
    expect(signalrServiceSpy.createTodo).toHaveBeenCalledWith('Test Todo', undefined);
  });
});
```

---

## Referência Rápida

### Métodos do Hub (Client → Server)

| Método | Parâmetros | Descrição |
|--------|------------|-----------|
| `CreateTodo` | `{ title, description }` | Cria novo todo |
| `UpdateTodo` | `{ id, title, description, isCompleted }` | Atualiza todo |
| `DeleteTodo` | `todoId: string` | Deleta todo |
| `ToggleTodo` | `todoId: string` | Alterna conclusão |
| `JoinGroup` | `groupName: string` | Entra em grupo |
| `LeaveGroup` | `groupName: string` | Sai de grupo |

### Eventos do Hub (Server → Client)

| Evento | Dados | Descrição |
|--------|-------|-----------|
| `ReceiveTodos` | `Todo[]` | Lista completa de todos |
| `TodoCreated` | `Todo` | Novo todo criado |
| `TodoUpdated` | `Todo` | Todo atualizado |
| `TodoDeleted` | `string` (id) | Todo deletado |
| `ReceiveError` | `string` | Mensagem de erro |

### Estados da Conexão

| Estado | Descrição |
|--------|-----------|
| `Connected` | Conectado ao servidor |
| `Reconnecting` | Tentando reconectar |
| `Disconnected` | Desconectado |
| `Error` | Erro na conexão |

---

## Checklist de Implementação

- [ ] Instalar pacote `@microsoft/signalr`
- [ ] Criar modelo de dados TypeScript
- [ ] Criar SignalR service com gerenciamento de estado
- [ ] Criar componente de lista com formulário
- [ ] Configurar reconnecção automática
- [ ] Implementar tratamento de erros
- [ ] Configurar autenticação JWT
- [ ] Adicionar estilos e responsividade
- [ ] Criar testes unitários
- [ ] Testar fluxo completo CRUD em tempo real
