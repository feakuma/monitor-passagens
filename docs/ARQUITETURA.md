# Monitor de Passagens — Arquitetura e Documentação

Aplicação web (PWA) multiusuário que monitora preços de passagens aéreas e avisa o usuário quando o preço cai, por Telegram, e-mail e notificação push. Também traz análise por IA ("compre agora / aguarde") e busca de preço em milhas.

- **Produção:** https://passagens.fetadeu.com.br (GitHub Pages, `CNAME`)
- **API (proxy):** https://passagens-proxy.felipe-akuma.workers.dev (Cloudflare Worker)

---

## 1. Visão geral dos componentes

| Camada | Arquivo(s) | Onde roda | Papel |
|---|---|---|---|
| Frontend PWA | `index.html`, `js/*.js`, `manifest.json` | GitHub Pages (navegador) | Login, cadastro de alertas, histórico, gráficos, configurações, painel admin |
| Service Worker | `sw.js` | Navegador | Cache offline (`passagens-v3`), recebe push e abre o app ao clicar |
| API / Backend | `worker_fase14.js`, `wrangler.toml` | Cloudflare Workers | Autenticação OTP, CRUD de alertas, admin, convites, push (VAPID), análise IA, milhas |
| Monitoramento | `MultiUser.gs` | Google Apps Script (gatilho por tempo) | Varre os alertas de todos os usuários, busca preços, detecta queda e notifica |
| Legado (1 usuário) | `Codigo.gs` | Google Apps Script | Versão original: alertas na planilha/Properties e comandos pelo bot do Telegram |
| Banco de dados | — | Upstash Redis (REST) | Usuários, sessões, alertas, preços, histórico, push, auditoria |
| CI | `.github/workflows/version.yml` | GitHub Actions | A cada push na `main`, grava `vAAAA.MM.DD · build N` no `index.html` |

---

## 2. Fluxograma geral

```mermaid
flowchart TB
    U([Usuário]) -->|abre| PWA["PWA<br/>index.html + js/*.js<br/>(GitHub Pages)"]
    PWA <-->|cache / push| SW["Service Worker<br/>sw.js"]

    PWA -->|"fetch + Bearer token"| W["Cloudflare Worker<br/>worker_fase14.js"]

    W <-->|REST| R[("Upstash Redis")]
    W -->|OTP, convites| RS["Resend (e-mail)"]
    W -->|Web Push VAPID| WP["Push Service<br/>(navegador)"]
    W -->|análise sob demanda| IA["Anthropic / OpenAI / Gemini"]
    W -->|milhas| AV["apidevoos.dev"]

    T{{"Gatilho de tempo<br/>Apps Script"}} --> GAS["MultiUser.gs<br/>monitorarPassagensMultiUser()"]
    GAS <-->|REST| R
    GAS -->|1º| SERP["SerpAPI<br/>(Google Flights)"]
    GAS -.->|fallback| APIFY["Apify<br/>Google Flights scraper"]
    GAS -->|se analiseIA| IA
    GAS -->|alerta| TG["Telegram Bot"]
    GAS -->|alerta / fallback| RS
    GAS -->|"POST /push/send<br/>X-Admin-Secret"| W

    WP --> SW
    TG --> U
    RS --> U
```

---

## 3. Fluxo de login (OTP por e-mail)

```mermaid
sequenceDiagram
    actor U as Usuário
    participant P as PWA (auth.js)
    participant W as Worker
    participant R as Redis
    participant E as Resend

    U->>P: informa e-mail
    P->>W: POST /auth/request-otp
    W->>R: rate limit rl:otp-req:{ip} (5 / 15 min)
    W->>R: GET usuario:{email}
    W->>R: SET otp:{email} (TTL 10 min)
    W->>E: envia código de 6 dígitos
    E-->>U: e-mail com o código
    U->>P: digita o código
    P->>W: POST /auth/verify-otp
    W->>R: confere otp (máx. 3 tentativas)
    W->>R: SET sessao:{token} (TTL 7 dias)
    W-->>P: token + usuário
    P->>P: localStorage pm_token / pm_usuario
    P->>W: GET /alertas (Bearer token)
```

Novos usuários entram por **convite**: o admin chama `POST /admin/convite`, o Worker envia o link `?convite={token}` por e-mail, e o convidado conclui o cadastro em `POST /convite/{token}`.

---

## 4. Fluxo de monitoramento de preços (núcleo do sistema)

```mermaid
flowchart TD
    A([Gatilho de tempo dispara]) --> B{LockService<br/>tryLock?}
    B -- não --> Z1([Aborta: outra execução ativa])
    B -- sim --> C["getUsuariosAtivos()<br/>SMEMBERS idx:usuarios"]
    C --> D{Para cada usuário}
    D --> E["GET alertas:{email}"]
    E --> F{Para cada alerta}
    F --> G["buscarMelhorVooMU()"]
    G --> G1[SerpAPI]
    G1 -- falhou --> G2[Apify]
    G1 -- ok --> H
    G2 -- ok --> H
    G2 -- falhou --> F
    H["auditLog preco_checado<br/>GET preco:{email}:{id}<br/>RPUSH historico (últimos 30)"] --> I{Preço anterior = 0?}

    I -- "sim (1ª checagem)" --> J[SET preço base]
    J --> K["Notifica 'Alerta ativado'"]

    I -- não --> L[SET novo preço]
    L --> M{"Caiu ≥ percentualMinimo?"}
    M -- não --> F
    M -- sim --> N{usuario.analiseIA?}
    N -- sim --> O["analisarComIAMU()<br/>Claude / GPT / Gemini"]
    N -- não --> P
    O --> P["Notifica 'QUEDA DE PREÇO'"]

    K --> Q
    P --> Q{Tem chatId Telegram?}
    Q -- sim --> Q1[Telegram]
    Q1 -- falhou --> Q2[E-mail Resend]
    Q -- não --> Q2
    Q1 --> S
    Q2 --> S["Push web<br/>POST Worker /push/send"]
    S --> F
    F -- fim --> D
    D -- fim --> Z2([releaseLock])
```

---

## 5. Fluxo do frontend

```mermaid
flowchart LR
    S([Abrir app]) --> V{Sessão no<br/>localStorage?}
    V -- não --> L{"?convite= na URL?"}
    L -- sim --> CV[Tela de cadastro por convite]
    L -- não --> LD[Landing / Login OTP]
    CV --> APP
    LD --> APP
    V -- sim --> APP["inicializarApp()<br/>GET /auth/me + GET /alertas"]
    APP --> T1[Aba Alertas<br/>criar / remover / analisar IA / milhas]
    APP --> T2[Aba Histórico<br/>gráficos Chart.js]
    APP --> T3[Aba Config<br/>Telegram, IA, % mínimo, push]
    APP --> T4[Aba Admin<br/>só isAdmin]
    APP --> PUSH["inicializarPush()<br/>/push/vapidkey → /push/subscribe"]
    APP -. 401 .-> LD
```

Módulos em `js/`:

| Módulo | Responsabilidade |
|---|---|
| `app.js` | Ponto de entrada; inicializa sessão e orquestra módulos via `CustomEvent` (`passagens:login-success`, `passagens:session-expired`, `passagens:reload`) |
| `config.js` | `WORKER_URL`, sessão em `localStorage`, `fetchComTimeout` (15 s), formatação de datas, escape XSS |
| `auth.js` | Login OTP, logout, fluxo de convite |
| `api.js` | Alertas (listar/criar/remover) e análise IA (`/analisar`, timeout 30 s) |
| `ui.js` | Renderização das abas, histórico, busca de milhas |
| `events.js` | Liga os eventos de DOM |
| `calendar.js` | Seletor de datas |
| `charts.js` | Gráficos de histórico (Chart.js 4.4.1) |
| `pwa.js` | Instalação do PWA, push, pull-to-refresh |
| `admin.js` | Painel admin: usuários, convites, auditoria, dashboard |

---

## 6. APIs

### 6.1 API própria — endpoints do Cloudflare Worker

Base: `https://passagens-proxy.felipe-akuma.workers.dev` · CORS liberado apenas para `https://passagens.fetadeu.com.br`.

**Níveis de acesso:** 🌐 público · 🔑 usuário logado (`Authorization: Bearer {token}`) · 👑 admin (sessão com `isAdmin`) · 🔒 `X-Admin-Secret` (uso interno pelo Apps Script / manutenção)

| Método | Rota | Acesso | Descrição |
|---|---|---|---|
| GET | `/ads.txt` | 🌐 | Arquivo do AdSense |
| POST | `/` | 🔑 | Proxy legado para o Apps Script (`APPS_SCRIPT_URL`) |
| POST | `/auth/request-otp` | 🌐 | Envia código de acesso por e-mail (rate limit 5/15 min por IP) |
| POST | `/auth/verify-otp` | 🌐 | Valida o código e cria a sessão (rate limit 10/15 min por IP) |
| GET | `/auth/me` | 🔑 | Dados do usuário logado |
| POST | `/auth/logout` | 🔑 | Encerra a sessão |
| POST | `/auth/config` | 🔑 | Salva preferências (Telegram, IA, % mínimo etc.) |
| GET | `/alertas` | 🔑 | Lista os alertas do usuário, com preço e histórico |
| POST | `/alertas` | 🔑 | Cria um alerta (`origem`, `destino`, `dataIda`, `dataVolta`) |
| DELETE | `/alertas/{indice}` | 🔑 | Remove um alerta e seu preço/histórico |
| POST | `/alertas/milhas` | 🔑 | Busca preço em milhas (requer `buscaMilhas`; cache 6 h) |
| POST | `/analisar` | 🔑 | Análise IA do alerta com o token/provedor do próprio usuário |
| GET | `/push/vapidkey` | 🌐 | Chave pública VAPID |
| POST | `/push/subscribe` | 🔑 | Registra a inscrição de push |
| DELETE | `/push/subscribe` | 🔑 | Remove a inscrição de push |
| POST | `/push/test` | 🔑 | Envia um push de teste para o próprio usuário |
| POST | `/push/send` | 🔒 | Envia push para um e-mail (chamado pelo `MultiUser.gs`) |
| GET | `/convite/{token}` | 🌐 | Consulta um convite |
| POST | `/convite/{token}` | 🌐 | Aceita o convite e cria a conta |
| GET | `/admin/dashboard?de=&ate=` | 👑 | Métricas do período |
| GET | `/admin/usuarios` | 👑 | Lista usuários |
| POST | `/admin/usuarios` | 👑 | Cria usuário |
| POST | `/admin/usuarios/{email}/config` | 👑 | Altera configuração de um usuário |
| GET | `/admin/usuarios/{email}/alertas` | 👑 | Alertas de um usuário |
| GET | `/admin/usuarios/{email}/audit?de=&ate=` | 👑 | Log de auditoria |
| DELETE | `/admin/usuarios/{email}` | 👑 | Remove usuário |
| POST | `/admin/convite` | 👑 | Gera convite e envia por e-mail |
| DELETE | `/admin/convite/{token}` | 👑 | Revoga convite |
| GET | `/redis/ping` | 🔒 | Diagnóstico do Redis |
| GET | `/redis/usuario` | 🔒 | Diagnóstico: lê um usuário |
| GET | `/redis/alertas` | 🔒 | Diagnóstico: lê alertas |
| POST | `/email/teste` | 🔒 | Envia e-mail de teste |

### 6.2 APIs externas utilizadas

| API | Para quê | Usada por | Credencial |
|---|---|---|---|
| **Upstash Redis** (REST) | Banco de dados | Worker, `MultiUser.gs` | `UPSTASH_REDIS_REST_URL/TOKEN`, `UPSTASH_TOKEN` |
| **SerpAPI** (engine Google Flights) | Busca de preços — fonte principal | `MultiUser.gs`, `Codigo.gs` | `SERPAPI_KEY` |
| **Apify** (`johnvc~google-flights-data-scraper…`) | Busca de preços — fallback | `MultiUser.gs` | `APIFY_KEY` |
| **apidevoos.dev** (`/api/v1/flights/search`) | Preços em milhas | Worker | `APIDEVOOS_KEY` |
| **Anthropic** (`/v1/messages`) | Análise IA (padrão) | Worker, `MultiUser.gs`, `Codigo.gs` | token do usuário ou `ANTHROPIC_KEY` |
| **OpenAI** (`/v1/chat/completions`) | Análise IA (alternativa) | Worker, `MultiUser.gs` | token do usuário |
| **Google Gemini** (`gemini-2.0-flash`) | Análise IA (alternativa) | Worker, `MultiUser.gs` | token do usuário |
| **Resend** (`/emails`) | OTP, convites, alertas por e-mail | Worker, `MultiUser.gs` | `RESEND_API_KEY`, `RESEND_KEY` |
| **Telegram Bot API** | Alertas (`sendMessage`) e comandos (`getUpdates`, legado) | `MultiUser.gs`, `Codigo.gs` | `TELEGRAM_TOKEN` |
| **Web Push (VAPID)** | Notificações no navegador | Worker | `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY` |
| **Google AdSense** | Anúncios | Frontend | `ca-pub-7941337038303308` |
| **Chart.js** (cdnjs) | Gráficos | Frontend | — |

---

## 7. Modelo de dados (chaves no Redis)

| Chave | Tipo | Conteúdo / TTL |
|---|---|---|
| `usuario:{email}` | JSON | Perfil: nome, isAdmin, chatId, analiseIA, providerIA, tokenIA, promptIA, percentualMinimo, buscaMilhas |
| `idx:usuarios` | SET | Índice de e-mails (evita `KEYS`) |
| `sessao:{token}` | JSON | `{email, nome, isAdmin}` · 7 dias |
| `otp:{email}` | JSON | `{otp, tentativas}` · 10 min |
| `rl:{chave}` | contador | Rate limit · 15 min |
| `alertas:{email}` | JSON[] | Lista de alertas `{id, origem, destino, dataIda, dataVolta}` |
| `preco:{email}:{alertaId}` | número | Último preço visto |
| `historico:{email}:{alertaId}` | JSON[] | Últimos 30 pontos `{preco, data}` |
| `milhas_cache:{email}:{alertaId}` | JSON | Cache da busca de milhas · 6 h |
| `push:{email}` | JSON | Inscrição Web Push |
| `convite:{token}` / `idx:convites` | JSON / SET | Convites pendentes |
| `audit:{email}:{AAAA-MM-DD}` | LIST | Últimos 200 eventos do dia · 90 dias |

---

## 8. Configuração e deploy

- **Frontend:** push na `main` → GitHub Pages publica; o workflow `version.yml` atualiza a versão no rodapé. `.nojekyll` desativa o Jekyll.
- **Worker:** `wrangler deploy` (nome `passagens-proxy`). Segredos **somente** no Dashboard da Cloudflare ou via `wrangler secret put` — não adicionar `[vars]` no `wrangler.toml`.
  Variáveis: `UPSTASH_REDIS_REST_URL`, `UPSTASH_REDIS_REST_TOKEN`, `RESEND_API_KEY`, `ADMIN_SECRET`, `VAPID_PUBLIC_KEY`, `VAPID_PRIVATE_KEY`, `APIDEVOOS_KEY`.
- **Apps Script:** colar `MultiUser.gs` no projeto, configurar em *Propriedades do script*: `UPSTASH_TOKEN`, `ADMIN_SECRET` (igual ao do Worker), `RESEND_KEY`, `SERPAPI_KEY`, `APIFY_KEY`, `TELEGRAM_TOKEN`, `ANTHROPIC_KEY`. Rodar `verificarPropriedades()` para conferir e criar um gatilho por tempo para `monitorarPassagensMultiUser`.
