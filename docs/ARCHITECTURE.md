# Blueprint Arquitetural — Insta Vortex

> [!IMPORTANT]
> **DOCUMENTAÇÃO TÉCNICA SOB CONTRATO DE SIGILO (NDA)**
>
> Este documento detalha a arquitetura de sistemas, fronteiras de domínio, decisões arquiteturais (ADRs), máquinas de estado, mecanismos de resiliência e estratégia de escala do **Insta Vortex**. Nenhum código-fonte proprietário, segredo ou dado real de produção é exposto neste repositório.

---

## Sumário

1. [Princípios Arquiteturais & Objetivos de Qualidade](#1-princ%C3%ADpios-arquiteturais--objetivos-de-qualidade)
2. [Topologia do Monorepo & Fronteiras de Workspace](#2-topologia-do-monorepo--fronteiras-de-workspace)
3. [Architectural Decision Records (ADRs 01–05)](#3-architectural-decision-records-adrs-0105)
4. [Architectural Decision Records (ADRs 06–10)](#4-architectural-decision-records-adrs-0610)
5. [Máquinas de Estado Formais & Invariantes](#5-m%C3%A1quinas-de-estado-formais--invariantes)
6. [Recuperação de Falhas, Reconciliação no Boot & Zumbis](#6-recupera%C3%A7%C3%A3o-de-falhas-reconcilia%C3%A7%C3%A3o-no-boot--zumbis)
7. [Arquitetura de Backup, Retenção de Dados & Disaster Recovery](#7-arquitetura-de-backup-reten%C3%A7%C3%A3o-de-dados--disaster-recovery)
8. [Estratégia de Escala Horizontal & Evolução Multi-Node](#8-estrat%C3%A9gia-de-escala-horizontal--evolu%C3%A7%C3%A3o-multi-node)
9. [Fluxos Críticos de Ponta a Ponta](#9-fluxos-cr%C3%ADticos-de-ponta-a-ponta)

---

## 1. Princípios Arquiteturais & Objetivos de Qualidade

O design do **Insta Vortex** foi guiado por seis invariantes arquiteturais que governam toda adição de funcionalidade e evolução contínua:

1. **Consistência Transacional Antes de Assincronismo**: Nenhuma tarefa assíncrona é considerada aceita sem persistência ACID prévia no PostgreSQL 16. O enfileiramento no Redis/BullMQ é derivado do estado persistido via **Transactional Outbox Pattern**, eliminando *dual-write bugs*.
2. **Idempotência & Proteção contra Split-Brain**: Todo job de longa duração e todo comando despachado a dispositivos físicos carrega chaves de idempotência e **fencing tokens** monotonicamente crescentes, impedindo que workers atrasados ou reconectados sobrescrevam estado mais recente.
3. **Contratos Tipados como Fonte Única da Verdade**: Validações de entrada, DTOs de resposta, envelopes SSE e frames WebSocket residem em `packages/contracts` (Zod), garantindo paridade estrita entre `apps/web`, `apps/api`, `apps/worker` e `apps/device-bridge`.
4. **Domínio Puro e Testável sem Infraestrutura**: Criptografia `AES-256-GCM`, parser CSV RFC 4180 com defesa contra *CSV Formula Injection*, motor de templates de biografias e geradores sintéticos vivem em `packages/domain`, permitindo execução instantânea de suítes unitárias em Vitest sem containers externos.
5. **Observabilidade Nativa & Segurança por Padrão**: Logs JSON estruturados (Pino) com redação automática de campos sensíveis, streaming SSE em tempo real com replay via `Last-Event-ID` e isolamento de rede Docker sem exposição de portas proibidas no host.
6. **Operabilidade & Recuperação Comprovada**: Migrações versionadas em container dedicado (`migrate`), reconciliação automática de execuções interrompidas no boot do `worker` e backups binários (`pg_dump -Fc`) validados periodicamente via `pg_restore`.

### Atributos de Qualidade Priorizados

| Atributo | Meta Arquitetural | Mecanismo Concreto |
| :--- | :--- | :--- |
| **Confiabilidade** | Zero perda de execuções confirmadas em crash de API/Redis | Transactional Outbox + Reconciliação no boot do `worker` |
| **Consistência** | Zero execução concorrente duplicada no mesmo dispositivo | Fila serializada por `deviceId` + Lease com *Fencing Token* |
| **Performance de Leitura** | Latência constante em listagens com dezenas de milhares de perfis | Paginação por cursor (*Keyset Pagination*) com índices compostos |
| **Performance de UI** | Bundle enxuto e 60fps em dashboards ao vivo | Gráficos SVG nativos + React Query v5 + SSE incremental |
| **Segurança** | Defesa em profundidade em autenticação, dados e transporte | Argon2id, cookies `HttpOnly`, AES-256-GCM, redação Pino, RFC 4180 |
| **Manutenibilidade** | Mudanças isoladas sem regressões silenciosas | Monorepo 7 workspaces + 88+ Vitest + 18 Playwright E2E |

---

## 2. Topologia do Monorepo & Fronteiras de Workspace

O projeto adota um monorepo `pnpm` com **7 workspaces** divididos em duas camadas bem definidas: **`apps/*`** (unidades de deploy independentes) e **`packages/*`** (bibliotecas internas reutilizáveis).

```mermaid
graph LR
    subgraph Apps["Unidades Executáveis (apps/*)"]
        Web["apps/web (React 18 + Vite 6)"]
        API["apps/api (Fastify 4 + Node 22)"]
        Worker["apps/worker (BullMQ + sharp + ImapFlow)"]
        Bridge["apps/device-bridge (WebSocket/ADB)"]
    end

    subgraph Packages["Pacotes Internos (packages/*)"]
        Contracts["packages/contracts (Zod Schemas & Envelopes)"]
        Domain["packages/domain (Business Logic + AES-256-GCM + CSV)"]
        Database["packages/database (Prisma 6 + Migrations)"]
    end

    Web --> Contracts
    API --> Contracts
    API --> Domain
    API --> Database
    Worker --> Contracts
    Worker --> Domain
    Worker --> Database
    Bridge --> Contracts
    Bridge --> Domain
    Domain --> Contracts
    Database --> Contracts
```

### Detalhamento das Fronteiras

- **`packages/contracts`**: Define contratos de requisição/resposta das **69+ rotas REST**, o schema do envelope SSE (`id`, `event`, `executionId`, `timestamp`, `payload`) e os frames do protocolo WebSocket da ponte de dispositivos. Não possui dependência de Node.js específico de servidor para ser consumido com segurança pelo bundle do navegador (`apps/web`).
- **`packages/domain`**: Encapsula todas as regras críticas reutilizadas entre `api`, `worker` e `device-bridge`:
  - Cofre criptográfico **AES-256-GCM** (cifragem, decifragem, validação de AuthTag e versionamento de payload).
  - Parser **CSV/JSON RFC 4180** com neutralização de *CSV Formula Injection* e descarte automático de colunas sensíveis.
  - Geradores sintéticos em massa com garantia de unicidade interna em lote.
  - Motor de renderização e validação de templates de biografias.
- **`packages/database`**: Centraliza o `schema.prisma`, as migrações SQL versionadas, a fábrica do `PrismaClient` com configuração de pool e utilitários de transação interativa e paginação por cursor.
- **`apps/api`**: Camada de entrada HTTP/SSE/WS. Nunca executa tarefas pesadas de CPU (como redimensionamento de imagem ou conexões IMAP longas) no *event loop* principal — delega via escrita transacional no Outbox para o `apps/worker`.
- **`apps/worker`**: Processo dedicado a cargas assíncronas intensivas de CPU/IO: consumo BullMQ, pipeline `sharp`, testes/monitoramento `ImapFlow` + `mailparser`, reconciliação no boot e rotinas cron de retenção.
- **`apps/device-bridge`**: Gateway especializado para conexões WebSocket persistentes com dispositivos Android (`mobile-proxy-app` em Kotlin) e controle ADB serializado, isolando o ciclo de vida de sockets móveis do servidor REST principal.
- **`apps/web`**: SPA compilada pelo Vite 6 e servida via Nginx em produção. Consome exclusivamente REST + SSE através do proxy reverso do mesmo domínio, preservando cookies `HttpOnly` com `SameSite=Lax`.

---

## 3. Architectural Decision Records (ADRs 01–05)

### ADR-01: Monorepo `pnpm` com 7 Workspaces vs Repositórios Separados

- **Status**: Aceito e em Produção.
- **Contexto**: O sistema possui quatro runtimes distintos (`web`, `api`, `worker`, `device-bridge`) que compartilham modelos de dados, enums de estado, regras de validação e utilitários criptográficos. Repositórios separados criariam *drift* de contratos e ciclos lentos de publicação de pacotes internos.
- **Decisão**: Adotar `pnpm workspaces` com 7 pacotes segregados entre `apps/*` e `packages/*`, com resolução de dependências `workspace:*` e builds incrementais em multi-stage Dockerfiles.
- **Consequências**:
  - *Positivas*: Refatorações atômicas de contrato (uma alteração em `packages/contracts` aponta imediatamente quebras de tipo em `web`, `api`, `worker` e `device-bridge` em tempo de compilação); reuso real de código sem duplicação.
  - *Trade-offs*: Requer disciplina de fronteiras (ex.: impedir que `apps/web` importe módulos Node-only de `packages/domain`) e Dockerfiles otimizados para aproveitar cache de camadas por workspace.

### ADR-02: Fastify 4 + Zod Contracts como Core da API

- **Status**: Aceito e em Produção.
- **Contexto**: A API expõe **69+ rotas REST**, streaming **SSE** contínuo e integração **WebSocket**, exigindo baixa latência, serialização eficiente, suporte nativo a plugins encapsulados e logging estruturado com redação de segredos.
- **Decisão**: Adotar **Fastify 4** sobre **Node.js 22 LTS**, integrado aos schemas Zod de `packages/contracts` e logger **Pino** nativo.
- **Consequências**:
  - *Positivas*: Pipeline de ciclo de vida previsível (`onRequest` → `preParsing` → `preValidation` → `preHandler` → `handler`), redação de segredos no Pino em nível de serialização, throughput superior e baixo consumo de memória.
  - *Trade-offs*: Exige padronização explícita de plugins e hooks para tratamento de erros e escopo de autenticação, resolvidos por meio de módulos de bootstrap bem definidos em `apps/api`.

### ADR-03: Transactional Outbox Pattern sobre PostgreSQL 16 + BullMQ 5

- **Status**: Aceito e em Produção.
- **Contexto**: Criar uma execução no PostgreSQL e em seguida chamar `queue.add()` no Redis configura o clássico problema de *dual-write*: se a API cair ou o Redis oscilar entre o `COMMIT` e o `enqueue`, a execução fica eternamente em `PENDING` sem nunca ser processada; se o `enqueue` ocorrer antes do `COMMIT`, o worker pode ler um registro inexistente.
- **Decisão**: Gravar o registro da execução **e** o evento correspondente na tabela `outbox_events` dentro da **mesma transação ACID** do PostgreSQL. Um relay/dispatcher dedicado lê eventos pendentes com `FOR UPDATE SKIP LOCKED`, publica os jobs idempotentes no **BullMQ 5** (usando `jobId` determinístico) e marca o outbox como publicado.
- **Consequências**:
  - *Positivas*: Garantia *at-least-once* de despacho com tolerância total a quedas temporárias do Redis; rastreabilidade completa de eventos pendentes; acoplamento zero entre disponibilidade momentânea da fila e sucesso da transação HTTP.
  - *Trade-offs*: Pequena latência adicional (tipicamente dezenas de milissegundos) compensada por notificação otimista pós-commit e polling de fallback.

### ADR-04: Fencing Tokens & Distributed Leases para Workers e Ponte de Dispositivos

- **Status**: Aceito e em Produção.
- **Contexto**: Em sistemas distribuídos, um worker ou sessão de dispositivo pode sofrer pausa longa de GC, travamento de rede ou timeout de ADB, levando o coordenador a expirar seu *lease* e atribuir a mesma tarefa ou dispositivo a outro executor. Se o executor antigo "acordar", pode enviar escritas obsoletas (*split-brain*).
- **Decisão**: Associar a cada aquisição de lease um **fencing token** inteiro monotonicamente crescente persistido no PostgreSQL. Toda mutação de estado de tarefa e todo frame crítico enviado via `device-bridge` valida `incomingToken === currentLeaseToken`. Qualquer operação com token inferior é rejeitada imediatamente com erro de conflito (`409` / `STALE_FENCING_TOKEN`).
- **Consequências**:
  - *Positivas*: Eliminação matemática de condições de corrida por *zombie workers*; segurança determinística no despacho para aparelhos Android físicos.
  - *Trade-offs*: Exige que todas as operações de atualização de progresso e conclusão passem pela verificação de token na cláusula `WHERE` atômica.

### ADR-05: Server-Sent Events (SSE) com Envelope Estruturado e Replay via `Last-Event-ID`

- **Status**: Aceito e em Produção.
- **Contexto**: A interface precisa exibir progresso em tempo real de execuções em lote, logs de tarefas e eventos do sistema sem sobrecarregar o banco com polling HTTP frequente, e sem a complexidade bidirecional desnecessária de WebSockets para consumo de telemetria unidirecional.
- **Decisão**: Implementar um endpoint SSE autenticado (via cookie `HttpOnly`) que emite envelopes padronizados contendo `id` sequencial monotônico. Ao reconectar após queda de rede ou troca de aba, o cliente envia o cabeçalho padrão `Last-Event-ID` (ou query param equivalente em fallback), permitindo que a API faça **replay ordenado** dos eventos perdidos diretamente do histórico persistido antes de retomar o stream ao vivo.
- **Consequências**:
  - *Positivas*: Funciona nativamente através de proxies HTTP/Nginx com `X-Accel-Buffering: no`; reconexão transparente; zero perda de transições de estado durante oscilações de rede; menor custo operacional que manter milhares de conexões WS bidirecionais no frontend.
  - *Trade-offs*: Exige *heartbeats* periódicos (`: ping\n\n`) para evitar encerramento por idle timeout de proxies intermediários e política de retenção para limitar o tamanho da tabela de histórico de eventos.

---

---

## 4. Architectural Decision Records (ADRs 06–10)

### ADR-06: Nginx Reverse Proxy com Docker Embedded DNS Resolver (`127.0.0.11`) e `client_max_body_size 20m`

- **Status**: Aceito e em Produção.
- **Contexto**: Em stacks Docker Compose onde containers de aplicação (`api`, `device-bridge`) podem ser recriados ou reiniciados independentemente durante deploys ou falhas, o Nginx resolve o hostname do upstream apenas no boot quando configurado de forma estática (`proxy_pass http://api:3000`). Se o container `api` receber um novo IP na rede Docker, o Nginx passa a retornar `502 Bad Gateway` indefinidamente até ser reiniciado. Além disso, o limite padrão de `1MB` do Nginx bloqueava uploads legítimos de mídia de alta resolução.
- **Decisão**: Configurar explicitamente o resolver DNS interno do Docker (`resolver 127.0.0.11 valid=10s ipv6=off;`), utilizar variáveis dinâmicas para os upstreams (`set $api_upstream ...`) forçando re-resolução periódica, ajustar `client_max_body_size 20m` para suportar o pipeline de mídia e desabilitar buffering (`proxy_buffering off; proxy_cache off;`) nas rotas SSE.
- **Consequências**:
  - *Positivas*: Resiliência automática a restarts de containers sem *downtime* em cascata; suporte confiável a uploads de 20MB; entrega instantânea de eventos SSE sem retenção em buffer do proxy.
  - *Trade-offs*: Exige cuidado extra na reescrita de URI ao usar variáveis no `proxy_pass`, validado integralmente pelos testes E2E do Playwright contra a stack containerizada.

### ADR-07: Keyset / Cursor-Based Pagination para Listagens em Larga Escala

- **Status**: Aceito e em Produção.
- **Contexto**: Em tabelas de perfis, logs e tarefas com dezenas de milhares de registros, a paginação clássica baseada em `OFFSET` obriga o PostgreSQL a varrer e descartar milhares de tuplas antes de retornar a página solicitada, degradando linearmente ($O(N)$) e sofrendo duplicação ou salto de linhas quando registros são inseridos durante a navegação.
- **Decisão**: Padronizar paginação por cursor opaco codificado em Base64URL contendo o par determinístico `(createdAt, id)`, suportado por índices compostos `(created_at DESC, id DESC)` no PostgreSQL 16.
- **Consequências**:
  - *Positivas*: Latência estável $O(\log N)$ tanto na página 1 quanto na página 500; navegação consistente mesmo sob inserções concorrentes de geradores sintéticos ou importações em lote.
  - *Trade-offs*: Não permite salto arbitrário direto para "página 47" (substituído por filtros ricos por tags, busca e intervalo temporal, muito mais eficazes para operadores reais).

### ADR-08: Gráficos SVG Nativos no React sem Bibliotecas Pesadas de Charting

- **Status**: Aceito e em Produção.
- **Contexto**: Bibliotecas tradicionais de gráficos (como Chart.js, Recharts ou ECharts) adicionam centenas de kilobytes ao bundle inicial, introduzem dependências transitivas complexas e frequentemente lutam contra o sistema de temas do Tailwind CSS 3 e atualizações incrementais rápidas via SSE.
- **Decisão**: Construir os **4 gráficos analíticos** do painel (barras, rosca/donut, área temporal e barras comparativas) como componentes **React + SVG nativos**, recebendo séries já agregadas diretamente pelo PostgreSQL 16.
- **Consequências**:
  - *Positivas*: Bundle drasticamente menor no Vite 6, controle absoluto de tipografia, cores, responsividade e acessibilidade (`aria-label`, `<title>`, foco por teclado), além de renderização fluida a 60fps.
  - *Trade-offs*: Requer testes unitários específicos para funções de escala/normalização de eixos e tratamento de estados vazios (*empty states*) ou séries com valores extremos.

### ADR-09: Criptografia de Domínio Centralizada (`AES-256-GCM` em `packages/domain`)

- **Status**: Aceito e em Produção.
- **Contexto**: Credenciais sensíveis (como senhas de caixas IMAP e parâmetros de conexão de rede) são gravadas por `apps/api` e lidas/decifradas por `apps/worker`. Espalhar lógica criptográfica entre múltiplos aplicativos cria alto risco de divergência de IV, algoritmo, encoding ou tratamento de erros.
- **Decisão**: Centralizar toda a implementação criptográfica **AES-256-GCM** em um módulo dedicado e auditável dentro de `packages/domain`, utilizando IV aleatório de 96 bits (12 bytes) gerado por CSPRNG a cada operação, `AuthTag` de 128 bits para integridade autenticada e formato de envelope versionado (`v1:<iv>:<tag>:<ciphertext>`).
- **Consequências**:
  - *Positivas*: Garantia de uso consistente do mesmo algoritmo em toda a plataforma; cobertura rigorosa por testes unitários em Vitest (incluindo detecção de adulteração de ciphertext/tag e unicidade de IV para o mesmo plaintext); preparação nativa para rotação de chaves via prefixo de versão.
  - *Trade-offs*: A chave mestra nunca é armazenada no banco de dados, exigindo gestão disciplinada de variáveis de ambiente e backup seguro da chave em cofre externo pelo operador.

### ADR-10: Pipeline de Mídia Local com `sharp` (WebP `300×300`) e Auditoria de Volumes

- **Status**: Aceito e em Produção.
- **Contexto**: Armazenar imagens originais de até 20MB dentro do PostgreSQL inflaria rapidamente os backups `pg_dump`, degradaria o *shared buffers* e tornaria o banco um gargalo de I/O. Por outro lado, servir imagens brutas de câmeras diretamente nas grades do frontend destruiria a performance de rede.
- **Decisão**: Persistir apenas metadados e hashes no PostgreSQL 16, gravar os binários em volume Docker dedicado e delegar ao `apps/worker` (via BullMQ) o processamento assíncrono com **`sharp`** para gerar miniaturas `300×300 WebP` sem metadados EXIF, acompanhado de um job periódico de verificação de integridade entre banco e sistema de arquivos.
- **Consequências**:
  - *Positivas*: Backups de banco leves e rápidos; carregamento instantâneo de galerias com miniaturas WebP de poucos kilobytes; detecção proativa de arquivos corrompidos ou órfãos.
  - *Trade-offs*: Exige inclusão do volume de mídia na estratégia global de backup de infraestrutura e tratamento gracioso na UI enquanto a miniatura está em estado `PROCESSING`.

---

## 5. Máquinas de Estado Formais & Invariantes

Para eliminar estados ambíguos em operações distribuídas, tanto as **Execuções (Lotes)** quanto as **Tarefas Individuais** e **Sessões de Dispositivos** obedecem a máquinas de estado finitas com transições validadas no servidor.

### 5.1 Máquina de Estados — Execução em Lote (`Execution`)

```mermaid
stateDiagram-v2
    [*] --> QUEUED : Criação + Transactional Outbox
    QUEUED --> RUNNING : Worker adquire Lease (Fencing Token++)
    QUEUED --> CANCELLED : Cancelamento antes do início

    RUNNING --> PAUSED : Comando de Pausa Cooperativa
    RUNNING --> COMPLETED : 100% das tarefas finalizadas com sucesso
    RUNNING --> COMPLETED_WITH_ERRORS : Finalizado com falhas parciais
    RUNNING --> FAILED : Erro fatal ou limite de falhas excedido
    RUNNING --> CANCELLED : Cancelamento Gracioso pelo Operador
    RUNNING --> RECOVERING : Crash detectado / Lease expirado no boot

    PAUSED --> RUNNING : Comando de Retomada (Novo Lease)
    PAUSED --> CANCELLED : Cancelamento enquanto pausada

    RECOVERING --> RUNNING : Reconciliação concluída e reenfileirada
    RECOVERING --> FAILED : Limite máximo de recuperações atingido

    COMPLETED --> [*]
    COMPLETED_WITH_ERRORS --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

### 5.2 Máquina de Estados — Tarefa Individual (`ExecutionItem`)

```mermaid
stateDiagram-v2
    [*] --> PENDING : Criada com o lote
    PENDING --> DISPATCHED : Outbox -> BullMQ (jobId idempotente)
    DISPATCHED --> PROCESSING : Worker inicia com Fencing Token
    PROCESSING --> SUCCEEDED : Concluída com confirmação atômica
    PROCESSING --> RETRY_SCHEDULED : Erro transitório (backoff exponencial)
    RETRY_SCHEDULED --> PROCESSING : Nova tentativa com Fencing Token++
    PROCESSING --> FAILED : Erro permanente ou retries esgotados
    PENDING --> SKIPPED : Execução pai cancelada
    DISPATCHED --> SKIPPED : Execução pai cancelada antes do lock
    SUCCEEDED --> [*]
    FAILED --> [*]
    SKIPPED --> [*]
```

### Matriz de Invariantes de Transição

| Entidade | Invariante Obrigatória | Garantia Técnica |
| :--- | :--- | :--- |
| **Execution** | Uma execução em estado terminal (`COMPLETED`, `FAILED`, `CANCELLED`) nunca volta para `RUNNING`. | Cláusula `WHERE status NOT IN (...)` na atualização SQL atômica. |
| **ExecutionItem** | Um item `SUCCEEDED` nunca é reprocessado mesmo em retry de fila BullMQ. | Verificação de idempotência pré-execução + `jobId` determinístico. |
| **Fencing Token** | Nenhuma mutação de progresso ou conclusão é aceita se `token < current_fencing_token`. | Predicado `AND fencing_token = $token` em todas as queries de update. |
| **Device Session** | Apenas um comando pode estar `IN_FLIGHT` por `deviceId` em qualquer instante. | Fila serializada em memória no `device-bridge` + lock lógico por aparelho. |
| **Pause / Resume** | Pausar uma execução não mata tarefas já em meio a commit crítico; impede apenas novos despachos. | Checagem cooperativa do estado da execução pai antes de cada `ExecutionItem`. |

---

---

## 6. Recuperação de Falhas, Reconciliação no Boot & Zumbis

Em sistemas distribuídos reais, falhas de processo (OOM kill, reinicialização do host Docker, queda momentânea do Redis ou perda de conexão de um dispositivo) não são exceções raras — são eventos esperados. O **Insta Vortex** foi arquitetado para se autorrecuperar sem intervenção manual.

### 6.1 Protocolo de Reconciliação no Boot do `apps/worker`

Sempre que o container `worker` inicia (após deploy, crash ou restart do servidor), uma rotina determinística de reconciliação executa antes da abertura total do consumo de filas:

```mermaid
flowchart TD
    Boot["Boot do Container apps/worker"]
    ScanExec["1. Busca Execuções em RUNNING com lease_expires_at < NOW()"]
    CheckItems["2. Inspeciona ExecutionItems em PROCESSING sem heartbeat ativo"]
    BumpToken["3. Incrementa fencing_token (T -> T + 1) em Transação ACID"]
    Requeue["4. Regrava evento no Outbox / Reenfileira itens pendentes no BullMQ"]
    EmitSSE["5. Emite evento SSE execution.recovered para operadores"]
    Ready["6. Worker entra em modo normal de consumo"]

    Boot --> ScanExec --> CheckItems --> BumpToken --> Requeue --> EmitSSE --> Ready
```

### 6.2 Cenários de Falha e Comportamento Esperado

| Cenário de Falha | Detecção | Ação Automática do Sistema | Impacto ao Operador |
| :--- | :--- | :--- | :--- |
| **Crash do `apps/worker` no meio de um lote** | Lease expirado no PostgreSQL + reconciliação no boot | Incrementa `fencing_token`, reverte itens `PROCESSING` inacabados para `RETRY_SCHEDULED` e retoma automaticamente | Lote conclui sem duplicar itens já `SUCCEEDED`; UI exibe evento de recuperação via SSE |
| **Redis reinicia ou fica temporariamente indisponível** | Outbox Relay mantém eventos com `publishedAt IS NULL` | Assim que o Redis retorna, o Relay republica todos os eventos pendentes com `jobId` idempotente | Zero perda de execuções aceitas pela API |
| **Container `api` recriado com novo IP Docker** | Nginx utiliza `resolver 127.0.0.11 valid=10s` | Nginx resolve automaticamente o novo IP interno sem necessidade de restart manual | Reconexão transparente do cliente SSE via `Last-Event-ID` |
| **Worker "Zumbi" acorda após longa pausa de GC** | Comparação atômica `WHERE fencing_token = $token` | PostgreSQL retorna `0 rows affected`; worker zumbi aborta escrita imediatamente | Zero corrupção de estado ou sobrescrita retroativa |
| **Queda de rede no navegador durante execução longa** | `EventSource.onerror` no `apps/web` | Backoff exponencial + envio automático do header `Last-Event-ID` | Replay exato dos eventos perdidos sem recarregar a página |
| **Dispositivo Android desconecta durante comando ADB** | Ausência de heartbeat / `ws.close` no `device-bridge` | Comando atual expira com erro classificado; fila do aparelho é limpa; dispositivo passa a `OFFLINE` | Orquestrador aplica retry ou sinaliza falha granular no painel |

---

## 7. Arquitetura de Backup, Retenção de Dados & Disaster Recovery

A continuidade de negócio do **Insta Vortex** não depende de backups manuais ad-hoc. O stack Docker Compose incorpora um serviço dedicado de **`backup`** operando em conjunto com o PostgreSQL 16.6 Alpine.

### 7.1 Pipeline Automatizado de Backup & Validação

```mermaid
flowchart LR
    PG["PostgreSQL 16.6 Alpine"]
    Dump["Serviço backup: pg_dump -Fc (Formato Custom Comprimido)"]
    Vol["Volume de Backups (/backups)"]
    Rotate["Rotação Automática (Retenção por Janela)"]
    Verify["Validação Periódica: pg_restore --list & Restore em Instância Efêmera"]

    PG --> Dump --> Vol --> Rotate
    Vol -.-> Verify
```

- **Formato Binário Custom (`pg_dump -Fc`)**: produz arquivos compactados, com suporte nativo a restauração paralela (`pg_restore -j`), restauração seletiva de tabelas e verificação estrutural de integridade.
- **Rotação Automática**: remove dumps antigos conforme política de retenção configurada, impedindo saturação do disco do host.
- **Restauração Validada via `pg_restore`**: backups não testados não são backups. O fluxo operacional inclui script dedicado de validação que testa o `pg_restore` em banco isolado e confirma contagem de tabelas críticas e integridade de schema.
- **Separação entre Dados e Chave Criptográfica**: o dump contém apenas credenciais cifradas em **AES-256-GCM** e hashes **Argon2id/SHA-256**. A chave mestra (`ENCRYPTION_KEY`) é mantida separadamente fora do volume de backup do banco.

### 7.2 Objetivos de Recuperação (RPO / RTO)

| Métrica | Alvo Operacional | Estratégia de Suporte |
| :--- | :--- | :--- |
| **RPO (Recovery Point Objective)** | Janela do ciclo agendado de `pg_dump -Fc` (configurável por ambiente) | Execução automatizada via container `backup` + volume persistente |
| **RTO (Recovery Time Objective)** | < 15 minutos para reconstrução completa do stack | Docker Compose reprodutível + `migrate` automático + `pg_restore -Fc` |

---

## 8. Estratégia de Escala Horizontal & Evolução Multi-Node

Embora a entrega padrão em produção opere com eficiência máxima em um único servidor Docker de médio porte (graças ao baixo footprint do Fastify 4, Node.js 22, PostgreSQL 16 e gráficos SVG nativos), a arquitetura foi intencionalmente desenhada para **escalar horizontalmente sem reescrita estrutural**.

### Matriz de Escalabilidade por Componente

| Componente | Estado Atual | Caminho de Escala Horizontal | Pré-requisito Arquitetural (Já Atendido) |
| :--- | :--- | :--- | :--- |
| **`apps/web` (Nginx + SPA)** | 1 réplica (estático + proxy) | Múltiplas réplicas atrás de Load Balancer / CDN | SPA 100% stateless; assets com hash imutável do Vite 6 |
| **`apps/api` (Fastify 4)** | 1+ réplicas | Múltiplas réplicas atrás de LB com *sticky* opcional para SSE | Sessões stateful no PostgreSQL (não em memória); Outbox transacional; replay SSE via banco |
| **`apps/worker` (BullMQ)** | 1+ réplicas | Escala linear de réplicas por tipo de fila (`media`, `imap`, `executions`) | BullMQ distribuído via Redis; `FOR UPDATE SKIP LOCKED` no Outbox; **Fencing Tokens** |
| **`apps/device-bridge`** | 1 réplica (hub WS) | Sharding por `deviceId` (hash consistente) + Redis Pub/Sub para roteamento | Protocolo WS stateless na borda de autenticação; filas isoladas por `deviceId` |
| **`PostgreSQL 16`** | 1 instância primária | Read Replicas para consultas analíticas do Dashboard + PgBouncer | Queries de telemetria isoladas; paginação por cursor reduzindo scans |
| **`Redis`** | 1 instância | Redis Sentinel / Cluster dedicado para BullMQ | Separação lógica de prefixos de fila e jobs idempotentes |

### Gargalos Monitorados & Mitigações

1. **CPU em Processamento de Imagens (`sharp`)**: mitigado isolando o `apps/worker` em container próprio com concorrência controlada na fila `media.processing`, permitindo subir réplicas extras dedicadas exclusivamente a mídia sob demanda.
2. **Conexões Simultâneas em SSE**: mitigado por *heartbeats* eficientes, headers `X-Accel-Buffering: no`, fechamento limpo em `req.raw.on('close')` e replay paginado a partir do PostgreSQL.
3. **Crescimento de Tabelas de Eventos & Sessões**: mitigado pelos jobs automáticos de retenção no `apps/worker` e índices parciais focados apenas em registros ativos.

---

## 9. Fluxos Críticos de Ponta a Ponta

### 9.1 Fluxo de Importação Inteligente CSV/JSON (Preview → Revalidação → Commit)

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operador (apps/web)
    participant API as apps/api
    participant Domain as packages/domain (RFC 4180)
    participant PG as PostgreSQL 16

    Op->>API: POST /api/imports/preview (arquivo CSV/JSON)
    API->>Domain: Parse RFC 4180 + Strip Colunas Sensíveis + Anti-Formula Injection
    Domain->>Domain: Valida cada linha com Zod (packages/contracts)
    API->>PG: Consulta duplicatas existentes em lote
    API-->>Op: 200 OK (Resumo: válidas, inválidas, duplicadas, colunas descartadas)

    Op->>API: POST /api/imports/commit (payload + opções de conflito)
    Note over API,Domain: Revalidação Server-Side Obrigatória (Zero Trust no Cliente)
    API->>Domain: Reexecuta Parse + Sanitização + Validação Zod
    API->>PG: BEGIN TRANSACTION (Bulk Insert controlado + Constraints UNIQUE)
    PG-->>API: COMMIT OK
    API-->>Op: 201 Created (Relatório final auditável)
```

### 9.2 Fluxo de Pausa, Retomada e Cancelamento de Execução

```mermaid
sequenceDiagram
    autonumber
    participant Op as Operador (apps/web)
    participant API as apps/api
    participant PG as PostgreSQL 16
    participant Worker as apps/worker

    Op->>API: POST /api/executions/:id/pause
    API->>PG: UPDATE executions SET status = 'PAUSED' WHERE id = :id AND status = 'RUNNING'
    API->>PG: INSERT execution_events (type = 'execution.paused')
    API-->>Op: 200 OK (SSE notifica UI imediatamente)

    Note over Worker,PG: Worker verifica estado antes do próximo item
    Worker->>PG: SELECT status FROM executions WHERE id = :id
    Worker->>Worker: Detecta PAUSED -> interrompe despacho de novos itens graciosamente

    Op->>API: POST /api/executions/:id/resume
    API->>PG: BEGIN TX: status = 'RUNNING', fencing_token++, INSERT outbox_events (EXECUTION_RESUMED)
    API-->>Op: 200 OK
    Note over Worker,PG: Outbox Relay reenfileira apenas itens PENDING restantes
```

### 9.3 Resumo das Garantias Arquiteturais

- **Nenhuma escrita silenciosa sem contrato**: todas as 69+ rotas REST, o canal SSE e o gateway WebSocket validam dados contra `packages/contracts`.
- **Nenhuma fila desacoplada da verdade relacional**: PostgreSQL 16 é a fonte única de verdade; Redis/BullMQ atua como motor de despacho de alta velocidade alimentado pelo Transactional Outbox.
- **Nenhuma operação destrutiva sem rastro**: logs estruturados Pino (com segredos redigidos), eventos de execução persistidos e backups validados com `pg_restore` formam a rede de segurança operacional completa da plataforma.

---

## 10. Especificação Detalhada de Contratos & Protocolos (`packages/contracts`)

O pacote **`packages/contracts`** atua como a espinha dorsal de tipagem e validação de todo o monorepo. Ele não possui efeitos colaterais nem dependências de runtime de servidor, permitindo que o mesmo schema Zod valide formulários no `apps/web` (via React Hook Form), payloads HTTP no `apps/api`, jobs no `apps/worker` e frames WebSocket no `apps/device-bridge`.

### 10.1 Contrato Padronizado de Respostas HTTP & Paginação por Cursor

Todas as **69+ rotas REST** obedecem a envelopes previsíveis, facilitando tratamento global de erros no TanStack React Query v5 e auditoria de incidentes:

```text
// Resposta de Listagem Paginada por Cursor (Keyset Pagination)
{
  "data": [ ... ],
  "pageInfo": {
    "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI2LTA1LTEyVDE0OjAwOjAwLjAwMFoiLCJpZCI6Ii4uLiJ9",
    "hasNextPage": true,
    "limit": 50
  },
  "meta": {
    "requestId": "req_01J..."
  }
}

// Resposta de Erro Normalizada (RFC-like)
{
  "error": {
    "code": "STALE_FENCING_TOKEN | VALIDATION_ERROR | SESSION_REVOKED | ...",
    "message": "Descrição segura orientada ao operador",
    "details": [ { "path": "field", "message": "Motivo da validação" } ],
    "requestId": "req_01J..."
  }
}
```

### 10.2 Catálogo de Eventos SSE (`packages/contracts`)

| Evento (`event`) | Origem | Ação no Frontend (`apps/web`) |
| :--- | :--- | :--- |
| `execution.created` | `apps/api` (via Outbox) | Insere nova execução na listagem e inicia assinatura visual |
| `execution.started` | `apps/worker` | Atualiza status para `RUNNING` e exibe timestamp de início |
| `execution.item.progress` | `apps/worker` | Incrementa barra de progresso e adiciona linha no console ao vivo |
| `execution.item.failed` | `apps/worker` | Registra falha granular com código de erro e status de retry |
| `execution.paused` | `apps/api` | Atualiza estado para `PAUSED` e habilita controle de retomada |
| `execution.resumed` | `apps/api` | Atualiza estado para `RUNNING` com novo `fencingToken` |
| `execution.recovered` | `apps/worker` (boot) | Notifica operador que lote interrompido foi reconciliado automaticamente |
| `execution.completed` | `apps/worker` | Finaliza progresso e invalida queries dos 4 gráficos SVG do dashboard |
| `media.processed` | `apps/worker` (`sharp`) | Substitui *skeleton* pela miniatura `300×300 WebP` recém-gerada |
| `imap.health.updated` | `apps/worker` (`ImapFlow`) | Atualiza badge de conectividade e latência da conta IMAP |
| `device.status.changed` | `apps/device-bridge` | Atualiza indicador online/offline e telemetria do aparelho Android |

### 10.3 Catálogo Completo de Frames WebSocket (`device-bridge`)

Todo tráfego entre `apps/device-bridge` e o companion Android (`mobile-proxy-app` em Kotlin) utiliza frames JSON validados por Zod:

| Tipo de Frame | Direção | Campos Principais | Semântica de Protocolo |
| :--- | :---: | :--- | :--- |
| `AUTH` | Android → Bridge | `deviceId`, `token`, `appVersion`, `capabilities` | Handshake inicial obrigatório; sem `AUTH` válido o socket é encerrado |
| `AUTH_OK` | Bridge → Android | `sessionId`, `fencingToken`, `heartbeatIntervalMs` | Confirma pareamento e entrega o `fencingToken` monotônico da sessão |
| `PING` | Android → Bridge | `sessionId`, `fencingToken`, `batteryPct`, `adbReady` | Mantém conexão viva e reporta telemetria de saúde do aparelho |
| `PONG` | Bridge → Android | `serverTime` | Confirma recepção de heartbeat e permite cálculo de RTT |
| `EXEC_CMD` | Bridge → Android | `commandId`, `fencingToken`, `action`, `timeoutMs`, `payload` | Despacha comando serializado exclusivo para o aparelho |
| `CMD_PROGRESS` | Android → Bridge | `commandId`, `fencingToken`, `step`, `pct` | Reporta avanço intermediário de comandos longos |
| `CMD_RESULT` | Android → Bridge | `commandId`, `fencingToken`, `status`, `durationMs`, `output` | Encerra comando atual e libera a fila do `deviceId` para o próximo item |
| `ERROR` | Bidirecional | `code`, `message`, `commandId?`, `fatal` | Sinaliza erro protocolar, token expirado ou falha de execução |
| `REVOKE` | Bridge → Android | `reason` | Encerra sessão imediatamente após revogação administrativa do token |

---

## 11. Arquitetura de Persistência, Índices & Otimização PostgreSQL 16

O **PostgreSQL 16.6 Alpine** é a única fonte de verdade durável do Insta Vortex. A modelagem física foi ajustada para equilibrar alta taxa de escrita (outbox, eventos SSE, updates de itens) com leituras analíticas rápidas para o dashboard.

### 11.1 Estratégia de Indexação

| Tabela / Padrão de Acesso | Tipo de Índice | Objetivo de Performance |
| :--- | :--- | :--- |
| **Listagem de Perfis (Cursor)** | B-Tree composto `(created_at DESC, id DESC)` | Garante paginação por cursor $O(\log N)$ sem *full table scan* |
| **Filtro por Status + Arquivamento** | B-Tree composto `(archived_at, status, created_at DESC)` | Acelera abas operacionais separando perfis ativos dos arquivados |
| **Outbox Pendente** | **Índice Parcial** `(id ASC) WHERE published_at IS NULL` | Mantém o índice minúsculo (apenas eventos não publicados), tornando o polling do relay instantâneo |
| **Replay SSE (`Last-Event-ID`)** | B-Tree sequencial `(seq ASC)` + `(execution_id, seq ASC)` | Entrega replay ordenado de eventos perdidos em leitura sequencial de índice |
| **Validação de Sessão** | B-Tree único `UNIQUE (token_hash)` | Lookup em sub-milissegundo em toda requisição autenticada via cookie |
| **Reconciliação de Leases** | Índice parcial `(lease_expires_at) WHERE status = 'RUNNING'` | Permite ao `apps/worker` localizar execuções órfãs no boot sem varrer execuções históricas |

### 11.2 Padrões de Concorrência SQL

- **`FOR UPDATE SKIP LOCKED`**: utilizado no Outbox Relay para permitir que múltiplas instâncias de worker consumam eventos pendentes em paralelo sem bloqueio mútuo (*lock contention*) nem duplicidade de leitura.
- **Updates Condicionais com Fencing Token**: todas as transições críticas utilizam predicados atômicos (`WHERE id = $1 AND fencing_token = $2 AND status = $3`), transferindo a arbitragem final de concorrência para o motor ACID do PostgreSQL.
- **Agregações Analíticas Diretas**: os 4 gráficos SVG do dashboard executam agregações compactas (`COUNT`, `GROUP BY`, `date_trunc`) diretamente no banco, trafegando apenas poucos kilobytes de séries agregadas em JSON para o `apps/web`.
- **Transações Curtas**: operações externas lentas (handshakes IMAP via `ImapFlow`, processamento `sharp` ou espera de resposta WebSocket no `device-bridge`) **nunca** ocorrem dentro de uma transação SQL aberta, prevenindo esgotamento do pool de conexões do Prisma 6.

---

---

## 12. Engenharia de Build, Multi-Stage Dockerfiles & Pipeline de Migrações (`migrate`)

A entrega em produção do **Insta Vortex** foi estruturada para que qualquer subida, atualização ou recuperação de desastre seja **100% determinística**, sem passos manuais em SSH ou desvios entre desenvolvimento e produção.

### 12.1 Arquitetura de Build Multi-Stage em Monorepo `pnpm`

Cada aplicação executável (`apps/web`, `apps/api`, `apps/worker`, `apps/device-bridge`) é empacotada via **Dockerfile multi-stage** otimizado para cache de camadas do `pnpm`:

```mermaid
flowchart LR
    Base["Stage 1: Base Node 22 + pnpm"]
    Deps["Stage 2: pnpm fetch --frozen-lockfile (Cache de Dependências)"]
    Build["Stage 3: Build TypeScript / Vite / Prisma Generate"]
    Prune["Stage 4: pnpm deploy / Prune devDependencies"]
    Runtime["Stage 5: Imagem Final Mínima (Non-Root User)"]

    Base --> Deps --> Build --> Prune --> Runtime
```

- **Estágio `deps`**: copia exclusivamente `pnpm-lock.yaml`, `pnpm-workspace.yaml` e os `package.json` dos 7 workspaces, garantindo que alterações de código-fonte não invalidem o cache de instalação de dependências.
- **Estágio `build`**: compila `packages/contracts` → `packages/domain` → `packages/database` (gerando Prisma Client 6) e em seguida o app alvo.
- **Estágio `runtime`**: copia apenas os artefatos compilados (`dist/`), `node_modules` de produção e binários nativos necessários (como `libvips` para o `sharp` no `worker`), descartando código-fonte TypeScript e ferramentas de build.

### 12.2 Orquestração de Startup & Container `migrate`

A ordem de inicialização no Docker Compose é controlada por `healthcheck` reais e `depends_on`:

1. **`postgres` (`16.6-alpine`)** e **`redis`** sobem primeiro e expõem seus `healthcheck` internos (`pg_isready` e `redis-cli ping`).
2. **`migrate`** inicia apenas quando `postgres` reporta `service_healthy`, executa `prisma migrate deploy` de forma idempotente e encerra com código `0`.
3. **`api`**, **`worker`** e **`device-bridge`** aguardam `migrate` finalizar com `service_completed_successfully` e `redis` estar saudável antes de abrir tráfego ou consumir filas.
4. **`web` (Nginx)** inicia após os upstreams base e resolve seus alvos dinamicamente via `resolver 127.0.0.11 valid=10s`.
5. **`backup`** opera em paralelo monitorando o `postgres` saudável para executar a agenda de `pg_dump -Fc`.

### 12.3 Checklist de Migrações Seguras (*Expand-and-Contract*)

Para preservar a continuidade operacional durante o ciclo de manutenção evolutiva ativa:

- Alterações de schema são sempre versionadas em migrations SQL imutáveis do Prisma 6.
- Novas colunas obrigatórias recebem valores padrão seguros ou migração em duas fases para evitar locks prolongados em tabelas volumosas.
- Antes de aplicar migrations destrutivas em produção, um snapshot `pg_dump -Fc` adicional é gerado e verificado.

---

## 13. Arquitetura de Testes Automatizados & Ambientes Efêmeros

A arquitetura do monorepo foi desenhada desde o início para maximizar a **testabilidade determinística**, resultando em **88+ testes Vitest** e **18 cenários Playwright E2E** que validam não apenas a interface, mas invariantes profundos de sistemas distribuídos.

### 13.1 Estratégia por Camada

| Camada | Runner | Isolamento & Fixtures | Invariantes Validados |
| :--- | :---: | :--- | :--- |
| **Domínio Puro (`packages/domain`)** | Vitest | Zero I/O externo; execução em milissegundos | AES-256-GCM (cifragem, decifragem, adulteração de tag/IV); parser CSV RFC 4180; anti CSV Formula Injection; descarte de colunas sensíveis; unicidade em geradores sintéticos; motor de templates de biografia |
| **API & Integração (`apps/api`)** | Vitest | Fastify `inject()` + PostgreSQL/contratos reais | Hashing `argon2id`, `timingSafeEqual` no setup, cookies `HttpOnly` + hash SHA-256, revogação instantânea, paginação por cursor, validação Zod das 69+ rotas, escrita atômica no Outbox, redação Pino |
| **End-to-End (`18 cenários`)** | Playwright | Navegador Chromium real contra o stack containerizado (Nginx + API + Worker + PG + Redis) | Login completo, revogação de sessão derrubando acesso imediato, geração em massa de perfis sintéticos com mascaramento/revelação, importação CSV/JSON (preview + commit), acompanhamento de execução via **SSE ao vivo** |

### 13.2 Benefícios Arquiteturais da Cobertura Atual

- **Refatoração sem Medo**: otimizações de throughput no `worker`, ajustes de índices no PostgreSQL ou upgrades de dependências são verificados contra toda a matriz de 88+ Vitest + 18 Playwright antes do deploy.
- **Paridade com Produção**: os testes Playwright passam pelo mesmo proxy reverso **Nginx** (com `client_max_body_size 20m` e `proxy_buffering off` para SSE), garantindo que regras de cookie `SameSite=Lax`, uploads multipart e streaming SSE funcionem exatamente como em produção.

---

## 14. Observabilidade Arquitetural & Diagnóstico Operacional

A observabilidade do Insta Vortex combina três pilares complementares sem introduzir overhead proibitivo de infraestrutura:

1. **Logs Estruturados em JSON (Pino)**: emitidos por `api`, `worker` e `device-bridge` com correlação por `requestId`, `executionId`, `fencingToken` e `deviceId`, sempre com redação automática de campos sensíveis.
2. **Telemetria em Tempo Real via PostgreSQL + SSE**: o próprio banco de dados serve agregações analíticas rápidas para os 4 gráficos SVG do dashboard, enquanto o stream SSE entrega visibilidade sub-segundo de progresso de lotes, falhas e recuperações.
3. **Inspeção Profunda sob Demanda (`profile: tools`)**: **Bull Board** para raio-X das filas BullMQ (latência, retries, dead-letter/failed jobs) e **Mailpit** para depuração controlada do pipeline `ImapFlow` + `mailparser`.

### Runbook Rápido de Diagnóstico de Incidentes Arquiteturais

| Sintoma Observado | Primeira Verificação | Causa Provável & Ação |
| :--- | :--- | :--- |
| **Execução permanece em `QUEUED`** | Consultar `outbox_events WHERE published_at IS NULL` + saúde do Redis | Redis reiniciando ou `worker` parado; assim que `worker`/Redis retornam, o Outbox Relay drena automaticamente |
| **Erro `STALE_FENCING_TOKEN` nos logs** | Filtrar logs Pino por `executionId` e `fencingToken` | Comportamento esperado de proteção contra worker zumbi ou reconexão fantasma de dispositivo; confirmar que o executor atual (`T+1`) prosseguiu normalmente |
| **Miniatura de mídia não aparece** | Verificar fila `media.processing` no Bull Board e logs do `sharp` | Arquivo corrompido, *magic bytes* inválidos ou limite `limitInputPixels` acionado |
| **Stream SSE reconectando com frequência** | Inspecionar headers de resposta no Nginx (`X-Accel-Buffering: no`) e TTL de sessão | Proxy intermediário com timeout curto ou sessão de 8h expirada/revogada |

---

## 15. Glossário Arquitetural & Padrões Aplicados

| Termo / Padrão | Aplicação Concreta no Insta Vortex |
| :--- | :--- |
| **Transactional Outbox Pattern** | Gravação atômica da entidade de execução + evento de despacho no PostgreSQL 16 antes da publicação no BullMQ 5 |
| **Fencing Token** | Inteiro monotonicamente crescente associado a leases de execução e sessões WebSocket para eliminar *split-brain* |
| **Keyset / Cursor Pagination** | Paginação determinística $O(\log N)$ baseada em `(createdAt, id)` evitando a degradação $O(N)$ do `OFFSET` |
| **AEAD (AES-256-GCM)** | Criptografia autenticada em `packages/domain` combinando confidencialidade e verificação de integridade (`AuthTag`) |
| **SSE Replay (`Last-Event-ID`)** | Mecanismo padrão HTTP/SSE que permite recuperar eventos emitidos durante desconexões temporárias sem perda de estado |
| **CSV Formula Injection** | Vetor de ataque em planilhas neutralizado no parser/exportador RFC 4180 de `packages/domain` |
| **Port Guards** | Scripts de verificação pré-deploy (PowerShell/Shell) que bloqueiam exposição de portas proibidas (PostgreSQL/Redis) no host |
| **Cooperative Pause/Resume** | Controle de ciclo de vida de lotes que interrompe novos despachos sem corromper itens já em commit crítico |

---

## 16. Anatomia Detalhada dos 7 Workspaces do Monorepo

Para facilitar a manutenção evolutiva contínua e o onboarding de engenheiros sêniores, cada workspace do monorepo segue convenções internas rígidas de organização, isolamento de camadas e responsabilidade única.

### 16.1 Camada de Pacotes Compartilhados (`packages/*`)

#### `packages/contracts`
- **Papel**: Única fonte da verdade para contratos de dados em toda a plataforma.
- **Módulos Internos Conceituais**:
  - `http/auth`: schemas de login, setup inicial, resposta de operador e listagem de sessões.
  - `http/profiles`: DTOs de perfil, filtros de busca, parâmetros de paginação por cursor, payloads de geração sintética e exportação CSV.
  - `http/imports`: contratos de preview linha a linha (erros, duplicatas, colunas descartadas) e commit revalidado.
  - `http/media`: metadados de ativos, status de processamento `sharp` e resultados de auditoria de integridade.
  - `http/bios`: schemas de templates, declaração de variáveis e resposta de renderização.
  - `http/executions`: criação de lotes, controle cooperativo (`pause`, `resume`, `cancel`) e paginação de itens.
  - `http/imap`: cadastro/atualização segura (sem retorno de segredos) e relatório de teste TCP/IMAP.
  - `realtime/sse`: envelope padronizado com `eventId`, `type`, `executionId`, `occurredAt` e payloads discriminados por união Zod.
  - `realtime/device-bridge`: frames WebSocket (`AUTH`, `AUTH_OK`, `PING`, `PONG`, `EXEC_CMD`, `CMD_PROGRESS`, `CMD_RESULT`, `ERROR`, `REVOKE`).

#### `packages/domain`
- **Papel**: Núcleo puro de regras de negócio e utilitários críticos, 100% independente de framework web, ORM ou broker de filas.
- **Módulos Internos Conceituais**:
  - `crypto/vault`: implementação centralizada de **AES-256-GCM** (geração de IV 96 bits via CSPRNG, AuthTag 128 bits, versionamento `v1`, validação de integridade).
  - `csv/rfc4180`: parser/serializer conforme RFC 4180, detector/neutralizador de *CSV Formula Injection* e filtro de descarte automático de colunas sensíveis.
  - `generators/synthetic`: motor determinístico de geração de lotes de perfis garantindo unicidade interna sem colisões.
  - `bios/template-engine`: analisador léxico/sintático de variáveis `{{...}}`, validador de limites e renderizador com prévia determinística.
  - `pagination/cursor`: codificação/decodificação segura em Base64URL de cursores `(createdAt, id)` com validação de integridade contra cursores adulterados.

#### `packages/database`
- **Papel**: Encapsulamento da camada de persistência relacional.
- **Módulos Internos Conceituais**:
  - `prisma/schema`: modelagem relacional normalizada, chaves estrangeiras, constraints `UNIQUE` e índices compostos/parciais.
  - `prisma/migrations`: histórico imutável de migrações SQL aplicadas exclusivamente pelo container `migrate`.
  - `client`: fábrica configurada do `PrismaClient` (Prisma 6) com shutdown gracioso e helpers para transações ACID do Transactional Outbox.

### 16.2 Camada de Aplicações Executáveis (`apps/*`)

#### `apps/api` (Fastify 4 + Node.js 22)
- **Bootstrap & Plugins**: registro encapsulado de `@fastify/cookie`, `@fastify/multipart` (limite 20MB), validação Zod, error handler normalizado e Pino Logger com redação automática.
- **Camada de Autenticação (`auth-guard`)**: extrai cookie `HttpOnly`, calcula `SHA-256`, consulta sessão ativa no PostgreSQL (`revokedAt IS NULL AND expiresAt > NOW()`) e injeta o contexto do operador na requisição.
- **Camada de Rotas (69+ REST + SSE)**: separada por domínio funcional, delegando trabalho síncrono leve ao Prisma/Domain e trabalho assíncrono ao **Transactional Outbox**.
- **SSE Streamer**: gerencia conexões de longa duração, realiza replay ordenado via `Last-Event-ID`, envia *heartbeats* periódicos e limpa listeners imediatamente em `close` ou revogação de sessão.

#### `apps/worker` (BullMQ 5 + `sharp` + `ImapFlow`)
- **Boot Reconciler**: executa antes do consumo pleno para detectar execuções órfãs e incrementar *fencing tokens*.
- **Outbox Relay**: varre `outbox_events WHERE published_at IS NULL` com `FOR UPDATE SKIP LOCKED` e publica jobs idempotentes no BullMQ 5.
- **Processadores Especializados**:
  - `execution-processor`: executa itens verificando estado cooperativo (`PAUSED`/`CANCELLED`) e validando `fencing_token` atomicamente.
  - `media-processor`: processa imagens com `sharp` (`300×300 WebP`, strip EXIF, `limitInputPixels`, SHA-256) e executa auditoria periódica de volumes.
  - `imap-processor`: decifra credenciais via `packages/domain` em memória, testa conectividade TCP/TLS/IMAP via `ImapFlow` e analisa mensagens com `mailparser`.
  - `retention-scheduler`: executa jobs cron de expurgo de sessões expiradas/revogadas, eventos SSE antigos e arquivos temporários órfãos.

#### `apps/device-bridge` (WebSocket `ws` + ADB Coordinator)
- **Gateway WebSocket**: valida handshake `AUTH` por token exclusivo, atribui `fencingToken` monotônico e monitora `PING/PONG`.
- **Per-Device Serial Queue**: mantém fila estritamente FIFO por `deviceId` para garantir no máximo 1 comando `IN_FLIGHT` por aparelho físico.
- **Bridge API Interna**: interface interna consumida por `apps/api` e `apps/worker` para despachar comandos, consultar telemetria e revogar sessões de dispositivos.

#### `apps/web` (React 18 + Vite 6 + Tailwind CSS 3)
- **Feature-Based Modules**: cada um dos 9 módulos possui seus próprios componentes, hooks React Query v5, schemas de formulário (React Hook Form + Zod) e estados locais.
- **Charts Library Interna**: 4 componentes SVG nativos (barras, rosca, área e comparativo de saúde) com utilitários puros de escala e acessibilidade.
- **SSE Transport Layer**: gerenciador singleton integrado ao Zustand com reconexão exponencial, persistência do último `Last-Event-ID` e ponte de invalidação com o `QueryClient`.

---

## 17. Performance Engineering, Budgets & Análise de Complexidade

A performance do **Insta Vortex** é resultado de escolhas algorítmicas e estruturais explícitas, evitando otimizações prematuras e atacando os verdadeiros gargalos de sistemas intensivos em dados.

### 17.1 Complexidade Algorítmica das Operações Críticas

| Operação | Complexidade | Mecanismo Responsável |
| :--- | :---: | :--- |
| **Listagem Paginada de Perfis** | $O(\log N + K)$ | Cursor `(createdAt, id)` sobre índice B-Tree composto no PostgreSQL 16 ($K$ = tamanho da página) |
| **Validação de Sessão Autenticada** | $O(\log S)$ | Lookup em índice `UNIQUE(token_hash)` (SHA-256) com expurgo periódico mantendo $S$ enxuto |
| **Polling do Outbox Relay** | $O(\log P + B)$ | Índice parcial `WHERE published_at IS NULL` ($P$ = apenas pendentes; $B$ = tamanho do lote) |
| **Parsing CSV RFC 4180 + Anti-Injection** | $O(C)$ | Máquina de estados em passagem única sobre os caracteres $C$ do arquivo, sem regex catastrófica (*ReDoS-free*) |
| **Geração Sintética sem Colisões** | $O(M)$ amortizado | Controle de unicidade em lote via `Set` em memória + validação em lote no PostgreSQL |
| **Replay SSE via `Last-Event-ID`** | $O(\log E + R)$ | Varredura sequencial em índice `(seq ASC)` retornando apenas os $R$ eventos perdidos |
| **Geração de Miniatura `300×300 WebP`** | Limitada por teto fixo | `sharp` (libvips em C++ nativo com streaming) + `limitInputPixels` impedindo explosão de RAM |

### 17.2 Budgets de Performance & Memória

- **Frontend (`apps/web`)**:
  - *Code-splitting* por rota no Vite 6, carregando módulos pesados apenas sob demanda.
  - Zero dependências de charting de terceiros — os 4 gráficos SVG nativos adicionam apenas poucos kilobytes gzipados ao bundle.
  - Buffer circular no console SSE em tempo real (Zustand) evitando crescimento ilimitado do DOM durante execuções de milhares de itens.
- **Backend (`apps/api` e `apps/worker`)**:
  - Separação física de processos entre API (IO-bound, baixa latência) e Worker (CPU-bound `sharp` + IO longo `ImapFlow`).
  - Streams multipart gravados diretamente em disco temporário sem carregar 20MB inteiros em buffer de heap do V8.
  - Agregações analíticas executadas diretamente no PostgreSQL 16, retornando apenas os pontos de série necessários para plotagem SVG.

---

## 18. Compatibilidade Multi-Ambiente (Windows PowerShell & Linux Shell)

Como a operação e o desenvolvimento freelance envolvem estações Windows (PowerShell 5.1+) e servidores Linux de produção rodando Docker Engine, a arquitetura de automação foi projetada para **paridade multi-ambiente**:

- **Port Guards Portáveis**: scripts equivalentes em PowerShell e Shell verificam listeners do host e manifestos Compose antes da subida, garantindo que nenhuma porta proibida (`5432`, `6379`) seja exposta em qualquer SO.
- **Normalização de Volumes & Line Endings**: scripts executados dentro de containers Alpine (`backup`, `migrate`, entrypoint) mantêm estritamente `LF` (`.gitattributes`), prevenindo falhas clássicas de `CRLF` ao construir imagens a partir de hosts Windows.
- **Docker Compose como Contrato Único de Ambiente**: tanto a suíte **Playwright E2E (18 cenários)** quanto a operação produtiva utilizam a mesma topologia de serviços containerizados, eliminando a classe de bugs *"funciona na minha máquina"*.
- **Isolamento de Rede Independente de Host**: comunicação inter-serviços (`web` → `api` → `postgres`/`redis`/`device-bridge`) ocorre exclusivamente pelos nomes DNS da rede interna Docker, sem depender de `localhost` ou IPs estáticos do host.

---

## 19. Blueprint Detalhado dos Pipelines Assíncronos (`apps/worker`)

O processo **`apps/worker`** foi arquitetado como um conjunto de pipelines independentes, cada um com seu próprio perfil de concorrência, política de retentativa, timeout e estratégia de recuperação. Isso impede que uma carga pesada de CPU (redimensionamento de imagens no `sharp`) ou um servidor IMAP externo lento degrade a entrega de execuções críticas.

### 19.1 Pipeline A — Outbox Relay & Orquestração de Execuções

1. **Disparo**:
   - Acionado de forma híbrida: notificação otimista pós-commit na API + polling periódico seguro sobre a tabela `outbox_events`.
2. **Leitura Concorrente Segura**:
   - Executa `SELECT ... FROM outbox_events WHERE published_at IS NULL ORDER BY id ASC LIMIT $batch FOR UPDATE SKIP LOCKED` apoiado pelo índice parcial.
3. **Publicação Idempotente no BullMQ 5**:
   - Calcula um `jobId` determinístico por evento/item.
   - Publica no Redis e atualiza `published_at = NOW()` na mesma unidade lógica de trabalho.
4. **Processamento de `ExecutionItem`**:
   - Verifica estado da execução pai (`RUNNING` vs `PAUSED`/`CANCELLED`).
   - Valida posse do lease via `fencingToken`.
   - Executa a operação alvo (perfil, biografia, mídia ou despacho para `device-bridge`).
   - Persiste resultado atômico (`WHERE id = $1 AND fencing_token = $2`) e insere registro em `execution_events` para entrega imediata via SSE e replay futuro.
5. **Classificação de Falhas**:
   - **Erros Transitórios** (timeout de rede, desconexão temporária de dispositivo, 5xx externo): agendados para `RETRY_SCHEDULED` com *backoff exponencial + jitter*.
   - **Erros Permanentes** (payload inválido, recurso arquivado/removido, credencial revogada): marcados diretamente como `FAILED` sem desperdiçar retries.

### 19.2 Pipeline B — Processamento de Mídia (`sharp`) & Integridade de Volumes

1. **Ingestão**:
   - `apps/api` recebe o upload multipart (até 20MB, alinhado ao Nginx), valida *magic bytes*, grava o binário sob nome UUID opaco no volume persistente e cria registro `PENDING` + evento no Outbox.
2. **Transformação Assíncrona (`sharp`)**:
   - Worker carrega o stream do arquivo original com `limitInputPixels` ativo (proteção contra *decompression bombs*).
   - Remove metadados EXIF/GPS/IPTC.
   - Gera miniatura padronizada **`300×300` em formato WebP** com recorte inteligente (*cover/center*) e qualidade balanceada.
   - Calcula hash **SHA-256** dos arquivos gerados e atualiza o registro no PostgreSQL para `READY`, emitindo evento SSE `media.processed`.
3. **Auditoria de Integridade de Volumes (Cron)**:
   - Varre registros ativos no PostgreSQL em lotes paginados por cursor.
   - Confirma presença física do original e da miniatura no volume e valida integridade quando solicitado.
   - Identifica arquivos órfãos (uploads interrompidos sem registro no banco após janela de graça) e executa limpeza segura.

### 19.3 Pipeline C — Monitoramento Real de Caixas IMAP (`ImapFlow` + `mailparser`)

1. **Aquisição Segura de Credencial**:
   - Lê `encryptedSecret` do PostgreSQL e invoca `decryptSecret()` de `packages/domain` (**AES-256-GCM**) exclusivamente em escopo efêmero de memória.
2. **Conexão Real TCP/TLS/IMAP**:
   - Estabelece conexão controlada via **`ImapFlow`** com timeouts estritos de conexão, saudação e socket idle.
   - Executa autenticação, seleciona `INBOX` e mede latência real de handshake em milissegundos.
3. **Parsing MIME Estruturado**:
   - Mensagens elegíveis são analisadas via **`mailparser`**, extraindo cabeçalhos, assunto, remetente e texto sanitizado de forma segura.
4. **Encerramento & Classificação**:
   - Fecha a conexão IMAP graciosamente (`logout`) em bloco `finally` e descarta referências em memória à credencial decifrada.
   - Grava o resultado de saúde (`HEALTHY`, `AUTH_FAILED`, `TLS_ERROR`, `TIMEOUT`, `UNREACHABLE`) + latência no PostgreSQL e notifica o painel via SSE.

### 19.4 Pipeline D — Retenção Automatizada & Expurgo Programado

- **Expurgo de Sessões**: remove sessões expiradas (TTL 8h + margem de auditoria) e sessões revogadas antigas em lotes pequenos para evitar locks prolongados na tabela `sessions`.
- **Retenção de Eventos SSE & Outbox**: remove eventos já publicados/consumidos fora da janela de retenção configurada, mantendo os índices B-Tree compactos e rápidos.
- **Idempotência de Cron**: utiliza *repeatable jobs* do BullMQ 5 com chaves estáveis, garantindo que múltiplas réplicas do worker nunca disparem a mesma rotina de manutenção simultaneamente.

---

## 20. Arquitetura de Configuração, Variáveis de Ambiente & Boot Validation

Para eliminar erros silenciosos de configuração em produção (*misconfiguration bugs*), todos os processos executáveis (`api`, `worker`, `device-bridge`) executam **validação fail-fast no boot** utilizando schemas Zod de `packages/contracts`.

### Categorias de Configuração

| Categoria | Exemplos Conceituais | Política de Validação no Boot |
| :--- | :--- | :--- |
| **Persistência & Filas** | `DATABASE_URL`, `REDIS_URL` | Obrigatórias; formato de URI validado antes de iniciar servidores HTTP/WS |
| **Criptografia & Auth** | `ENCRYPTION_KEY`, `SETUP_TOKEN`, `SESSION_TTL_HOURS` | Comprimento/entropia mínima validados estritamente; processo aborta com erro claro se inválidos; **nunca impressos em logs** |
| **Limites Operacionais** | `MAX_UPLOAD_MB` (20), `WORKER_CONCURRENCY`, `SSE_HEARTBEAT_MS` | Tipagem numérica com limites mínimos/máximos e defaults seguros |
| **Ponte de Dispositivos** | `DEVICE_BRIDGE_PORT`, `DEVICE_HEARTBEAT_TIMEOUT_MS` | Validados no startup do `apps/device-bridge` |
| **Ambiente & Perfis** | `NODE_ENV`, `LOG_LEVEL`, Docker Compose profile `tools` | Controla nível de log Pino e garante que ferramentas de diagnóstico não subam em produção |

### Princípio Fail-Fast

Se qualquer variável crítica estiver ausente ou malformada (por exemplo, uma `ENCRYPTION_KEY` com menos de 32 bytes), o container encerra imediatamente no startup com código de saída diferente de zero e mensagem diagnóstica segura (sem ecoar o valor da variável), impedindo que a aplicação suba em estado parcialmente degradado ou inseguro.

---

## 21. Guia de Decisões para Evolução Multi-Node (Checklist de Transição)

Caso o volume operacional do **Insta Vortex** cresça para múltiplos servidores físicos ou orquestração em cluster (Kubernetes / Docker Swarm), a arquitetura atual já atende aos pré-requisitos fundamentais. O checklist abaixo documenta os passos exatos de transição sem reescrita de domínio:

### Fase 1 — Escala Horizontal de Aplicação (Stateless Tier)
- [ ] Subir múltiplas réplicas de `apps/api` atrás de Load Balancer HTTP/1.1 com suporte a SSE (`proxy_buffering off`).
- [ ] Subir réplicas especializadas de `apps/worker` segregadas por fila (ex.: pool dedicado a `media.processing` CPU-bound separado de `imap.monitoring` IO-bound).
- [ ] Confirmar que `apps/web` permanece 100% estático atrás de CDN ou réplicas Nginx.

### Fase 2 — Escala da Camada de Dados & Mensageria
- [ ] Introduzir **PgBouncer** em modo *transaction pooling* à frente do PostgreSQL 16 para absorver aumento de conexões simultâneas das réplicas.
- [ ] Configurar **Read Replica** do PostgreSQL 16 para isolar consultas analíticas dos 4 gráficos SVG e exportações CSV massivas da carga transacional OLTP.
- [ ] Migrar Redis para topologia de alta disponibilidade (**Redis Sentinel**) preservando persistência AOF para BullMQ 5.

### Fase 3 — Escala da Ponte de Dispositivos (`device-bridge`)
- [ ] Habilitar barramento **Redis Pub/Sub** entre réplicas do `apps/device-bridge` para rotear comandos de qualquer instância `api`/`worker` até a réplica que detém o socket WebSocket ativo do `deviceId` alvo.
- [ ] Manter inalterados os contratos de **despacho serializado por `deviceId`** e **Fencing Tokens**, que continuam garantindo exclusão mútua física independentemente do número de réplicas.

### Fase 4 — Observabilidade Distribuída
- [ ] Ativar exportação OpenTelemetry (traces + métricas) reaproveitando a correlação `requestId` → `executionId` → `fencingToken` → `deviceId` já existente nos logs estruturados Pino.

---

## 22. Catálogo Estrutural dos Grupos de API (69+ REST + 1 WS + SSE)

Para manter coesão e governança sobre a superfície de API do **Insta Vortex**, as rotas são organizadas em **12 grupos de domínio** dentro de `apps/api` (e `apps/device-bridge` para o gateway WebSocket), cada um obedecendo às mesmas regras de autenticação, validação Zod e observabilidade Pino.

| Grupo de Domínio | Protocolo | Autenticação | Padrão de Persistência / Execução | Efeito em Tempo Real (SSE) |
| :--- | :---: | :---: | :--- | :--- |
| **1. Health & Readiness** | REST | Pública (mínima) | Checks leves PG/Redis | Nenhum |
| **2. Setup & Auth** | REST | `timingSafeEqual` / `argon2id` | `operators` + `sessions` (SHA-256) | Encerra SSE em revogação |
| **3. Sessões do Operador** | REST | Cookie `HttpOnly` | Listagem e revogação instantânea | Desconecta streams da sessão |
| **4. Telemetria & Dashboard** | REST | Cookie `HttpOnly` | Agregações SQL diretas (4 gráficos SVG) | Invalidação seletiva via React Query |
| **5. Perfis & Tags** | REST | Cookie `HttpOnly` | CRUD, Cursor Pagination, Exportação CSV | Atualização opcional de contadores |
| **6. Geradores Sintéticos** | REST | Cookie `HttpOnly` | Bulk insert transacional sem colisões + revelação auditada | Atualiza métricas de perfis |
| **7. Importação CSV/JSON** | REST | Cookie `HttpOnly` | Preview stateless + Commit transacional revalidado | Atualiza métricas de perfis |
| **8. Mídia (`sharp`)** | REST | Cookie `HttpOnly` | Upload 20MB → Disco + Outbox → `media.processing` | Emite `media.processed` |
| **9. Templates de Biografia** | REST | Cookie `HttpOnly` | CRUD + renderização pura (`packages/domain`) | Nenhum |
| **10. Orquestrador de Execuções** | REST | Cookie `HttpOnly` | Transactional Outbox → BullMQ 5 + Pause/Resume/Cancel | Emite `execution.*` contínuo |
| **11. Monitoramento IMAP** | REST | Cookie `HttpOnly` | AES-256-GCM + Job `imap.monitoring` (`ImapFlow`) | Emite `imap.health.updated` |
| **12. Ponte de Dispositivos** | REST + **WS** | Cookie (REST) / Token (WS) | Registro de aparelhos + Fila serializada por `deviceId` | Emite `device.status.changed` |

### Canal Transversal de Eventos
- **SSE (`/api/events/stream`)**: autenticado exclusivamente pelo mesmo cookie `HttpOnly` das rotas REST, com `X-Accel-Buffering: no`, heartbeats fixos e replay ordenado via `Last-Event-ID`.

---

## 23. Estratégia de Tratamento de Erros, Timeouts em Cascata & Resiliência

Em arquiteturas multi-camada (Nginx → Fastify → PostgreSQL/Redis → Worker → Serviços Externos/Android), timeouts desalinhados provocam efeitos cascata: o proxy cancela a requisição enquanto a API ainda processa, ou uma conexão IMAP travada segura um worker indefinidamente.

### 23.1 Hierarquia de Timeouts Alinhados

```mermaid
flowchart LR
    Nginx["Nginx Proxy (REST: 30s | SSE/WS: Long-Lived + Heartbeat)"]
    Fastify["Fastify 4 (Request Timeout < Nginx)"]
    Prisma["Prisma 6 / PostgreSQL 16 (Statement & Pool Timeout)"]
    Worker["BullMQ 5 Worker (Lock Duration + Stalled Check)"]
    Ext["ImapFlow / Device Bridge (Socket & Command Timeout Estrito)"]

    Nginx --> Fastify --> Prisma
    Worker --> Prisma
    Worker --> Ext
```

### 23.2 Taxonomia de Erros & Políticas de Retentativa

| Classe de Erro | Exemplos Reais | Política Aplicada |
| :--- | :--- | :--- |
| **Erro de Contrato / Cliente (`4xx`)** | Schema Zod inválido, cursor adulterado, transição de estado ilegal, *magic bytes* inválidos | Falha imediata sem retry; resposta padronizada com `code`, `message`, `details` e `requestId` |
| **Erro de Concorrência / Fencing (`409`)** | `STALE_FENCING_TOKEN` recebido de worker zumbi ou socket antigo | Aborta escrita obsoleta imediatamente; preserva integridade do executor mais recente |
| **Erro Transitório de Infraestrutura** | Oscilação breve do Redis, timeout TCP em servidor IMAP externo, queda Wi-Fi de aparelho Android | Retry controlado pelo BullMQ 5 com *backoff exponencial + jitter* até teto configurável |
| **Erro Permanente de Negócio/Domínio** | Credencial IMAP rejeitada (`AUTH_FAILED`), arquivo de imagem corrompido, perfil arquivado | Marca item como `FAILED` imediatamente com diagnóstico granular sem desperdiçar retries |
| **Erro Fatal de Processo** | OOM kill ou crash abrupto do container `worker` | Docker restart policy + **Boot Reconciler** recupera execuções órfãs incrementando `fencing_token` |

---

## 24. Arquitetura de Fluxo de Dados no Frontend (`apps/web`)

O frontend React 18 foi projetado para operar de forma previsível mesmo sob alto volume de eventos SSE, evitando re-renders desnecessários e inconsistência entre listas, formulários e gráficos SVG.

```mermaid
flowchart TD
    SSE["Stream SSE (/api/events/stream + Last-Event-ID)"]
    Zustand["Zustand Store (Connection State, Last-Event-ID, Live Log Ring Buffer)"]
    RQ["TanStack React Query v5 (Server Cache + Cursor Infinite Queries)"]
    SVG["4 Gráficos SVG Nativos (Barras, Rosca, Área, Saúde)"]
    Tables["Tabelas & Console Operacional"]
    Forms["React Hook Form + Zod (packages/contracts)"]
    API["apps/api (Fastify 4 REST)"]

    SSE -->|"Eventos em Tempo Real"| Zustand
    Zustand -->|"Invalidação Cirúrgica / Cache Patch"| RQ
    RQ --> SVG
    RQ --> Tables
    Zustand -->|"Buffer Circular de Logs"| Tables
    Forms -->|"Mutations Validadas"| API
    API -->|"200 / 201 / 202"| RQ
```

### Regras de Sincronização de Estado no Cliente

1. **Invalidação Cirúrgica, Nunca Global**: quando um evento `media.processed` chega via SSE, apenas a query de mídia afetada é atualizada/invalidada — jamais `queryClient.invalidateQueries()` global, evitando rajadas desnecessárias de HTTP.
2. **Buffer Circular para Logs ao Vivo**: execuções com milhares de itens mantêm um teto fixo de linhas renderizadas no console em tempo real (Zustand), preservando 60fps e consumo estável de memória no navegador.
3. **Cache de Paginação por Cursor**: utiliza `useInfiniteQuery` do TanStack React Query v5 consumindo `pageInfo.nextCursor`, preservando posição de leitura e filtros ativos na URL via React Router v6.
4. **Paridade de Validação**: formulários de criação/edição importam diretamente os schemas de `packages/contracts`, oferecendo feedback instantâneo ao operador com a exata mesma regra que o servidor impõe.

---

## 25. Matriz de Decisões de Infraestrutura, Volumes & Ciclo de Vida Docker

A estabilidade operacional do **Insta Vortex** em produção decorre diretamente da separação rigorosa de responsabilidades entre os containers do Docker Compose e da gestão explícita de volumes persistentes.

### 25.1 Inventário de Volumes Persistentes & Política de Retenção

| Volume Docker | Serviços Montados | Conteúdo Armazenado | Estratégia de Backup & Higiene |
| :--- | :--- | :--- | :--- |
| **`pg_data`** | `postgres:16.6-alpine` | Dados OLTP, Outbox, Leases, Sessões (SHA-256), Credenciais (AES-256-GCM) | Backup lógico binário contínuo via container `backup` (`pg_dump -Fc`) + validação `pg_restore` |
| **`redis_data`** | `redis` | Persistência AOF das filas BullMQ 5 | Reconstruível a partir do PostgreSQL (fonte de verdade) + reconciliação no boot do `worker` |
| **`media_storage`** | `api` (RW), `worker` (RW) | Originais enviados (<= 20MB) + Miniaturas `300×300 WebP` (`sharp`) | Auditoria periódica de integridade SHA-256 + limpeza automática de uploads órfãos |
| **`pg_backups`** | `backup` (RW) | Dumps binários `pg_dump -Fc` rotacionados | Rotação automática por janela; chave mestra `ENCRYPTION_KEY` mantida fora deste volume |

### 25.2 Políticas de Shutdown Gracioso (*Graceful Shutdown*)

Todos os processos Node.js (`apps/api`, `apps/worker`, `apps/device-bridge`) interceptam sinais `SIGTERM` e `SIGINT` enviados pelo Docker Engine durante deploys ou reinicializações:

1. **`apps/api`**:
   - Para de aceitar novas conexões HTTP.
   - Envia evento de encerramento limpo e fecha streams SSE ativos (acionando reconexão automática via `Last-Event-ID` nos clientes).
   - Aguarda conclusão de requisições em andamento até o timeout de drenagem e fecha o pool do Prisma 6.
2. **`apps/worker`**:
   - Pausa o consumo de novos jobs nas filas BullMQ 5.
   - Aguarda a finalização dos jobs `active` em andamento (ex.: transformação `sharp` ou teste `ImapFlow` atual) antes de encerrar conexões Redis/PostgreSQL.
   - Qualquer job eventualmente interrompido por `SIGKILL` é capturado automaticamente pelo *Boot Reconciler* na próxima inicialização.
3. **`apps/device-bridge`**:
   - Notifica dispositivos conectados sobre manutenção/reinício controlado, encerra sockets WebSocket com código de fechamento padrão (`1001 Going Away`) e libera filas em memória.
   - O companion Android (`mobile-proxy-app`) reconecta automaticamente com backoff exponencial e recebe um novo `fencingToken` ao retornar.

---

## 26. Sumário de Invariantes Arquiteturais (Contrato de Longo Prazo)

Qualquer evolução futura no **Insta Vortex** (seja na trilha de manutenção evolutiva atual ou em migrações multi-node) deve preservar os seguintes **8 invariantes inegociáveis**:

1. **PostgreSQL 16 é a única fonte de verdade durável** — Redis/BullMQ é derivado via Transactional Outbox.
2. **Nenhuma mutação concorrente de tarefa ou dispositivo sem `fencing_token` válido** — eliminação estrutural de *split-brain*.
3. **Nenhum contrato duplicado** — `packages/contracts` (Zod) governa simultaneamente `web`, `api`, `worker` e `device-bridge`.
4. **Nenhuma credencial em texto claro no banco ou em logs** — `argon2id`, `SHA-256`, `AES-256-GCM` e redação Pino são obrigatórios.
5. **Nenhuma confiança cega em entrada do cliente** — revalidação server-side no commit de importações, *magic bytes* em uploads e validação de cursor Base64URL.
6. **Nenhuma porta de banco ou broker exposta no host** — validação contínua via Port Guards e isolamento do profile `tools`.
7. **Nenhum backup sem prova de restauração** — `pg_dump -Fc` acompanhado de validação periódica via `pg_restore`.
8. **Nenhuma release sem cobertura automatizada verde** — 88+ Vitest + 18 Playwright E2E executados contra o stack containerizado.

---

## 27. Arquitetura de Referência para Evolução Contínua & Métricas de Engenharia

Para sustentar o ciclo ativo de **manutenção evolutiva** após a entrega 100% concluída em produção, o repositório interno segue padrões formais de medição arquitetural (*Fitness Functions*) que impedem a degradação estrutural ao longo do tempo.

### 27.1 Architectural Fitness Functions Aplicadas

| Fitness Function | Alvo Protegido | Verificação Contínua |
| :--- | :--- | :--- |
| **Fronteiras de Monorepo** | Impedir importação de `packages/database` ou módulos Node-only no `apps/web` | Compilação TypeScript 5.7 estrita (`tsc --noEmit`) nos 7 workspaces + build Vite 6 |
| **Paridade de Contratos** | Garantir que frontend, API, worker e device-bridge falem exatamente o mesmo schema | Dependência obrigatória de `packages/contracts` (Zod) em todos os `apps/*` |
| **Invariantes de Domínio & Cripto** | Garantir integridade do AES-256-GCM, RFC 4180, anti-injection e geradores | **88+ testes Vitest** executados a cada alteração em `packages/domain` e `apps/api` |
| **Jornadas Críticas de Produção** | Garantir que Nginx, cookies `HttpOnly`, SSE, importações e filas operem em conjunto | **18 cenários Playwright E2E** executados contra o stack Docker Compose completo |
| **Governança de Portas & Rede** | Garantir que PostgreSQL (`5432`) e Redis (`6379`) nunca sejam expostos no host | Scripts **Port Guards** (PowerShell/Shell) executados antes da subida do ambiente |
| **Recuperabilidade Real** | Garantir que backups `pg_dump -Fc` não estejam silenciosamente corrompidos | Rotina periódica de validação via **`pg_restore`** em banco isolado |

### 27.2 Especificação Conceitual da Configuração Nginx (`apps/web`)

Abaixo está o modelo arquitetural (sanitizado sob NDA) dos blocos essenciais que garantem estabilidade de proxy reverso, uploads de 20MB, streaming SSE sem buffering e WebSockets no container `web`:

```nginx
# Resolução dinâmica via DNS interno do Docker Engine (evita 502 após restart de containers)
resolver 127.0.0.11 valid=10s ipv6=off;

# Alinhado ao teto do pipeline de mídia (sharp) e @fastify/multipart
client_max_body_size 20m;

# Hardening de borda
server_tokens off;
add_header X-Content-Type-Options "nosniff" always;
add_header X-Frame-Options "DENY" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;

# Rota SSE (Server-Sent Events) — Zero Buffering + Keep-Alive
# location /api/events/stream {
#     proxy_http_version 1.1;
#     proxy_set_header Connection "";
#     proxy_buffering off;
#     proxy_cache off;
#     add_header X-Accel-Buffering "no";
# }

# Rota WebSocket (device-bridge) — Upgrade explícito
# location /ws/devices {
#     proxy_http_version 1.1;
#     proxy_set_header Upgrade $http_upgrade;
#     proxy_set_header Connection "upgrade";
# }
```

### 27.3 Resumo Final da Arquitetura

A arquitetura do **Insta Vortex** combina simplicidade operacional (stack Docker Compose enxuto, zero dependências desnecessárias, gráficos SVG nativos) com padrões sólidos de sistemas distribuídos (**Transactional Outbox**, **BullMQ 5**, **Fencing Tokens**, **Boot Reconciliation**, **SSE Replay** e **AES-256-GCM**). Essa combinação permite que a plataforma opere hoje com alta confiabilidade em produção e evolua continuamente com baixo custo cognitivo e risco mínimo de regressão.

---

## 28. Matriz de Rastreabilidade — Requisitos de Negócio → Padrões Arquiteturais

A tabela abaixo conecta diretamente cada necessidade real de negócio do contratante às decisões técnicas concretas implementadas na arquitetura do **Insta Vortex**:

| Requisito de Negócio | Desafio Técnico Associado | Padrão Arquitetural Entregue |
| :--- | :--- | :--- |
| **Acompanhar saúde da operação em tempo real** | Evitar lentidão de frontend e polling excessivo no banco | **4 gráficos SVG nativos** + agregações SQL diretas + invalidação via **SSE** |
| **Gerenciar dezenas de milhares de perfis sem lentidão** | Degradação $O(N)$ do `OFFSET` e *page drift* | **Keyset / Cursor Pagination** `(createdAt, id)` com índices B-Tree compostos |
| **Importar planilhas heterogêneas com segurança** | Erros silenciosos, *CSV Formula Injection* e colunas sensíveis | Parser **RFC 4180** em `packages/domain`, preview linha a linha e **revalidação server-side no commit** |
| **Garantir que lotes longos nunca se percam** | *Dual-write* entre PostgreSQL e Redis + crashes de worker | **Transactional Outbox Pattern** + **BullMQ 5** idempotente + **Boot Reconciler** |
| **Evitar execução duplicada em workers ou aparelhos Android** | Pausas de GC, reconexões móveis e concorrência ADB | **Fencing Tokens** monotônicos + filas estritamente serializadas por `deviceId` |
| **Processar imagens pesadas sem travar o sistema** | Uploads de 20MB, *image bombs* e galerias pesadas | Nginx `20m` + **`sharp`** isolado no `worker` (`300×300 WebP`, strip EXIF, auditoria de volume) |
| **Monitorar caixas IMAP com segurança real** | Credenciais sensíveis em repouso e falhas de rede externas | Cofre **AES-256-GCM** em `packages/domain` + **`ImapFlow` + `mailparser`** no `worker` |
| **Recuperar ambiente rapidamente após desastre** | Backups manuais falhos ou nunca testados | Container **`backup`** com **`pg_dump -Fc`**, rotação automática e validação **`pg_restore`** |

---

## 29. Referência Conceitual de Operação Multi-Ambiente

O fluxo operacional do monorepo foi padronizado para funcionar de maneira consistente tanto em estações de engenharia **Windows (PowerShell)** quanto em servidores produtivos **Linux (Shell)**:

- **Desenvolvimento & Validação Local**:
  - Gerenciamento unificado de dependências e scripts nos 7 workspaces via **`pnpm`**.
  - Execução rápida da suíte unitária e de integração **Vitest (88+ testes)** cobrindo `packages/domain` e `apps/api`.
  - Validação completa de ponta a ponta via **Playwright (18 cenários E2E)** contra o stack Docker Compose.
- **Produção & Manutenção Evolutiva**:
  - Validação prévia obrigatória via **Port Guards** garantindo zero portas proibidas no host.
  - Subida do stack padrão (`web`, `api`, `worker`, `device-bridge`, `migrate`, `postgres:16.6-alpine`, `redis`, `backup`).
  - Ativação eventual e isolada do profile **`tools`** (`Bull Board` + `Mailpit`) apenas para diagnósticos controlados ou homologação.
  - Verificação periódica de saúde dos volumes de mídia e restauração real via **`pg_restore`**.
