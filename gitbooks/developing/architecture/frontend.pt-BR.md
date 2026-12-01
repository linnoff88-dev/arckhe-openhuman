> 🇧🇷 Traduçêo pt-BR. Original: [frontend.md](frontend.md)

---
description: >-
  O frontend React + Vite (`app/src/`) — arquitetura, state, services,
  providers, routing, components, hooks.
icon: browsers
---

# Frontend (app/src/)

A UI desktop do OpenHuman: uma árvore Vite + React 19 sob `app/src/` (Yarn workspace `openhuman-app`). Usa Redux Toolkit com persistência para session state, fala com o backend via REST + Socket.io, e chama o Rust core sidecar via JSON-RPC (`coreRpcClient` / Tauri `core_rpc_relay`). Lógica pesada mora no core, nêo aqui.

Esta é uma referência consolidada única. Use o table of contents acima (ou o outline do seu reader) para pular entre seções.

## Quick reference

| Seçêo                                                | Cobre                                          |
| ---------------------------------------------------- | ---------------------------------------------- |
| [Architecture](frontend.md#architecture-overview)    | Provider chain, build, layout, convenções     |
| [State Management](frontend.md#state-management)     | Redux Toolkit slices, selectors, persistence  |
| [Services Layer](frontend.md#services-layer)         | `apiClient`, `socketService`, `coreRpcClient` |
| [Providers](frontend.md#providers)                   | `User`, `Socket`, `AI`, `Skill` providers     |
| [Pages & Routing](frontend.md#pages-routing)         | `HashRouter`, route guards, main routes       |
| [Components](frontend.md#components)                 | Padrões de componente UI / settings           |
| [Hooks & Utilities](frontend.md#hooks-utilities)     | Shared hooks, helpers, config                 |

## Scale

| Métrica                                  | Valor                                                                    |
| ---------------------------------------- | ------------------------------------------------------------------------ |
| Arquivos TypeScript / TSX sob `app/src/` | \~285 (`find app/src -name '*.ts' -o -name '*.tsx' \| wc -l` para refresh) |
| Test runner                              | Vitest (`app/test/vitest.config.ts`)                                     |

## Layout de diretório

```
app/src/
├── App.tsx                 # Provider chain + HashRouter shell
├── AppRoutes.tsx           # Route table + guards
├── main.tsx                # Entry (Sentry, store, styles)
├── store/                  # Redux slices e selectors
├── providers/              # UserProvider, SocketProvider, AIProvider, SkillProvider
├── services/               # apiClient, socketService, coreRpcClient, api/*
├── lib/                    # AI loaders, MCP helpers, skills sync etc.
├── pages/                  # Telas route-level
├── components/             # UI compartilhada
├── hooks/                  # Hooks do app
├── utils/                  # Config, Tauri helpers, routing utilities
└── assets/                 # Icons e assets estáticos
```

## Architecture overview

### System architecture

A UI desktop do OpenHuman é um app **React 19** (`app/src/`) que:

* Usa **Redux Toolkit** com persistência para state relacionado a session
* Conecta ao backend com **REST** (`apiClient`) e **Socket.io** (`socketService`)
* Chama o processo **Rust core** via HTTP via **`coreRpcClient`** / Tauri **`core_rpc_relay`** (métodos JSON-RPC implementados em `src/arckhe-openhuman/` na raiz do repo, expostos via `core_server`)
* Carrega **AI prompts** de `src/arckhe-openhuman/agent/prompts` bundled (raiz do repo) e de Tauri **`ai_get_config`** quando empacotado
* Usa uma camada helper **MCP-style minimal** sob `lib/mcp/` (transport, validation) — nêo um in-repo Telegram MCP tool bundle grande

### Entry points

| Arquivo                 | Propósito                                                                            |
| ----------------------- | ------------------------------------------------------------------------------------ |
| `app/src/main.tsx`      | React root, Sentry boundary, store, global styles                                    |
| `app/src/App.tsx`       | Provider chain: Redux → PersistGate → User → Socket → AI → Skill → Router            |
| `app/src/AppRoutes.tsx` | Routes `HashRouter`, `ProtectedRoute` / `PublicRoute`, gates de onboarding e mnemonic |

### Provider chain

```
Redux Provider
  └─ PersistGate
      └─ UserProvider
          └─ SocketProvider
              └─ AIProvider
                  └─ SkillProvider
                      └─ HashRouter
                          └─ AppRoutes (pages + settings)
```

**Por que esta ordem**

1. Redux é outermost para `useAppSelector` / dispatch em todo lugar.
2. `PersistGate` rehidrata slices persistidas antes de children assumirem auth estável.
3. `SocketProvider` usa o auth token para Socket.io.
4. `AIProvider` / `SkillProvider` envolvem features que dependem de socket e store state.
5. `HashRouter` fornece navegaçêo para todas as routes.

### Module relationships (simplificado)

```
App.tsx
  ├─ Redux store + persistor
  ├─ UserProvider — user profile / workspace context
  ├─ SocketProvider — conecta socketService quando token presente
  ├─ AIProvider — coordenaçêo de AI session / memory client
  ├─ SkillProvider — catálogo e sync de skills
  └─ AppRoutes
       ├─ PublicRoute — ex.: Welcome em `/`
       ├─ ProtectedRoute — onboarding, home, skills, settings, …
       └─ DefaultRedirect — usuários nêo autenticados
```

### Services layer (conceitual)

```
services/
  ├─ apiClient        → REST para URL resolvida em runtime via `services/backendUrl#getBackendUrl`
  ├─ backendUrl       → Chama `openhuman.config_resolve_api_url`; cai para VITE_BACKEND_URL apenas fora do Tauri
  ├─ socketService    → Socket.io; realtime + MCP-style envelopes
  └─ coreRpcClient    → HTTP para openhuman core local (JSON-RPC), usado com Tauri relay
```

#### Precedência de runtime config

O app desktop nêo baka a core RPC URL nem o API host no bundle como requisito hard. Em runtime o app resolve nesta ordem (highest primeiro):

1. **Field RPC URL da login screen**, salvo via `utils/configPersistence` e restaurado no próximo launch. End users configuram o endereço do sidecar aqui, nêo editando à mêo `config.toml` ou arquivos `.env`.
2. **Tauri command `core_rpc_url`** — a porta em que o sidecar bundled está escutando para este processo.
3. **`VITE_OPENHUMAN_CORE_RPC_URL`** — fallback build-time para development.
4. O default hardcoded `http://127.0.0.1:7788/rpc`.

Uma vez que o RPC handshake succeed, `services/backendUrl` chama `openhuman.config_resolve_api_url` para puxar `api_url` (e outros safe client fields) do `Config` core carregado. `VITE_BACKEND_URL` só é usado como fallback web quando o app roda fora do Tauri.

Componentes que precisam do backend URL devem chamar `useBackendUrl()` (ou `getBackendUrl()` de código non-React) — nêo devem importar a constante estática `BACKEND_URL` de `utils/config`, que representa o valor build-time apenas.

### Docs relacionadas

* Arquitetura Rust: [Architecture](../architecture.md)
* Tauri shell: [Tauri Shell](tauri-shell.md)

## State Management

A aplicaçêo usa Redux Toolkit com Redux-Persist para state management robusto.

### Store Configuration

**Arquivo:** `store/index.ts`

```typescript
// Combina todos slices com persistence
const persistConfig = {
  key: 'root',
  storage,
  whitelist: ['auth', 'telegram'], // Slices persistidas
};
```

### Estrutura de Redux State

```typescript
RootState = {
  auth: {
    token: string | null, // JWT (persistido)
    isOnboardedByUser: Record<string, boolean>, // Flag per-user (persistida)
  },
  socket: {
    byUser: Record<
      string,
      {
        // Per user ID
        status: 'connecting' | 'connected' | 'disconnected';
        socketId: string | null;
      }
    >,
  },
  user: { profile: User | null, loading: boolean, error: string | null },
  telegram: {
    byUser: Record<string, TelegramState>, // Per Telegram user (persistida)
  },
};
```

### Slices

#### Auth Slice (`store/authSlice.ts`)

Gerencia JWT token e per-user onboarding status.

**State:**

```typescript
interface AuthState {
  token: string | null;
  isOnboardedByUser: Record<string, boolean>;
}
```

**Actions:**

* `setToken(token: string)` — armazena JWT após login
* `clearToken()` — remove token no logout
* `setOnboarded({ userId, isOnboarded })` — marca user como onboarded

**Selectors (`store/authSelectors.ts`):**

* `selectToken` — pega JWT atual
* `selectIsOnboarded(userId)` — checa se user completou onboarding

#### Socket Slice (`store/socketSlice.ts`)

Rastreia Socket.io connection status per user.

**State:**

```typescript
interface SocketState {
  byUser: Record<
    string,
    { status: 'connecting' | 'connected' | 'disconnected'; socketId: string | null }
  >;
}
```

**Actions:**

* `setSocketStatus({ userId, status })` — atualiza connection status
* `setSocketId({ userId, socketId })` — armazena socket ID
* `clearSocketState(userId)` — limpa socket state do user

**Selectors (`store/socketSelectors.ts`):**

* `selectSocketStatus(userId)` — pega connection status
* `selectIsSocketConnected(userId)` — boolean connected check

#### User Slice (`store/userSlice.ts`)

Armazena user profile data.

**State:**

```typescript
interface UserState {
  profile: User | null;
  loading: boolean;
  error: string | null;
}
```

**Actions:**

* `setUser(user)` — armazena user profile
* `setUserLoading(loading)` — set loading state
* `setUserError(error)` — set error state
* `clearUser()` — limpa profile no logout

#### Telegram Slice (`store/telegram/`)

State management nested complexo para Telegram integration.

**Arquivos:**

* `index.ts` — exports da slice (actions, thunks)
* `types.ts` — interfaces de entity e state
* `reducers.ts` — reducers síncronos
* `extraReducers.ts` — handlers de async thunk
* `thunks.ts` — operações async

**Estrutura de State:**

```typescript
telegram.byUser[telegramUserId] = {
  connectionStatus: "disconnected" | "connecting" | "connected" | "error",
  authStatus: "not_authenticated" | "authenticating" | "authenticated" | "error",
  currentUser: TelegramUser | null,
  sessionString: string | null,              // Armazenado aqui, NêO localStorage
  chats: Record<string, TelegramChat>,
  chatsOrder: string[],
  messages: Record<chatId, Record<msgId, TelegramMessage>>,
  threads: Record<chatId, TelegramThread[]>
}
```

**Reducers:**

* `setCurrentUser` — armazena Telegram user autenticado
* `setSessionString` — armazena MTProto session (para persistência)
* `setConnectionStatus` — atualiza connection state
* `setAuthStatus` — atualiza authentication state
* `addChat` / `updateChat` — gerencia chat list
* `addMessage` / `updateMessage` — gerencia message history
* `setThreads` — armazena thread data

**Thunks (`store/telegram/thunks.ts`):**

* `initializeTelegram(userId)` — inicializa MTProto client
* `connectTelegram(userId)` — estabelece Telegram connection
* `fetchChats(userId)` — carrega chat list
* `fetchMessages({ userId, chatId })` — carrega message history
* `disconnectTelegram(userId)` — disconnect limpo

**Selectors (`store/telegramSelectors.ts`):**

* `selectTelegramState(userId)` — pega Telegram state completo
* `selectTelegramConnectionStatus(userId)` — pega connection status
* `selectTelegramAuthStatus(userId)` — pega auth status
* `selectTelegramChats(userId)` — pega chat list
* `selectTelegramMessages(userId, chatId)` — pega messages para chat

### Typed Hooks

**Arquivo:** `store/hooks.ts`

```typescript
// Use estes em vez de plain useDispatch/useSelector
export const useAppDispatch: () => AppDispatch = useDispatch;
export const useAppSelector: TypedUseSelectorHook<RootState> = useSelector;
```

### Persistence Configuration

#### O que é persistido

* `auth.token` — JWT para autenticaçêo
* `auth.isOnboardedByUser` — Per-user onboarding status
* `telegram.byUser` — Telegram state (sessions, chats etc.)

#### O que NêO é persistido

* `socket` — Connection state (reconecta no app start)
* `user.loading` / `user.error` — UI states transientes
* Telegram loading/error states

#### Storage Backend

Redux-Persist usa localStorage adapter por default. Este é o ÚNICO uso aceitável de localStorage na aplicaçêo.

### Exemplos de uso

#### Lendo state

```typescript
import { useAppSelector } from '../store/hooks';

function MyComponent() {
  const token = useAppSelector(state => state.auth.token);
  const isConnected = useAppSelector(state => state.socket.byUser[userId]?.status === 'connected');
  const chats = useAppSelector(state => state.telegram.byUser[userId]?.chats);
}
```

#### Dispatchando actions

```typescript
import { clearToken, setToken } from '../store/authSlice';
import { useAppDispatch } from '../store/hooks';
import { initializeTelegram } from '../store/telegram/thunks';

function MyComponent() {
  const dispatch = useAppDispatch();

  // Sync action
  const handleLogin = (token: string) => {
    dispatch(setToken(token));
  };

  // Async thunk
  const handleConnect = async () => {
    await dispatch(initializeTelegram(userId)).unwrap();
  };
}
```

#### Usando selectors

```typescript
import { selectIsOnboarded } from '../store/authSelectors';
import { useAppSelector } from '../store/hooks';
import { selectTelegramConnectionStatus } from '../store/telegramSelectors';

function MyComponent({ userId }) {
  const isOnboarded = useAppSelector(state => selectIsOnboarded(state, userId));
  const connectionStatus = useAppSelector(state => selectTelegramConnectionStatus(state, userId));
}
```

### Best Practices

1. **Sempre use typed hooks** — `useAppDispatch` e `useAppSelector`
2. **Use selectors para derived state** — Memoized e testável
3. **Mantenha thunks em arquivos separados** — Organizaçêo melhor
4. **Per-user state scoping** — Key state por user ID
5. **Evite localStorage** — Use Redux-Persist em vez

***

## Services Layer

A aplicaçêo usa singleton services para comunicaçêo externa. Isto previne connection leaks e fornece acesso consistente à API.

### Service architecture

```
app/src/services/
  ├─ apiClient (HTTP REST)
  │   ├─ lê auth.token do Redux
  │   └─ chama VITE_BACKEND_URL (veja utils/config.ts)
  ├─ socketService (Socket.io)
  │   ├─ web: JS client
  │   └─ Tauri: coordena com Rust-side socket via utils/tauriSocket.ts
  ├─ coreRpcClient.ts
  │   └─ invoke('core_rpc_relay', …) → openhuman core local (JSON-RPC)
  └─ services/api/* — domain REST modules (auth, user, teams, …)
```

### API Client (`services/apiClient.ts`)

HTTP REST client para comunicaçêo backend.

#### Features

* Implementaçêo fetch-based
* Auto-injeta JWT do Redux store
* Typed request/response handling
* Error handling com typed errors

#### Uso

```typescript
import apiClient from "../services/apiClient";

// GET request
const user = await apiClient.get<User>("/users/me");

// POST request
const result = await apiClient.post<LoginResponse>("/auth/login", {
  email,
  password,
});

// Com headers custom
const data = await apiClient.get<Data>("/endpoint", {
  headers: { "X-Custom": "value" },
});
```

#### Configuraçêo

Lê `VITE_BACKEND_URL` do ambiente ou usa default:

```typescript
const BACKEND_URL =
  import.meta.env.VITE_BACKEND_URL || "https://api.example.com";
```

### API Endpoints (`services/api/`)

#### Auth API (`services/api/authApi.ts`)

Endpoints de autenticaçêo.

```typescript
import { authApi } from "../services/api/authApi";

// Login
const { token, user } = await authApi.login(credentials);

// Token exchange (para deep link flow)
const { sessionToken, user } = await authApi.exchangeToken(loginToken);

// Logout
await authApi.logout();
```

#### User API (`services/api/userApi.ts`)

Endpoints de user profile.

```typescript
import { userApi } from "../services/api/userApi";

// Pega user atual
const user = await userApi.getCurrentUser();

// Atualiza profile
const updated = await userApi.updateProfile({ firstName, lastName });

// Pega settings
const settings = await userApi.getSettings();
```

### Socket Service (`services/socketService.ts`)

Socket.io client singleton para comunicaçêo em tempo real.

#### Features

* Padrêo Singleton — uma conexêo por app
* Auth token passado no socket `auth` object
* Transports: polling primeiro, depois WebSocket upgrade
* Auto-reconnection handling

#### API

```typescript
import socketService from "../services/socketService";

// Connect com auth token
socketService.connect(token);

// Disconnect
socketService.disconnect();

// Emit event
socketService.emit("event-name", data);

// Listen for events
socketService.on("event-name", (data) => {
  // Handle event
});

// Remove listener
socketService.off("event-name", handler);

// One-time listener
socketService.once("event-name", (data) => {
  // Handle once
});

// Pega socket instance
const socket = socketService.getSocket();

// Checa connection status
const isConnected = socketService.isConnected();
```

#### Connection Flow

```typescript
// Em SocketProvider.tsx
useEffect(() => {
  if (token) {
    socketService.connect(token);

    socketService.on("connect", () => {
      dispatch(setSocketStatus({ userId, status: "connected" }));
      dispatch(setSocketId({ userId, socketId: socket.id }));
      // Inicializa MCP server
      initMCPServer(socketService.getSocket());
    });

    socketService.on("disconnect", () => {
      dispatch(setSocketStatus({ userId, status: "disconnected" }));
    });
  }

  return () => {
    socketService.disconnect();
  };
}, [token]);
```

#### Configuraçêo

```typescript
const socket = io(BACKEND_URL, {
  auth: { token },
  transports: ["polling", "websocket"],
  reconnection: true,
  reconnectionAttempts: 5,
  reconnectionDelay: 1000,
});
```

#### Socket event contract (Tauri)

Em Tauri mode, connection e events sêo bridgeados via **`utils/tauriSocket.ts`** (`setupTauriSocketListeners`, `connectRustSocket` etc.). Veja `providers/SocketProvider.tsx` para o fluxo completo (incluindo daemon lifecycle hooks).

### Core RPC (`services/coreRpcClient.ts`)

O app desktop roda um binário Rust **`openhuman`** separado (staged sob `app/src-tauri/binaries/`). A UI chama métodos JSON-RPC nesse processo via Tauri:

```typescript
import { callCoreRpc } from "../services/coreRpcClient";

const result = await callCoreRpc<MyType>({
  method: "some.openhuman.method",
  params: {
    /* … */
  },
  serviceManaged: false, // true se o relay deve garantir o service estilo systemd/launchd
});
```

Implementaçêo: `invoke('core_rpc_relay', { request: { method, params, serviceManaged } })` → `app/src-tauri/src/commands/core_relay.rs` → HTTP client em `app/src-tauri/src/core_rpc.rs`.

### Integraçêo de service com providers

#### SocketProvider

`app/src/providers/SocketProvider.tsx` conecta quando `auth.token` está presente. Em **Tauri**, prefere o path Rust-backed socket; em **web**, usa o JS Socket.io client. Veja o source para logging e integraçêo `useDaemonLifecycle`.

#### UserProvider, AIProvider, SkillProvider

Estes envolvem user profile loading, coordenaçêo de AI/memory client e catálogo/sync de skills. Sentam **dentro** do `PersistGate` e **fora** ou ao lado do router como mostrado em `App.tsx`.

### Best Practices

1. **Use singletons** — Nunca crie múltiplas service instances
2. **Armazene sessions em Redux** — Nêo localStorage
3. **Cleanup no unmount** — Disconnect em useEffect cleanup
4. **Handle errors gracefully** — Retry para falhas transientes
5. **Passe auth via canais apropriados** — Socket auth object, nêo query string

***

## Providers

React context providers gerenciam service lifecycle e fornecem shared state.

### Provider chain

Os providers envolvem a aplicaçêo numa ordem específica (`app/src/App.tsx`):

```tsx
<Sentry.ErrorBoundary>
  <Provider store={store}>
    <PersistGate persistor={persistor} onBeforeLift={...}>
      <UserProvider>
        <SocketProvider>
          <AIProvider>
            <SkillProvider>
              <Router>
                <AppRoutes />
              </Router>
            </SkillProvider>
          </AIProvider>
        </SocketProvider>
      </UserProvider>
    </PersistGate>
  </Provider>
</Sentry.ErrorBoundary>
```

(`Router` é `HashRouter` de `react-router-dom`.)

**Ordem importa porque:**

1. Redux é outermost para store access.
2. `PersistGate` rehidrata slices persistidas antes de children dependerem de auth.
3. `SocketProvider` usa o JWT do store.
4. `AIProvider` / `SkillProvider` dependem de features socket e store-backed.
5. O router fornece navegaçêo para todas as routes.

### SocketProvider (`app/src/providers/SocketProvider.tsx`)

Gerencia conectividade realtime: **web** usa o JS Socket.io client; **Tauri** bridgeia para o Rust socket via `utils/tauriSocket.ts` e reporta status de volta ao Redux.

#### Responsabilidades

* Conecta quando `auth.token` está disponível; disconnect quando cleared
* Em Tauri: instala listeners uma vez, conecta Rust socket, coordena daemon lifecycle (`useDaemonLifecycle`)
* Atualiza Redux socket slice / connection status

#### Implementaçêo

Veja **`app/src/providers/SocketProvider.tsx`**. O arquivo bifurca em **`isTauri()`**: web mode usa `socketService` diretamente; Tauri seta up listeners `tauriSocket` e `connectRustSocket` / `disconnectRustSocket`. Nêo trate o pseudocódigo abaixo como a implementaçêo live.

#### Uso

```typescript
import { useSocket } from '../providers/SocketProvider';

function MyComponent() {
  const { socket, isConnected, emit, on, off } = useSocket();

  useEffect(() => {
    const handler = (data) => console.log('Received:', data);
    on('event-name', handler);
    return () => off('event-name', handler);
  }, [on, off]);

  const sendMessage = () => {
    emit('send-message', { text: 'Hello!' });
  };

  return (
    <div>
      <span>Status: {isConnected ? 'Connected' : 'Disconnected'}</span>
      <button onClick={sendMessage}>Send</button>
    </div>
  );
}
```

### AIProvider (`app/src/providers/AIProvider.tsx`)

Inicializa **memory**, **sessions**, **tool registry** (incluindo memory + web-search tools), **entity manager**, **LLM / embedding providers** e loading de **constitution**. Expõe `useAI()` para children. Lógica pesada mora sob `app/src/lib/ai/`.

### SkillProvider (`app/src/providers/SkillProvider.tsx`)

No mount (quando autenticado), descobre skills do skills engine **QuickJS** via Tauri helpers (`runtimeDiscoverSkills`), sincroniza manifests no Redux, escuta eventos Tauri relacionados a skill, e pode auto-start skills configuradas em development.

### UserProvider (`providers/UserProvider.tsx`)

Provider de user context mínimo (a maioria do user state está em Redux).

#### Responsabilidades

* User context legacy por compatibilidade
* Pode ser depreciado em favor do Redux

#### Implementaçêo

```typescript
interface UserContextValue {
  user: User | null;
  loading: boolean;
}

export function UserProvider({ children }) {
  const user = useAppSelector((state) => state.user.profile);
  const loading = useAppSelector((state) => state.user.loading);

  return (
    <UserContext.Provider value={{ user, loading }}>
      {children}
    </UserContext.Provider>
  );
}
```

#### Uso

```typescript
import { useUserContext } from '../providers/UserProvider';

function Header() {
  const { user, loading } = useUserContext();

  if (loading) return <Skeleton />;
  if (!user) return null;

  return <span>Welcome, {user.firstName}</span>;
}
```

### Provider Patterns

#### Effect-Based Lifecycle

Providers usam `useEffect` para gerenciar service lifecycle:

```typescript
useEffect(() => {
  // Setup no mount ou mudança de dependência
  service.connect();

  // Cleanup no unmount ou mudança de dependência
  return () => {
    service.disconnect();
  };
}, [dependencies]);
```

#### Redux Integration

Providers leem de e dispatcham para Redux:

```typescript
// Lê state
const token = useAppSelector((state) => state.auth.token);

// Dispatcha actions
const dispatch = useAppDispatch();
dispatch(setStatus({ userId, status: "connected" }));
```

#### Parallel initialization

`SkillProvider` e `AIProvider` podem chutar várias async tasks no mount (skill discovery, memory init, constitution load). Prefira ler o source para garantias de ordering em vez de assumir `Promise.all` paralelo em todo lugar.

#### Session Restoration

Providers restauram state persistida no mount:

```typescript
useEffect(() => {
  if (persistedSession) {
    service.restoreSession(persistedSession);
  }
}, [persistedSession]);
```

### Context vs Redux

| Use Context para                       | Use Redux para                     |
| -------------------------------------- | ---------------------------------- |
| Service instances (socket, client)     | State serializável (status, data)  |
| Methods (emit, on, off)                | State persistida (sessions, tokens) |
| Valores derivados                      | Lógica de state complexa            |

Exemplo:

* `SocketContext` fornece instância `socket` e método `emit`
* Redux armazena `socketStatus` e `socketId`

### Testing Providers

#### Mock Provider para Tests

```typescript
// test-utils.tsx
const mockSocketContext: SocketContextValue = {
  socket: null,
  isConnected: true,
  emit: jest.fn(),
  on: jest.fn(),
  off: jest.fn()
};

export function TestProviders({ children }) {
  return (
    <Provider store={testStore}>
      <SocketContext.Provider value={mockSocketContext}>
        {children}
      </SocketContext.Provider>
    </Provider>
  );
}
```

#### Testing Provider Effects

```typescript
test('SocketProvider connects when token is available', () => {
  const store = createTestStore({ auth: { token: 'test-token' } });

  render(
    <Provider store={store}>
      <SocketProvider>
        <TestComponent />
      </SocketProvider>
    </Provider>
  );

  expect(socketService.connect).toHaveBeenCalledWith('test-token');
});
```

***

## Human Mascot Surface

A página Human (`app/src/features/human/HumanPage.tsx`) renderiza o principal
`YellowMascot` ao lado da conversation sidebar. A face do mascot ainda vem
de `useHumanMascot`, que se inscreve em chat lifecycle events para estados thinking,
speaking, acknowledgement e error.

Sub-agent delegation é visualizada por `SubMascotLayer`. Nêo introduz um
novo socket protocol. Em vez disso, lê os entries `chatRuntime.toolTimelineByThread`
da thread selecionada ou ativa que `ChatRuntimeProvider` já constrói de
`subagent_spawned`, `subagent_completed`, `subagent_failed`,
`subagent_iteration_start`, `subagent_tool_call` e `subagent_tool_result`.

Mapeamento de lifecycle:

| Estado de timeline runtime | Estado de sub-mascot |
| -------------------------- | -------------------- |
| `running`                  | Mascot pequeno colorido com face thinking e short activity bubble |
| `success`                  | Mesmo mascot resolve para happy face e completion bubble |
| `error`                    | Mesmo mascot resolve para concerned face e failure bubble |

Texto de activity bubble é intencionalmente compacto: current child tool call, child
iteration, excerpt de delegation prompt ou final status. A thread timeline
permanece a detailed view autoritativa; sub-mascots sêo apenas a glanceable
orchestration layer ao redor do main mascot.

***

## Pages & Routing

A aplicaçêo usa HashRouter com protected e public route guards.

### Route structure

Definida em **`app/src/AppRoutes.tsx`** (HashRouter). Mapa aproximado:

```
/                  → Welcome (public wrapper)
/onboarding        → Onboarding (auth, onboarding nêo completo)
/mnemonic          → Mnemonic / encryption setup (auth)
/home              → Home (auth + onboarding + encryption key)
/intelligence      → Intelligence (auth)
/skills            → Skills (auth)
/conversations     → Conversations (auth)
/invites           → Invites (auth)
/agents            → Agents (auth)
/settings/*        → Settings (auth)
*                  → DefaultRedirect
```

**Nêo há** route top-level `/login` em `AppRoutes`; fluxos de autenticaçêo sêo handled via welcome/onboarding e backend redirects.

### Route Configuration (`AppRoutes.tsx`)

```typescript
export function AppRoutes() {
  return (
    <>
      <Routes>
        {/* Routes públicas — redirecionam se autenticado */}
        <Route element={<PublicRoute />}>
          <Route path="/" element={<Welcome />} />
          <Route path="/login" element={<Login />} />
        </Route>

        {/* Routes protegidas — exigem autenticaçêo */}
        <Route element={<ProtectedRoute />}>
          <Route path="/onboarding/*" element={<Onboarding />} />
        </Route>

        {/* Routes protegidas + onboarded */}
        <Route element={<ProtectedRoute requireOnboarded />}>
          <Route path="/home" element={<Home />} />
        </Route>

        {/* Fallback redirect */}
        <Route path="*" element={<DefaultRedirect />} />
      </Routes>

      {/* Settings modal overlay — renderiza por cima das routes */}
      <SettingsModal />
    </>
  );
}
```

### Route Guards

#### PublicRoute (`components/PublicRoute.tsx`)

Redireciona usuários autenticados para longe de páginas públicas.

```typescript
export function PublicRoute() {
  const token = useAppSelector((state) => state.auth.token);
  const isOnboarded = useAppSelector((state) =>
    selectIsOnboarded(state, userId),
  );

  if (token) {
    // Autenticado — redireciona para página apropriada
    return <Navigate to={isOnboarded ? "/home" : "/onboarding"} replace />;
  }

  return <Outlet />;
}
```

#### ProtectedRoute (`components/ProtectedRoute.tsx`)

Aplica autenticaçêo e opcionalmente onboarding status.

```typescript
interface ProtectedRouteProps {
  requireOnboarded?: boolean;
}

export function ProtectedRoute({ requireOnboarded = false }) {
  const token = useAppSelector((state) => state.auth.token);
  const isOnboarded = useAppSelector((state) =>
    selectIsOnboarded(state, userId),
  );

  if (!token) {
    return <Navigate to="/login" replace />;
  }

  if (requireOnboarded && !isOnboarded) {
    return <Navigate to="/onboarding" replace />;
  }

  return <Outlet />;
}
```

#### DefaultRedirect (`components/DefaultRedirect.tsx`)

Fallback route que redireciona baseado em auth state.

```typescript
export function DefaultRedirect() {
  const token = useAppSelector((state) => state.auth.token);
  const isOnboarded = useAppSelector((state) =>
    selectIsOnboarded(state, userId),
  );

  if (!token) {
    return <Navigate to="/" replace />;
  }

  if (!isOnboarded) {
    return <Navigate to="/onboarding" replace />;
  }

  return <Navigate to="/home" replace />;
}
```

### Pages

#### Welcome Page (`pages/Welcome.tsx`)

Landing page para usuários nêo autenticados.

**Features:**

* Introduçêo e branding do app
* CTA para login/signup
* Public route (redireciona se autenticado)

#### Login Page (`pages/Login.tsx`)

Página de autenticaçêo.

**Features:**

* Botêo Telegram OAuth
* Abre `/auth/telegram?platform=desktop` no browser
* Lida com callback de deep link

```typescript
export function Login() {
  const handleTelegramLogin = () => {
    // Abre Telegram OAuth no browser do sistema
    openUrl(`${BACKEND_URL}/auth/telegram?platform=desktop`);
  };

  return (
    <div className="login-page">
      <TelegramLoginButton onClick={handleTelegramLogin} />
    </div>
  );
}
```

#### Home Page (`pages/Home.tsx`)

Main dashboard após autenticaçêo.

**Features:**

* Route protegida (exige auth + onboarded)
* Connection status indicators
* Navegaçêo para settings modal
* Future: Chat list, messages etc.

```typescript
export function Home() {
  const navigate = useNavigate();
  const user = useAppSelector((state) => state.user.profile);
  const telegramStatus = useAppSelector((state) =>
    selectTelegramConnectionStatus(state, user?.id),
  );

  return (
    <div className="home-page">
      <header>
        <h1>Welcome, {user?.firstName}</h1>
        <button onClick={() => navigate("/settings")}>Settings</button>
      </header>

      <TelegramConnectionIndicator status={telegramStatus} />
      <ConnectionIndicator />

      {/* Conteúdo principal */}
    </div>
  );
}
```

### Onboarding Flow (`pages/onboarding/`)

Processo de onboarding multi-step.

#### Estrutura

```
pages/onboarding/
├── Onboarding.tsx           # Flow controller
└── steps/
    ├── GetStartedStep.tsx   # Welcome
    ├── PrivacyStep.tsx      # Privacy policy
    ├── AnalyticsStep.tsx    # Analytics opt-in
    ├── ConnectStep.tsx      # Telegram connection
    └── FeaturesStep.tsx     # Features overview
```

#### Onboarding Controller (`Onboarding.tsx`)

```typescript
const STEPS = [
  { id: "get-started", component: GetStartedStep },
  { id: "privacy", component: PrivacyStep },
  { id: "analytics", component: AnalyticsStep },
  { id: "connect", component: ConnectStep },
  { id: "features", component: FeaturesStep },
];

export function Onboarding() {
  const [currentStep, setCurrentStep] = useState(0);
  const dispatch = useAppDispatch();
  const navigate = useNavigate();

  const handleNext = () => {
    if (currentStep < STEPS.length - 1) {
      setCurrentStep(currentStep + 1);
    } else {
      // Completa onboarding
      dispatch(setOnboarded({ userId, isOnboarded: true }));
      navigate("/home");
    }
  };

  const handleBack = () => {
    if (currentStep > 0) {
      setCurrentStep(currentStep - 1);
    }
  };

  const StepComponent = STEPS[currentStep].component;

  return (
    <div className="onboarding">
      <ProgressIndicator current={currentStep} total={STEPS.length} />
      <StepComponent onNext={handleNext} onBack={handleBack} />
    </div>
  );
}
```

#### Step Components

Cada step recebe callbacks `onNext` e `onBack`:

```typescript
interface StepProps {
  onNext: () => void;
  onBack: () => void;
}

export function ConnectStep({ onNext, onBack }: StepProps) {
  const [showModal, setShowModal] = useState(false);
  const telegramStatus = useAppSelector(/* ... */);

  return (
    <div className="step">
      <h2>Connect Your Accounts</h2>

      {connectOptions.map((option) => (
        <ConnectionOption
          key={option.id}
          {...option}
          onClick={() => option.id === "telegram" && setShowModal(true)}
        />
      ))}

      <TelegramConnectionModal
        isOpen={showModal}
        onClose={() => setShowModal(false)}
      />

      <div className="actions">
        <button onClick={onBack}>Back</button>
        <button onClick={onNext}>Continue</button>
      </div>
    </div>
  );
}
```

### Settings Modal Routing

O settings modal sobrepõe conteúdo existente usando URL-based routing.

#### Modal Detection

```typescript
// Em SettingsModal.tsx
const location = useLocation();
const isOpen = location.pathname.startsWith("/settings");
```

#### Sub-Routes

```
/settings              → SettingsHome (main menu)
/settings/connections  → ConnectionsPanel
/settings/messaging    → MessagingPanel (future)
/settings/privacy      → PrivacyPanel (future)
/settings/profile      → ProfilePanel (future)
/settings/advanced     → AdvancedPanel (future)
/settings/billing      → BillingPanel (future)
```

#### Navegaçêo

```typescript
import { useSettingsNavigation } from "./hooks/useSettingsNavigation";

function SettingsHome() {
  const { navigateTo, closeModal } = useSettingsNavigation();

  return (
    <div>
      <SettingsMenuItem
        label="Connections"
        onClick={() => navigateTo("connections")}
      />
      <button onClick={closeModal}>Close</button>
    </div>
  );
}
```

### HashRouter vs BrowserRouter

O app usa HashRouter para compatibilidade desktop:

```typescript
// App.tsx
import { HashRouter } from "react-router-dom";

// URLs parecem: app://localhost/#/home
// Em vez de: app://localhost/home
```

**Por que HashRouter:**

1. Tauri deep links funcionam com URLs hash-based
2. Sem configuraçêo de server necessária
3. Funciona com protocolo file://
4. Previne 404 em direct URL access

### Deep Link Handling

Deep links sêo handled antes do routing:

```typescript
// main.tsx
import("./utils/desktopDeepLinkListener").then((m) => {
  m.setupDesktopDeepLinkListener().catch(console.error);
});
```

O listener intercepta `openhuman://auth?token=...` e:

1. Troca token via Rust command
2. Armazena session em Redux
3. Navega para `/onboarding` ou `/home`

### Navigation Patterns

#### Navegaçêo Programática

```typescript
import { useNavigate } from "react-router-dom";

const navigate = useNavigate();

// Navega para route
navigate("/home");

// Substitui history entry
navigate("/login", { replace: true });

// Volta
navigate(-1);
```

#### Componente Link

```typescript
import { Link } from "react-router-dom";

<Link to="/settings">Settings</Link>;
```

#### State Transfer

```typescript
// Passa state para route
navigate("/details", { state: { itemId: 123 } });

// Recebe state
const location = useLocation();
const { itemId } = location.state;
```

***

## Components

Componentes React reutilizáveis organizados por feature.

### Component Structure

```
components/
├── Route Guards
│   ├── ProtectedRoute.tsx
│   ├── PublicRoute.tsx
│   └── DefaultRedirect.tsx
│
├── Authentication
│   └── TelegramLoginButton.tsx
│
├── Connection Status
│   ├── ConnectionIndicator.tsx
│   ├── TelegramConnectionIndicator.tsx
│   ├── TelegramConnectionModal.tsx
│   └── GmailConnectionIndicator.tsx
│
├── Onboarding
│   ├── ProgressIndicator.tsx
│   └── LottieAnimation.tsx
│
├── Settings Modal (16 arquivos)
│   ├── SettingsModal.tsx
│   ├── SettingsLayout.tsx
│   ├── SettingsHome.tsx
│   ├── panels/
│   ├── components/
│   └── hooks/
│
└── Development
    └── DesignSystemShowcase.tsx
```

### Route Guard Components

#### ProtectedRoute

Exige autenticaçêo e opcionalmente onboarding.

```typescript
interface ProtectedRouteProps {
  requireOnboarded?: boolean;
}

// Uso em AppRoutes.tsx
<Route element={<ProtectedRoute />}>
  <Route path="/onboarding/*" element={<Onboarding />} />
</Route>

<Route element={<ProtectedRoute requireOnboarded />}>
  <Route path="/home" element={<Home />} />
</Route>
```

#### PublicRoute

Redireciona usuários autenticados para longe.

```typescript
// Uso em AppRoutes.tsx
<Route element={<PublicRoute />}>
  <Route path="/" element={<Welcome />} />
  <Route path="/login" element={<Login />} />
</Route>
```

#### DefaultRedirect

Fallback que roteia baseado em auth state.

```typescript
// Redireciona para:
// - "/" se nêo autenticado
// - "/onboarding" se autenticado mas nêo onboarded
// - "/home" se autenticado e onboarded
```

### Authentication Components

#### TelegramLoginButton

Botêo OAuth login para Telegram.

```typescript
interface TelegramLoginButtonProps {
  onClick: () => void;
  disabled?: boolean;
}

// Uso
<TelegramLoginButton
  onClick={() => openUrl(`${BACKEND_URL}/auth/telegram?platform=desktop`)}
/>
```

### Connection Status Components

#### ConnectionIndicator

Badge genérico de connection status.

```typescript
interface ConnectionIndicatorProps {
  status: 'connected' | 'connecting' | 'disconnected' | 'error';
  label?: string;
}

<ConnectionIndicator status="connected" label="Socket" />
```

#### TelegramConnectionIndicator

Display de status Telegram-specific.

```typescript
interface TelegramConnectionIndicatorProps {
  status: 'connected' | 'connecting' | 'disconnected' | 'error';
}

// Uso com Redux state
const telegramStatus = useAppSelector((state) =>
  selectTelegramConnectionStatus(state, userId)
);

<TelegramConnectionIndicator status={telegramStatus} />
```

#### TelegramConnectionModal

Modal para setup de Telegram connection.

```typescript
interface TelegramConnectionModalProps {
  isOpen: boolean;
  onClose: () => void;
}

// Uso em onboarding/settings
const [showModal, setShowModal] = useState(false);

<TelegramConnectionModal
  isOpen={showModal}
  onClose={() => setShowModal(false)}
/>
```

**Features:**

* QR code login flow
* Phone number login flow
* Connection status display
* Error handling

#### GmailConnectionIndicator

Badge de status Gmail (future integration).

```typescript
<GmailConnectionIndicator status="coming-soon" />
```

### Onboarding Components

#### ProgressIndicator

Progress visual pelos onboarding steps.

```typescript
interface ProgressIndicatorProps {
  current: number;
  total: number;
}

<ProgressIndicator current={2} total={5} />
```

#### LottieAnimation

Player de Lottie animation para onboarding.

```typescript
interface LottieAnimationProps {
  animationData: object;
  loop?: boolean;
  autoplay?: boolean;
  className?: string;
}

import welcomeAnimation from '../assets/animations/welcome.json';

<LottieAnimation
  animationData={welcomeAnimation}
  loop={true}
  autoplay={true}
/>
```

### Settings Modal System

Sistema completo de modal com URL-based routing.

#### Estrutura de Arquivos

```
components/settings/
├── SettingsModal.tsx          # Route-based container
├── SettingsLayout.tsx         # Portal + backdrop wrapper
├── SettingsHome.tsx           # Main menu com profile
├── panels/
│   ├── ConnectionsPanel.tsx   # Connection management
│   ├── MessagingPanel.tsx     # (Future)
│   ├── PrivacyPanel.tsx       # (Future)
│   ├── ProfilePanel.tsx       # (Future)
│   ├── AdvancedPanel.tsx      # (Future)
│   └── BillingPanel.tsx       # (Future)
├── components/
│   ├── SettingsHeader.tsx     # User profile section
│   ├── SettingsMenuItem.tsx   # Menu item component
│   ├── SettingsBackButton.tsx # Back navigation
│   └── SettingsPanelLayout.tsx# Panel wrapper
└── hooks/
    ├── useSettingsNavigation.ts # URL routing
    └── useSettingsAnimation.ts  # Animation state
```

#### SettingsModal

Main container que renderiza baseado em URL.

```typescript
export function SettingsModal() {
  const location = useLocation();
  const isOpen = location.pathname.startsWith('/settings');

  if (!isOpen) return null;

  return (
    <SettingsLayout>
      {/* Roteia para painel apropriado */}
      {location.pathname === '/settings' && <SettingsHome />}
      {location.pathname === '/settings/connections' && <ConnectionsPanel />}
      {/* ... mais panels */}
    </SettingsLayout>
  );
}
```

#### SettingsLayout

Modal wrapper portal-based.

```typescript
export function SettingsLayout({ children }) {
  const { closeModal } = useSettingsNavigation();

  return createPortal(
    <div className="fixed inset-0 z-50">
      {/* Backdrop */}
      <div
        className="absolute inset-0 bg-black/50 backdrop-blur-sm"
        onClick={closeModal}
      />

      {/* Modal */}
      <div className="absolute inset-4 flex items-center justify-center">
        <div className="bg-white rounded-2xl w-full max-w-[520px] shadow-xl">
          {children}
        </div>
      </div>
    </div>,
    document.body
  );
}
```

#### SettingsHome

Main menu com user profile.

```typescript
export function SettingsHome() {
  const { navigateTo, closeModal } = useSettingsNavigation();
  const user = useAppSelector((state) => state.user.profile);

  const menuItems = [
    { id: 'connections', label: 'Connections', icon: LinkIcon },
    { id: 'messaging', label: 'Messaging', icon: MessageIcon },
    { id: 'privacy', label: 'Privacy', icon: ShieldIcon },
    // ... mais items
  ];

  return (
    <div>
      <SettingsHeader user={user} onClose={closeModal} />

      {menuItems.map((item) => (
        <SettingsMenuItem
          key={item.id}
          {...item}
          onClick={() => navigateTo(item.id)}
        />
      ))}
    </div>
  );
}
```

#### ConnectionsPanel

Interface de connection management.

```typescript
export function ConnectionsPanel() {
  const { navigateBack } = useSettingsNavigation();
  const [telegramModalOpen, setTelegramModalOpen] = useState(false);

  const telegramStatus = useAppSelector((state) =>
    selectTelegramConnectionStatus(state, userId)
  );

  // Reusa connectOptions do onboarding
  const connections = connectOptions.map((opt) => ({
    ...opt,
    status: opt.id === 'telegram' ? telegramStatus : 'coming-soon'
  }));

  return (
    <SettingsPanelLayout title="Connections" onBack={navigateBack}>
      {connections.map((conn) => (
        <ConnectionItem
          key={conn.id}
          {...conn}
          onConnect={() => conn.id === 'telegram' && setTelegramModalOpen(true)}
        />
      ))}

      <TelegramConnectionModal
        isOpen={telegramModalOpen}
        onClose={() => setTelegramModalOpen(false)}
      />
    </SettingsPanelLayout>
  );
}
```

#### Settings Hooks

**useSettingsNavigation**

Navegaçêo URL-based para settings modal.

```typescript
interface UseSettingsNavigationReturn {
  currentRoute: string;
  navigateTo: (panel: string) => void;
  navigateBack: () => void;
  closeModal: () => void;
}

const { navigateTo, navigateBack, closeModal } = useSettingsNavigation();

// Navega para painel
navigateTo('connections'); // → /settings/connections

// Volta
navigateBack(); // → /settings

// Fecha modal
closeModal(); // → route anterior non-settings
```

**useSettingsAnimation**

Animation state management.

```typescript
interface UseSettingsAnimationReturn {
  isEntering: boolean;
  isExiting: boolean;
  animationClass: string;
}

const { animationClass } = useSettingsAnimation();

<div className={`modal ${animationClass}`}>
  {/* Content */}
</div>
```

#### Settings Components

**SettingsHeader**

User profile section no topo de settings.

```typescript
interface SettingsHeaderProps {
  user: User | null;
  onClose: () => void;
}

<SettingsHeader user={user} onClose={handleClose} />
```

**SettingsMenuItem**

Menu item individual com icon e chevron.

```typescript
interface SettingsMenuItemProps {
  label: string;
  icon: React.ComponentType;
  onClick: () => void;
  badge?: string;
  disabled?: boolean;
}

<SettingsMenuItem
  label="Connections"
  icon={LinkIcon}
  onClick={() => navigateTo('connections')}
  badge="2"
/>
```

**SettingsBackButton**

Botêo back navigation.

```typescript
interface SettingsBackButtonProps {
  onClick: () => void;
}

<SettingsBackButton onClick={navigateBack} />
```

**SettingsPanelLayout**

Wrapper para settings panels.

```typescript
interface SettingsPanelLayoutProps {
  title: string;
  onBack: () => void;
  children: React.ReactNode;
}

<SettingsPanelLayout title="Connections" onBack={navigateBack}>
  {/* Conteúdo do painel */}
</SettingsPanelLayout>
```

### Component Patterns

#### Reusando Connection Options

O array `connectOptions` é compartilhado entre onboarding e settings:

```typescript
// Definido em ConnectStep.tsx, importado em outro lugar
export const connectOptions = [
  {
    id: 'telegram',
    label: 'Telegram',
    icon: TelegramIcon,
    description: 'Connect your Telegram account',
  },
  {
    id: 'gmail',
    label: 'Gmail',
    icon: GmailIcon,
    description: 'Connect your Gmail account',
    comingSoon: true,
  },
];
```

#### Modal via Portal

Settings modal usa `createPortal` para renderizar fora da component tree:

```typescript
return createPortal(
  <div className="modal-container">
    {/* Modal content */}
  </div>,
  document.body
);
```

#### Controlled vs Uncontrolled

Connection modals sêo componentes controlled:

```typescript
// Parent controla open state
const [isOpen, setIsOpen] = useState(false);

<TelegramConnectionModal
  isOpen={isOpen}
  onClose={() => setIsOpen(false)}
/>
```

***

## Hooks & Utilities

Custom React hooks e funções utilitárias.

### Custom Hooks

#### useSocket (`hooks/useSocket.ts`)

Acessa funcionalidade Socket.io de qualquer componente.

```typescript
interface UseSocketReturn {
  socket: Socket | null;
  isConnected: boolean;
  emit: (event: string, data: unknown) => void;
  on: (event: string, handler: Function) => void;
  off: (event: string, handler: Function) => void;
  once: (event: string, handler: Function) => void;
}

function useSocket(): UseSocketReturn;
```

**Uso:**

```typescript
import { useSocket } from "../hooks/useSocket";

function ChatInput() {
  const { emit, isConnected } = useSocket();

  const sendMessage = (text: string) => {
    if (isConnected) {
      emit("chat:message", { text });
    }
  };

  return (
    <input
      disabled={!isConnected}
      onKeyDown={(e) => e.key === "Enter" && sendMessage(e.target.value)}
    />
  );
}
```

**Com event listeners:**

```typescript
function Notifications() {
  const { on, off } = useSocket();
  const [notifications, setNotifications] = useState([]);

  useEffect(() => {
    const handler = (notification) => {
      setNotifications((prev) => [...prev, notification]);
    };

    on("notification", handler);
    return () => off("notification", handler);
  }, [on, off]);

  return <NotificationList items={notifications} />;
}
```

#### useUser (`hooks/useUser.ts`)

Acessa user profile data e loading state.

```typescript
interface UseUserReturn {
  user: User | null;
  loading: boolean;
  error: string | null;
  refetch: () => Promise<void>;
}

function useUser(): UseUserReturn;
```

**Uso:**

```typescript
import { useUser } from "../hooks/useUser";

function ProfileHeader() {
  const { user, loading, error, refetch } = useUser();

  if (loading) return <Skeleton />;
  if (error) return <Error message={error} onRetry={refetch} />;
  if (!user) return null;

  return (
    <div className="profile">
      <Avatar src={user.avatar} />
      <span>
        {user.firstName} {user.lastName}
      </span>
    </div>
  );
}
```

#### Settings Modal Hooks

**useSettingsNavigation (`components/settings/hooks/useSettingsNavigation.ts`)**

Navegaçêo URL-based para settings modal.

```typescript
interface UseSettingsNavigationReturn {
  currentRoute: string; // Path atual de settings
  navigateTo: (panel: string) => void; // Navega para painel
  navigateBack: () => void; // Volta um nível
  closeModal: () => void; // Fecha settings inteiramente
}

function useSettingsNavigation(): UseSettingsNavigationReturn;
```

**Uso:**

```typescript
import { useSettingsNavigation } from "./hooks/useSettingsNavigation";

function SettingsMenu() {
  const { navigateTo, closeModal } = useSettingsNavigation();

  return (
    <nav>
      <button onClick={() => navigateTo("connections")}>Connections</button>
      <button onClick={() => navigateTo("privacy")}>Privacy</button>
      <button onClick={closeModal}>Close</button>
    </nav>
  );
}
```

**useSettingsAnimation (`components/settings/hooks/useSettingsAnimation.ts`)**

Animation state management para settings modal.

```typescript
interface UseSettingsAnimationReturn {
  isEntering: boolean; // Modal está animando in
  isExiting: boolean; // Modal está animando out
  animationClass: string; // CSS class para estado atual
}

function useSettingsAnimation(): UseSettingsAnimationReturn;
```

**Uso:**

```typescript
import { useSettingsAnimation } from "./hooks/useSettingsAnimation";

function SettingsModal() {
  const { animationClass, isExiting } = useSettingsAnimation();

  return <div className={`modal ${animationClass}`}>{/* Content */}</div>;
}
```

### Utilities

#### Configuration (`utils/config.ts`)

Acesso a environment variable build-time. Estas constantes só carregam o valor que foi baked no bundle — para a URL **runtime** que o app realmente fala, veja `services/backendUrl` e `hooks/useBackendUrl` abaixo.

```typescript
// Fallback build-time apenas (usado fora do Tauri).
export const BACKEND_URL = import.meta.env.VITE_BACKEND_URL || 'https://api.example.com';

// Debug mode
export const DEBUG = import.meta.env.VITE_DEBUG === 'true';
```

**Uso (build-time apenas, feature flags, debug toggles, …):**

```typescript
import { DEBUG } from '../utils/config';

if (DEBUG) {
  console.log('debug enabled');
}
```

> **Nêo** importe `BACKEND_URL` diretamente para fazer API calls. Resolva a URL em runtime para o `api_url` do core sidecar (set na login screen via `openhuman.config_resolve_api_url`) tomar efeito:
>
> ```typescript
> // Componentes React
> import { useBackendUrl } from '../hooks/useBackendUrl';
> const backendUrl = useBackendUrl();
>
> // Código non-React
> import { getBackendUrl } from '../services/backendUrl';
> const backendUrl = await getBackendUrl();
> ```

#### Deep Link (`utils/deeplink.ts`)

Construa deep link URLs para authentication handoff.

```typescript
// Constrói auth deep link
function buildAuthDeepLink(token: string): string;

// Parseia deep link URL
function parseDeepLink(url: string): { path: string; params: URLSearchParams };
```

**Uso:**

```typescript
import { buildAuthDeepLink } from '../utils/deeplink';

// Constrói URL para browser redirect
const deepLink = buildAuthDeepLink(loginToken);
// → "openhuman://auth?token=abc123"

// No frontend web após auth:
window.location.href = deepLink;
```

#### Desktop Deep Link Listener (`utils/desktopDeepLinkListener.ts`)

Lida com deep links de entrada no app desktop.

```typescript
// Seta listener para deep link events
async function setupDesktopDeepLinkListener(): Promise<void>;
```

**Chamado em main.tsx:**

```typescript
// Lazy import para garantir que Tauri IPC está ready
import('./utils/desktopDeepLinkListener').then(m => {
  m.setupDesktopDeepLinkListener().catch(console.error);
});
```

**O que faz:**

1. Escuta eventos `onOpenUrl` do plugin Tauri deep-link
2. Parseia URLs `openhuman://auth?token=...`
3. Chama Rust command `exchange_token` (bypassa CORS)
4. Armazena session em Redux
5. Navega para `/onboarding` ou `/home`

**Loop prevention:**

```typescript
// Set flag antes de navegaçêo para prevenir reprocessing
localStorage.setItem('deepLinkHandled', 'true');
window.location.replace('/');

// No próximo load, limpa flag
if (localStorage.getItem('deepLinkHandled') === 'true') {
  localStorage.removeItem('deepLinkHandled');
  return; // Nêo processa de novo
}
```

#### URL Opener (`utils/openUrl.ts`)

Cross-platform URL opening.

```typescript
// Abre URL no browser do sistema
async function openUrl(url: string): Promise<void>;
```

**Uso:**

```typescript
import { openUrl } from '../utils/openUrl';

// Abre no browser do sistema (nêo no in-app WebView)
await openUrl('https://telegram.org/auth');
```

**Implementaçêo:**

```typescript
export async function openUrl(url: string): Promise<void> {
  try {
    // Tenta plugin Tauri opener primeiro
    const { open } = await import('@tauri-apps/plugin-opener');
    await open(url);
  } catch {
    // Fallback para browser API
    window.open(url, '_blank');
  }
}
```

### Polyfills (`polyfills.ts`)

Node.js polyfills para ambiente browser.

O pacote npm `telegram` exige Node.js APIs. Estas sêo polyfilled:

```typescript
// polyfills.ts
import { Buffer } from 'buffer';
import process from 'process';
import util from 'util';

window.Buffer = Buffer;
window.process = process;
window.util = util;
```

**Importado no app entry:**

```typescript
// main.tsx
import './polyfills';

// ... resto do app
```

**Vite configuration:**

```typescript
// vite.config.ts
export default defineConfig({
  resolve: { alias: { buffer: 'buffer', process: 'process/browser', util: 'util' } },
  define: { 'process.env': {}, global: 'globalThis' },
});
```

### Types

#### API Types (`types/api.ts`)

```typescript
// Wrapper de API response
interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: string;
}

// API error
interface ApiError {
  code: string;
  message: string;
  details?: unknown;
}

// User interface
interface User {
  id: string;
  firstName: string;
  lastName?: string;
  username?: string;
  email?: string;
  avatar?: string;
  telegramId?: string;
  subscription?: SubscriptionInfo;
  usage?: UsageInfo;
  createdAt: string;
  updatedAt: string;
}
```

#### Onboarding Types (`types/onboarding.ts`)

```typescript
// Definiçêo de onboarding step
interface OnboardingStep {
  id: string;
  title: string;
  component: React.ComponentType<StepProps>;
}

// Props do step component
interface StepProps {
  onNext: () => void;
  onBack: () => void;
}

// Connection option
interface ConnectionOption {
  id: string;
  label: string;
  icon: React.ComponentType;
  description: string;
  comingSoon?: boolean;
}
```

### Static Data

#### Countries (`data/countries.ts`)

Country list para phone number input.

```typescript
interface Country {
  code: string; // "US"
  name: string; // "United States"
  dialCode: string; // "+1"
  flag: string; // "🇺🇸"
}

export const countries: Country[];
```

**Uso:**

```typescript
import { countries } from "../data/countries";

function PhoneInput() {
  const [country, setCountry] = useState(countries[0]);

  return (
    <div>
      <select
        value={country.code}
        onChange={(e) =>
          setCountry(countries.find((c) => c.code === e.target.value))
        }
      >
        {countries.map((c) => (
          <option key={c.code} value={c.code}>
            {c.flag} {c.name} ({c.dialCode})
          </option>
        ))}
      </select>
      <input placeholder="Phone number" />
    </div>
  );
}
```

### Best Practices

#### Hook Dependencies

Sempre inclua dependencies em useEffect:

```typescript
// Good
useEffect(() => {
  on('event', handler);
  return () => off('event', handler);
}, [on, off, handler]);

// Bad — dependencies faltando
useEffect(() => {
  on('event', handler);
  return () => off('event', handler);
}, []);
```

#### Cleanup Functions

Sempre cleanup subscriptions:

```typescript
useEffect(() => {
  const subscription = subscribe();
  return () => subscription.unsubscribe();
}, []);
```

#### Error Boundaries

Envolva chamadas de utility em try-catch:

```typescript
try {
  await openUrl(url);
} catch (error) {
  console.error('Failed to open URL:', error);
  // Comportamento de fallback
}
```

#### Type Safety

Use generics TypeScript para API calls:

```typescript
const user = await apiClient.get<User>('/users/me');
// user é typed como User
```

***
