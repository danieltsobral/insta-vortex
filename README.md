# Insta Vortex — Plataforma Distribuída de Orquestração de Perfis, Processamento em Lote, Pipeline de Mídia e Ponte de Dispositivos

<div align="center">

[![Status](https://img.shields.io/badge/Status-100%25%20Conclu%C3%ADdo%20%26%20Em%20Produ%C3%A7%C3%A3o-059669?style=for-the-badge&logo=checkmarx&logoColor=white)](#)
[![Manutenção](https://img.shields.io/badge/Manuten%C3%A7%C3%A3o-Evolu%C3%A7%C3%A3o%20Cont%C3%ADnua%20Ativa-2563EB?style=for-the-badge&logo=dependabot&logoColor=white)](#)
[![Contrato](https://img.shields.io/badge/Contrato-Freelance%20NDA%20(Sigilo%20Integral)-DC2626?style=for-the-badge&logo=shield&logoColor=white)](./LICENSE-NDA.md)
[![Monorepo](https://img.shields.io/badge/Monorepo-pnpm%207%20Workspaces-F69220?style=for-the-badge&logo=pnpm&logoColor=white)](#2-arquitetura-distribu%C3%ADda--monorepo)

[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript&logoColor=white)](#)
[![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black)](#)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)](#)
[![Node.js](https://img.shields.io/badge/Node.js-22%20LTS-339933?style=flat-square&logo=nodedotjs&logoColor=white)](#)
[![Fastify](https://img.shields.io/badge/Fastify-4-000000?style=flat-square&logo=fastify&logoColor=white)](#)
[![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?style=flat-square&logo=prisma&logoColor=white)](#)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16.6-4169E1?style=flat-square&logo=postgresql&logoColor=white)](#)
[![Redis](https://img.shields.io/badge/Redis%20%2B%20BullMQ-5-DC382D?style=flat-square&logo=redis&logoColor=white)](#)
[![Kotlin](https://img.shields.io/badge/Kotlin-Android%20Bridge-7F52FF?style=flat-square&logo=kotlin&logoColor=white)](#)
[![Docker](https://img.shields.io/badge/Docker-Multi--Service%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white)](#)
[![Vitest](https://img.shields.io/badge/Vitest-88%2B%20Tests-6E9F18?style=flat-square&logo=vitest&logoColor=white)](#)
[![Playwright](https://img.shields.io/badge/Playwright-18%20E2E%20Scenarios-2EAD33?style=flat-square&logo=playwright&logoColor=white)](#)

</div>

---

> [!IMPORTANT]
> **AVISO DE CONFIDENCIALIDADE & CONTRATO DE SIGILO (NDA)**
>
> O **Insta Vortex** foi arquitetado, desenvolvido e entregue sob contrato de **Desenvolvimento Freelance (Senior Full-Stack & Distributed Systems Engineering)** protegido por **Acordo de Confidencialidade (NDA)**.
>
> Este repositório tem caráter estritamente **documental e de portfólio técnico**. **Nenhum código-fonte proprietário, credencial, cookie, dado de conta, payload de produção, chave de criptografia ou segredo operacional** é exposto aqui. Todos os diagramas, especificações de protocolo, decisões arquiteturais (ADRs) e métricas representam a engenharia real aplicada ao projeto, devidamente sanitizados conforme o contrato vigente. Consulte [LICENSE-NDA.md](./LICENSE-NDA.md) e [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md) para os termos completos.

> [!NOTE]
> **STATUS DO PROJETO: 100% CONCLUÍDO, ENTREGUE E EM PRODUÇÃO**
>
> A plataforma encontra-se integralmente entregue e operando em ambiente produtivo, sob **ciclo contínuo de manutenção evolutiva**, recebendo otimizações periódicas de throughput, aprimoramentos de observabilidade, refinamentos de resiliência e evolução arquitetural.

---

## Sumário Navegável

- [1. Visão Executiva & Contexto de Negócio](#1-vis%C3%A3o-executiva--contexto-de-neg%C3%B3cio)
- [2. Arquitetura Distribuída & Monorepo](#2-arquitetura-distribu%C3%ADda--monorepo)
- [3. Matriz Completa de Tecnologias, Linguagens & Versões](#3-matriz-completa-de-tecnologias-linguagens--vers%C3%B5es)
- [4. Deep-Dive nos 9 Módulos Principais da Plataforma](#4-deep-dive-nos-9-m%C3%B3dulos-principais-da-plataforma)
  - [4.1 Painel Analítico & Telemetria](#41-painel-anal%C3%ADtico--telemetria)
  - [4.2 Gestão de Perfis em Larga Escala](#42-gest%C3%A3o-de-perfis-em-larga-escala)
  - [4.3 Geradores Sintéticos em Massa](#43-geradores-sint%C3%A9ticos-em-massa)
  - [4.4 Importação Inteligente CSV/JSON](#44-importa%C3%A7%C3%A3o-inteligente-csvjson)
  - [4.5 Pipeline de Mídia com `sharp`](#45-pipeline-de-m%C3%ADdia-com-sharp)
  - [4.6 Templates de Biografias](#46-templates-de-biografias)
  - [4.7 Orquestrador de Execuções & Filas (BullMQ + SSE)](#47-orquestrador-de-execu%C3%A7%C3%B5es--filas-bullmq--sse)
  - [4.8 Monitoramento IMAP & Conexões de Rede](#48-monitoramento-imap--conex%C3%B5es-de-rede)
  - [4.9 Ponte de Dispositivos (`device-bridge` WebSocket/ADB)](#49-ponte-de-dispositivos-device-bridge-websocketadb)
- [5. Arquitetura de Filas, Transactional Outbox & Fencing Tokens](#5-arquitetura-de-filas-transactional-outbox--fencing-tokens)
- [6. Protocolo de Streaming em Tempo Real (SSE) & Replay](#6-protocolo-de-streaming-em-tempo-real-sse--replay)
- [7. Pipeline de Mídia, Monitoramento IMAP & Retenção Automática](#7-pipeline-de-m%C3%ADdia-monitoramento-imap--reten%C3%A7%C3%A3o-autom%C3%A1tica)
- [8. Protocolo da Ponte de Dispositivos (`device-bridge` WebSocket/ADB)](#8-protocolo-da-ponte-de-dispositivos-device-bridge-websocketadb)
- [9. Modelo de Dados Conceitual & Superfície de API](#9-modelo-de-dados-conceitual--superf%C3%ADcie-de-api)
- [10. Segurança, Criptografia & Governança de Segredos](#10-seguran%C3%A7a-criptografia--governan%C3%A7a-de-segredos)
- [11. Estratégia de Testes, QA & Garantia de Qualidade](#11-estrat%C3%A9gia-de-testes-qa--garantia-de-qualidade)
- [12. Infraestrutura Docker Compose, Nginx & Backup/Restore](#12-infraestrutura-docker-compose-nginx--backuprestore)
- [13. Desafios Reais de Engenharia & Soluções Implementadas](#13-desafios-reais-de-engenharia--solu%C3%A7%C3%B5es-implementadas)
- [14. Observabilidade, Métricas & SLIs/SLOs Operacionais](#14-observabilidade-m%C3%A9tricas--slisslos-operacionais)
- [15. Histórico de Evolução Contínua & Roadmap Ativo](#15-hist%C3%B3rico-de-evolu%C3%A7%C3%A3o-cont%C3%ADnua--roadmap-ativo)
- [16. Documentação Complementar & Contato](#16-documenta%C3%A7%C3%A3o-complementar--contato)

---

## 1. Visão Executiva & Contexto de Negócio

O **Insta Vortex** nasceu da necessidade operacional de consolidar, escalar e governar fluxos complexos de gestão de grandes volumes de perfis digitais, ativos de mídia, caixas de correio IMAP, templates dinâmicos de conteúdo e despacho coordenado para dispositivos físicos Android via ponte WebSocket/ADB — tudo sob uma única plataforma web resiliente, auditável e orientada a eventos em tempo real.

Antes da construção do Insta Vortex, a operação enfrentava gargalos críticos típicos de ferramentas fragmentadas:

- **Inconsistência de estado em processamentos em lote**: falhas parciais deixavam execuções presas ("zumbis") sem trilha de reconciliação ou garantia de idempotência.
- **Baixa visibilidade operacional**: operadores precisavam recarregar páginas manualmente ou inspecionar logs brutos para acompanhar execuções longas.
- **Risco de vazamento de credenciais e dados sensíveis**: planilhas CSV trafegavam sem sanitização contra *CSV Formula Injection* e credenciais de rede/IMAP eram armazenadas sem criptografia autenticada em repouso.
- **Acoplamento frágil com dispositivos móveis**: múltiplos processos disputavam o mesmo aparelho Android/ADB simultaneamente, gerando condições de corrida (*race conditions*) e falhas silenciosas.
- **Ausência de governança de mídia e backups**: arquivos de imagem acumulavam sem padronização de formato/miniatura e sem verificação periódica de integridade ou política formal de backup e restauração.

### Papel de Engenharia & Escopo Entregue

Como **Engenheiro Freelance Sênior Full-Stack & Sistemas Distribuídos**, conduzi o projeto de ponta a ponta:

1. **Arquitetura de Monorepo (`pnpm` com 7 workspaces)** com fronteiras rígidas entre domínio puro (`packages/domain`), contratos validados (`packages/contracts`), persistência (`packages/database`) e aplicações executáveis (`apps/web`, `apps/api`, `apps/worker`, `apps/device-bridge`).
2. **Engine de Processamento Assíncrono Confiável** combinando **PostgreSQL 16**, **Transactional Outbox Pattern**, **Redis + BullMQ 5**, **Fencing Tokens** para leases distribuídos e reconciliação automática no boot.
3. **Experiência Web Moderna e Reativa** em **React 18 + TypeScript 5.7 + Vite 6 + Tailwind CSS 3**, com **gráficos SVG nativos** (zero bloat de bibliotecas de charting) e **Server-Sent Events (SSE)** com reconexão inteligente e replay via `Last-Event-ID`.
4. **Segurança Defense-in-Depth**: `argon2id`, `timingSafeEqual`, cookies `HttpOnly` + `SameSite=Lax` com hash SHA-256 no banco, criptografia **AES-256-GCM** centralizada no domínio, redação automática de segredos no Pino e parser RFC 4180 com neutralização de *CSV Formula Injection*.
5. **Ponte de Dispositivos (`device-bridge`)** via WebSocket autenticado integrado ao companion Android/Kotlin (`mobile-proxy-app`) e despacho serializado por aparelho.
6. **Qualidade Verificada & Infraestrutura de Produção**: **88+ testes unitários e de integração (Vitest)**, **18 cenários E2E automatizados (Playwright)**, stack Docker Compose multi-serviço com Nginx, backup automatizado `pg_dump -Fc` e restauração validada via `pg_restore`.

### Indicadores-Chave da Entrega

| Dimensão | Métrica Real Entregue | Significado Técnico |
| :--- | :--- | :--- |
| **Topologia de Código** | **7 workspaces** em Monorepo `pnpm` | Separação estrita entre apps executáveis e pacotes de domínio/contratos |
| **Superfície de API** | **69+ rotas REST** + **1 rota WebSocket** + **SSE** | Cobertura completa dos 9 módulos com validação Zod e contratos tipados |
| **Testes Automatizados** | **88+ Vitest** + **18 Playwright E2E** | Cobertura de regras de domínio, rotas HTTP, segurança e jornadas críticas |
| **Segurança de Sessão** | **Argon2id + SHA-256 + TTL 8h + Revogação Instantânea** | Cookies `HttpOnly`/`SameSite=Lax` sem tokens expostos em `localStorage` |
| **Criptografia em Repouso** | **AES-256-GCM** centralizado em `packages/domain` | Confidencialidade + autenticidade (AuthTag) para credenciais IMAP e rede |
| **Pipeline de Mídia** | **Upload até 20MB → WebP 300×300 (`sharp`)** | Processamento real de imagem com validação de integridade de volumes |
| **Resiliência de Filas** | **Transactional Outbox + BullMQ 5 + Fencing Tokens** | Zero perda de jobs entre commit SQL e enfileiramento; proteção contra *split-brain* |
| **Continuidade de Dados** | **Backup `pg_dump -Fc` + `pg_restore` validado** | Rotação automatizada e validação periódica de recuperação real |

---

## 2. Arquitetura Distribuída & Monorepo

O Insta Vortex foi estruturado como um **monorepo modular** gerenciado por `pnpm workspaces`, projetado para garantir compartilhamento de tipos *end-to-end* sem vazamento de dependências de infraestrutura para a camada de domínio.

### Topologia Distribuída em Produção

```mermaid
flowchart TD
    User["Operador / Navegador Web"]
    Android["Dispositivo Android (mobile-proxy-app / Kotlin + ADB)"]

    subgraph Edge["Camada de Borda & Proxy Reverso"]
        Nginx["apps/web - Nginx Reverse Proxy (Docker DNS 127.0.0.11, 20MB body limit)"]
        StaticSPA["SPA React 18 + Vite 6 + SVG Charts"]
    end

    subgraph Core["Camada de Aplicação & Orquestração"]
        API["apps/api - Fastify 4 + Node.js 22 (69+ REST + SSE + WS)"]
        Worker["apps/worker - BullMQ Consumers + sharp + ImapFlow + Cron"]
        Bridge["apps/device-bridge - WebSocket/ADB Serialized Dispatcher"]
    end

    subgraph Data["Camada de Persistência & Mensageria"]
        PG["PostgreSQL 16.6 Alpine (OLTP + Transactional Outbox + Leases)"]
        Redis["Redis (BullMQ Queues + Rate/Job State)"]
        VolMedia["Volume Persistente de Mídia (Originais + WebP 300x300)"]
        VolBackup["Volume de Backups (pg_dump -Fc + Rotação)"]
    end

    subgraph Ops["Observabilidade & Ferramentas (Profile: tools)"]
        BullBoard["Bull Board (Monitoramento de Filas)"]
        Mailpit["Mailpit (Sandbox SMTP/IMAP)"]
        BackupSvc["Serviço de Backup Automatizado"]
        MigrateSvc["Serviço migrate (Prisma Migrations)"]
    end

    User -->|"HTTPS / REST + SSE"| Nginx
    Nginx -->|"Assets Estáticos"| StaticSPA
    Nginx -->|"/api/* & /events (SSE)"| API
    Nginx -->|"/ws/devices"| Bridge
    Android <-->|"WebSocket Autenticado (Token + Fencing)"| Bridge

    API -->|"Prisma ORM 6 (TX + Outbox)"| PG
    API -->|"BullMQ Enqueue / PubSub"| Redis
    API -->|"Upload Multipart 20MB"| VolMedia
    API <-->|"Despacho / Status"| Bridge

    Worker -->|"Consume Jobs + Heartbeat"| Redis
    Worker -->|"Leases + State + Reconciliation"| PG
    Worker -->|"sharp WebP + Integrity Check"| VolMedia
    Worker -->|"ImapFlow + mailparser (TLS)"| ExtIMAP["Servidores IMAP Externos"]

    MigrateSvc -->|"Deploy Migrations"| PG
    BackupSvc -->|"pg_dump -Fc"| PG
    BackupSvc -->|"Write & Rotate"| VolBackup
    BullBoard -->|"Inspect Queues"| Redis
```

### Estrutura Lógica do Monorepo (7 Workspaces)

```text
insta-vortex/
├── apps/
│   ├── web/              # SPA React 18, Vite 6, Tailwind 3, React Query v5, Zustand, SVG Charts, SSE Client
│   ├── api/              # Fastify 4, Node 22, 69+ REST endpoints, SSE Streamer, WS Gateway, Pino, Auth
│   ├── worker/           # BullMQ 5 Processors, Outbox Poller, sharp Media Pipeline, ImapFlow, Retention Jobs
│   └── device-bridge/    # Ponte WebSocket/ADB, autenticação por token, filas serializadas por aparelho
├── packages/
│   ├── domain/           # Regras puras, AES-256-GCM Vault, CSV RFC 4180 + Anti-Injection, Generators, Bio Engine
│   ├── contracts/        # Schemas Zod compartilhados, DTOs, SSE Event Envelopes, WS Protocol Frames
│   └── database/         # Schema Prisma 6, migrations versionadas, client factory, helpers transacionais
├── infra/
│   ├── docker/           # Dockerfiles multi-stage, Nginx conf (DNS resolver), scripts de backup/restore
│   └── scripts/          # Port Guards (PowerShell/Shell), automação de QA, seed e verificação de saúde
└── companion/
    └── mobile-proxy-app/ # Aplicativo Android (Kotlin) para pareamento com device-bridge
```

### Regras de Fronteira entre Workspaces

| Workspace | Pode Importar | Proibido Importar | Responsabilidade Primária |
| :--- | :--- | :--- | :--- |
| `packages/contracts` | Apenas `zod` e tipos puros | Qualquer `apps/*`, `database`, `domain` | Fonte única da verdade para contratos HTTP, SSE e WebSocket |
| `packages/domain` | `packages/contracts`, Node `crypto` | Prisma, Fastify, Redis, React | Lógica de negócio pura, criptografia AES-256-GCM, parser CSV, geradores |
| `packages/database` | `packages/contracts`, Prisma Client | Fastify, BullMQ, React | Modelo relacional, migrações, transações e repositórios base |
| `apps/api` | Todos os `packages/*` | `apps/web`, `apps/worker` | Borda HTTP/SSE/WS, autenticação, autorização, escrita no Outbox |
| `apps/worker` | Todos os `packages/*` | `apps/web`, `apps/api` | Processamento assíncrono, `sharp`, `ImapFlow`, reconciliação e retenção |
| `apps/device-bridge` | `packages/contracts`, `packages/domain` | `apps/web`, `apps/worker` | Gerenciamento de sockets Android/ADB, serialização e *fencing tokens* |
| `apps/web` | `packages/contracts` (tipos/schemas) | `packages/database`, `packages/domain` (crypto) | Interface reativa, estado de cliente, gráficos SVG e consumo SSE |

> Para o detalhamento completo das 10 Decisões Arquiteturais (ADRs), máquinas de estado formais e estratégia de escala horizontal, consulte [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).

---

## 3. Matriz Completa de Tecnologias, Linguagens & Versões

### Linguagens Utilizadas no Ecossistema

| Linguagem | Escopo no Projeto | Papel Técnico |
| :--- | :--- | :--- |
| **TypeScript 5.7** | Todos os 7 workspaces (`apps/*` e `packages/*`) | Tipagem estrita *end-to-end*, contratos compartilhados e zero `any` implícito |
| **SQL (PostgreSQL 16)** | Migrações Prisma, índices parciais, agregações analíticas | Integridade ACID, *Transactional Outbox*, consultas de telemetria e paginação por cursor |
| **Kotlin (Android)** | Companion `mobile-proxy-app` | Agente de dispositivo pareado via WebSocket/ADB com `device-bridge` |
| **Shell / PowerShell** | Automação, Port Guards, Backup & Restore | Proteção de portas do host, rotina `pg_dump -Fc`/`pg_restore` e pipelines de CI/QA |
| **Nginx Conf** | Container `web` (Proxy Reverso & Static Server) | Roteamento SPA, proxy HTTP/SSE/WS, `client_max_body_size 20m` e resolver DNS do Docker |

### Stack Detalhada por Camada

| Camada | Tecnologias & Bibliotecas | Motivação Arquitetural |
| :--- | :--- | :--- |
| **Frontend (`apps/web`)** | React 18, TypeScript 5.7, Vite 6, Tailwind CSS 3, TanStack React Query v5, Zustand, React Hook Form, Zod, React Router v6 | Separação limpa entre *server state* (React Query) e *UI/stream state* (Zustand); formulários validados pelos mesmos schemas Zod da API |
| **Visualização de Dados** | **Gráficos SVG Nativos** (Barras, Rosca, Área) | Renderização leve, acessível, responsiva e sem *bundle bloat* de bibliotecas pesadas de charting |
| **Streaming Real-Time** | **Server-Sent Events (SSE)** + `Last-Event-ID` | Fluxo unidirecional eficiente sobre HTTP, reconexão automática com *backoff* e replay determinístico de eventos |
| **Backend API (`apps/api`)** | Node.js 22 LTS, Fastify 4, Prisma ORM 6, `ws`, Pino Logger, `@fastify/cookie`, `@fastify/multipart` | Baixo overhead de serialização JSON, plugins encapsulados, logs estruturados com redação automática de segredos |
| **Filas & Assincronismo** | Redis + **BullMQ 5** + **Bull Board** | Filas persistentes, retries exponenciais, *rate limiting*, prioridades, *fencing tokens* e inspeção visual no profile `tools` |
| **Processamento de Mídia** | **`sharp`** (libvips) | Redimensionamento em alta velocidade para miniaturas `300×300 WebP`, remoção de metadados EXIF e validação de integridade |
| **Processamento IMAP** | **`ImapFlow`** + **`mailparser`** | Conexões IMAP assíncronas modernas com TLS, teste real de conectividade e parsing estruturado de mensagens MIME |
| **Segurança & Criptografia** | **`argon2`** (`argon2id`), Node `crypto` (`AES-256-GCM`, `SHA-256`, `timingSafeEqual`) | Padrões modernos de resistência a brute-force, ataques de temporização e criptografia autenticada em repouso |
| **Banco de Dados** | **PostgreSQL 16.6 Alpine** | Transações ACID robustas, suporte nativo a JSONB, índices B-Tree compostos para cursor pagination e `pg_dump -Fc` |
| **Qualidade & Testes** | **Vitest** (88+ testes), **Playwright** (18 cenários E2E) | Feedback rápido em domínio/API combinado com validação real em navegador contra a stack completa |
| **Infraestrutura** | **Docker Compose** multi-serviço, Nginx, Mailpit | Ambientes reprodutíveis, isolamento de rede interna, migrações automatizadas e backups com rotação |

---

---

## 4. Deep-Dive nos 9 Módulos Principais da Plataforma

O **Insta Vortex** organiza toda a operação em **9 módulos coesos**, cada um suportado por rotas REST dedicadas em `apps/api`, contratos Zod em `packages/contracts`, regras de negócio em `packages/domain`, processamento assíncrono em `apps/worker` (quando aplicável) e telas reativas em `apps/web`.

### 4.1 Painel Analítico & Telemetria

O dashboard operacional oferece visão imediata da saúde da operação sem depender de *data warehouses* externos ou bibliotecas de gráficos pesadas que inflacionam o bundle JavaScript.

- **4 Gráficos SVG Nativos de Alta Performance**:
  1. **Gráfico de Barras (Distribuição de Status de Perfis)**: exibe volume real por estado (ativos, em processamento, arquivados, com falha) diretamente de agregações `GROUP BY` no PostgreSQL 16.
  2. **Gráfico de Rosca / Donut (Saúde das Execuções em Lote)**: mostra a proporção entre tarefas concluídas, em andamento, pausadas e com erro, com totalizadores centrais responsivos.
  3. **Gráfico de Área Temporal (Throughput de Processamento)**: série temporal agregada por janela (horas/dias) refletindo o ritmo real de conclusão de jobs no `apps/worker`.
  4. **Gráfico Comparativo de Mídia & Conectividade (Barras Horizontais/Indicadores)**: consolida status de integridade de ativos de mídia (`sharp`) e disponibilidade de caixas IMAP/dispositivos conectados.
- **Zero Bloat de Charting**: implementados diretamente em React + SVG puro com cálculo determinístico de escalas, *tooltips* acessíveis via teclado/mouse e *skeleton loaders* sincronizados com **TanStack React Query v5**.
- **Atualização Orientada a Eventos**: eventos recebidos via SSE invalidam seletivamente as chaves de cache relevantes no React Query, mantendo os gráficos sincronizados sem polling agressivo.

### 4.2 Gestão de Perfis em Larga Escala

Projetado para operar com fluidez sobre dezenas ou centenas de milhares de registros sem degradação de latência em páginas profundas.

- **Paginação por Cursor (*Keyset Pagination*)**: substitui `OFFSET/LIMIT` tradicional por cursores opacos baseados em `(createdAt, id)` apoiados por índice B-Tree composto no PostgreSQL 16 — garantindo complexidade $O(\log N)$ consistente independentemente da profundidade da navegação.
- **CRUD Completo com Arquivamento Seguro (*Soft-Archive*)**: perfis arquivados saem da fila operacional ativa sem quebrar integridade referencial de execuções históricas e relatórios analíticos.
- **Sistema de Tags & Busca Combinada**: filtragem simultânea por status, múltiplas tags, faixa temporal e busca textual indexada.
- **Exportação CSV Segura**: streaming de exportação compatível com RFC 4180 com sanitização ativa contra *CSV Formula Injection* (neutralizando células iniciadas por `=`, `+`, `-`, `@`, `\t`, `\r`) e exclusão automática de campos sensíveis não solicitados.

### 4.3 Geradores Sintéticos em Massa

Módulo dedicado à criação controlada de lotes sintéticos de perfis para ambientes de operação, testes de carga e provisionamento em escala.

- **Geração de Centenas/Milhares de Registros por Lote**: motor determinístico em `packages/domain` capaz de gerar lotes volumosos com garantia matemática de **zero colisões internas** (usernames, identificadores e e-mails únicos validados tanto em memória no lote quanto via constraints `UNIQUE` no PostgreSQL).
- **Senhas Mascaradas com Revelação Explícita**: credenciais geradas nunca aparecem em texto claro por padrão nas tabelas ou listagens. A interface exibe máscara (`••••••••••••`) e exige uma ação explícita de revelação controlada por item, com auto-ocultação por tempo e rastreabilidade de auditoria.
- **Configuração Parametrizada**: suporte a prefixos, padrões de nomenclatura, associação automática de tags de lote e vínculo opcional com templates de biografia.

### 4.4 Importação Inteligente CSV/JSON

Ingestão massiva de dados externos com tolerância zero a payloads maliciosos ou inconsistências silenciosas.

- **Parser RFC 4180 Próprio (`packages/domain`)**: trata corretamente campos entre aspas, quebras de linha embutidas, aspas escapadas (`""`), BOM UTF-8 e variações de delimitador (`;` / `,`).
- **Neutralização de *CSV Formula Injection***: detecta e neutraliza payloads potencialmente executáveis em planilhas eletrônicas (Excel/LibreOffice) tanto na entrada quanto na exportação.
- **Descarte Automático de Colunas Sensíveis**: cabeçalhos mapeados em lista de bloqueio (como cookies brutos, tokens de sessão ou segredos não autorizados) são descartados automaticamente antes mesmo de atingir a camada de persistência, com relatório explícito ao operador.
- **Fluxo em Duas Etapas (`Preview` → `Commit`)**:
  1. **Preview Linha a Linha**: o operador visualiza exatamente quais linhas são válidas, quais possuem avisos, quais duplicam registros existentes e quais falharam na validação Zod — antes de qualquer escrita definitiva no banco.
  2. **Revalidação Server-Side no Commit**: o endpoint de commit nunca confia cegamente no resultado do preview enviado pelo navegador; toda a validação estrutural, sanitização e verificação de unicidade é reexecutada no servidor dentro de transação controlada.

### 4.5 Pipeline de Mídia com `sharp`

Gestão completa do ciclo de vida de ativos visuais (avatares, fotos de perfil e mídias de lote) sem sobrecarregar o banco de dados com BLOBs gigantes.

- **Upload Multipart até 20MB**: configurado em sincronia entre Nginx (`client_max_body_size 20m`) e Fastify (`@fastify/multipart`), com validação estrita de MIME type e *magic bytes* reais do arquivo.
- **Processamento Real com `sharp` no `apps/worker`**:
  - Geração automática de **miniaturas padronizadas `300×300` em formato WebP** (otimizadas para carregamento instantâneo na grade do `apps/web`).
  - Remoção automática de metadados EXIF/GPS para privacidade e redução de tamanho.
  - Cálculo de hash de integridade (SHA-256) para deduplicação e auditoria.
- **Verificação de Integridade de Volumes**: rotina dedicada no `apps/worker` compara registros de mídia no PostgreSQL contra os arquivos físicos presentes no volume Docker, sinalizando arquivos corrompidos ou ausentes e removendo órfãos de uploads abortados.

### 4.6 Templates de Biografias

Motor de composição textual dinâmica para padronização e variação em escala de descrições de perfis.

- **Motor de Variáveis (`packages/domain`)**: suporta placeholders tipados (ex.: `{{nome}}`, `{{cidade}}`, `{{nicho}}`, `{{cta}}`) com validação sintática em tempo de criação e detecção de variáveis não declaradas ou malformadas.
- **Renderização com Prévia em Tempo Real**: o editor no `apps/web` executa validação Zod e renderiza instantaneamente a prévia final com contador de caracteres, alertas de limite e simulação de dados de exemplo.
- **Reuso em Execuções em Lote**: templates versionados podem ser vinculados diretamente a campanhas de atualização orquestradas pelo BullMQ.

### 4.7 Orquestrador de Execuções & Filas (BullMQ + SSE)

Coração operacional do Insta Vortex, responsável por coordenar operações assíncronas compostas por centenas ou milhares de subtarefas individuais.

- **Ciclo de Vida Completo**: suporta criação de lotes, **pausa cooperativa**, **retomada exata do ponto onde parou** e **cancelamento gracioso** sem corromper tarefas já finalizadas.
- **Transactional Outbox + BullMQ 5**: garante que toda execução aceita pela API seja inevitavelmente enfileirada no Redis, mesmo diante de reinicializações abruptas.
- **Streaming SSE ao Vivo**: cada mudança de estado de tarefa emite um evento persistido e transmitido em tempo real à interface com barra de progresso real, taxa de throughput e log de eventos filtrável.
- **Monitoramento via Bull Board**: disponível sob o profile Docker `tools` para inspeção aprofundada de filas (`waiting`, `active`, `completed`, `failed`, `delayed`) pela equipe de engenharia.

### 4.8 Monitoramento IMAP & Conexões de Rede

Módulo voltado à gestão segura e validação real de caixas de e-mail IMAP associadas aos perfis e rotinas de verificação.

- **Credenciais Cifradas em Repouso (AES-256-GCM)**: senhas IMAP, tokens de app e configurações sensíveis são cifrados via `packages/domain` antes de tocar o PostgreSQL; a API nunca retorna senhas decifradas nas respostas de listagem.
- **Testes Reais TCP/IMAP (`ImapFlow` + `mailparser`)**:
  - Validação ativa de handshake TCP/TLS, autenticação IMAP e seleção de caixa (`INBOX`).
  - Leitura controlada e parsing estruturado MIME via `mailparser` para extração segura de mensagens relevantes.
  - Classificação granular de falhas (timeout de rede, erro TLS, credencial inválida, bloqueio do provedor) exibida no painel operacional.
- **Ambiente de Teste Isolado com Mailpit**: no profile Docker `tools`, o **Mailpit** fornece um servidor de correio local para validação automatizada de fluxos sem dependência de provedores externos.

### 4.9 Ponte de Dispositivos (`device-bridge` WebSocket/ADB)

Camada especializada para comunicação bidirecional de baixa latência entre a plataforma web e dispositivos físicos Android executando o companion **`mobile-proxy-app` (Kotlin)** ou conectados via **ADB**.

- **Autenticação por Token Dedicado**: cada aparelho registrado possui credencial única validada no handshake WebSocket antes da promoção da conexão para o registro ativo de dispositivos.
- **Despacho Serializado por Aparelho**: uma fila dedicada por `deviceId` assegura que um dispositivo físico nunca receba dois comandos concorrentes simultâneos, eliminando conflitos de interface ou sessões ADB.
- **Leases com *Fencing Tokens***: cada comando ou sessão de execução recebe um token monotônico verificado ponta a ponta para rejeitar respostas tardias de conexões anteriores ou reconectadas.
- **Telemetria de Conectividade**: status online/offline, latência de heartbeat, última atividade e fila pendente por aparelho são refletidos em tempo real no dashboard.

### Resumo Consolidado dos 9 Módulos

| # | Módulo | Workspaces Envolvidos | Diferencial Técnico Principal |
| :-: | :--- | :--- | :--- |
| 1 | **Painel Analítico & Telemetria** | `web`, `api`, `database` | 4 gráficos SVG nativos alimentados por agregações reais do PostgreSQL |
| 2 | **Gestão de Perfis em Larga Escala** | `web`, `api`, `domain`, `database` | Paginação por cursor $O(\log N)$, tags, soft-archive e exportação CSV segura |
| 3 | **Geradores Sintéticos em Massa** | `web`, `api`, `domain`, `database` | Lotes sem colisões internas e senhas mascaradas com revelação explícita |
| 4 | **Importação Inteligente CSV/JSON** | `web`, `api`, `domain`, `database` | Parser RFC 4180, anti CSV Formula Injection, preview + revalidação no commit |
| 5 | **Pipeline de Mídia (`sharp`)** | `web`, `api`, `worker`, `database` | Upload 20MB, WebP 300×300, remoção EXIF e auditoria de integridade de volume |
| 6 | **Templates de Biografias** | `web`, `api`, `domain`, `database` | Motor de variáveis com validação sintática e prévia em tempo real |
| 7 | **Orquestrador de Execuções** | `web`, `api`, `worker`, `database` | Transactional Outbox, BullMQ 5, pause/resume/cancel e SSE com replay |
| 8 | **Monitoramento IMAP & Rede** | `web`, `api`, `worker`, `domain` | `ImapFlow` + `mailparser` reais com credenciais cifradas AES-256-GCM |
| 9 | **Ponte de Dispositivos** | `web`, `api`, `device-bridge`, `mobile-proxy-app` | WebSocket autenticado, despacho serializado por aparelho e fencing tokens |

---

---

## 5. Arquitetura de Filas, Transactional Outbox & Fencing Tokens

Um dos pilares de engenharia mais críticos do **Insta Vortex** é a garantia de confiabilidade no processamento assíncrono em larga escala. Em sistemas que combinam banco relacional (PostgreSQL) e broker de filas em memória (Redis/BullMQ), operações ingênuas de escrita dupla (*dual-write*) inevitavelmente geram perda silenciosa de jobs ou execuções duplicadas sob falhas de rede ou reinicializações.

### 5.1 Fluxo do Transactional Outbox Pattern

```mermaid
sequenceDiagram
    autonumber
    participant Client as apps/web (Operador)
    participant API as apps/api (Fastify 4)
    participant PG as PostgreSQL 16
    participant Relay as Outbox Relay / Worker
    participant Redis as Redis + BullMQ 5
    participant Consumer as Worker Processor

    Client->>API: POST /api/executions (lote de N itens)
    API->>PG: BEGIN TRANSACTION
    API->>PG: INSERT executions (status = QUEUED, fencingToken = 1)
    API->>PG: INSERT execution_items (N registros PENDING)
    API->>PG: INSERT outbox_events (event = EXECUTION_CREATED, publishedAt = NULL)
    API->>PG: COMMIT TRANSACTION
    API-->>Client: 202 Accepted (executionId + metadata)

    Note over Relay,PG: Despacho Garantido (At-Least-Once)
    Relay->>PG: SELECT * FROM outbox_events WHERE publishedAt IS NULL FOR UPDATE SKIP LOCKED
    Relay->>Redis: queue.add(name, payload, { jobId: deterministicId })
    Relay->>PG: UPDATE outbox_events SET publishedAt = NOW()

    Note over Consumer,PG: Execução Protegida por Fencing Token
    Consumer->>Redis: Consome job idempotente
    Consumer->>PG: Adquire/Valida Lease (fencingToken = K)
    Consumer->>PG: Atualiza ExecutionItem WHERE id = ? AND fencing_token = K
    Consumer->>PG: INSERT execution_events (para replay SSE)
    Consumer-->>Redis: ACK job concluído
```

### 5.2 Garantias de Confiabilidade das Filas (BullMQ 5)

| Mecanismo | Implementação no Insta Vortex | Problema Evitado |
| :--- | :--- | :--- |
| **Transactional Outbox** | Registro de execução + evento de outbox gravados na mesma transação ACID no PostgreSQL 16 | Perda de jobs se a API cair após o `COMMIT` ou se o Redis estiver temporariamente indisponível |
| **Jobs Idempotentes** | `jobId` determinístico derivado de `(executionId, itemId, attemptEpoch)` + checagem de estado terminal no banco | Processamento duplicado caso o Outbox Relay republique um evento após falha de ACK |
| **Fencing Tokens** | Inteiro monotonicamente crescente incrementado a cada nova aquisição de lease | *Split-brain* e sobrescrita de estado por um worker zumbi que sofreu pausa de GC ou perda de rede |
| **Pausa & Retomada Cooperativa** | Verificação do estado da execução pai antes de cada item + preservação dos itens `PENDING` | Perda de progresso ou corrupção de itens já `SUCCEEDED` ao pausar um lote grande |
| **Reconciliação Automática no Boot** | Rotina executada na inicialização do `apps/worker` que detecta leases vencidos e execuções órfãs em `RUNNING` | Execuções eternamente presas em `RUNNING` após queda abrupta de energia ou restart de container |
| **Backoff Exponencial** | Retentativas configuradas por tipo de fila (ex.: falhas transitórias de rede/IMAP vs erros permanentes de validação) | Tempestades de retentativas (*retry storms*) contra servidores IMAP externos ou dispositivos |

### 5.3 Topologia de Filas BullMQ

| Fila | Concorrência & Perfil | Responsabilidade |
| :--- | :--- | :--- |
| `executions.orchestrator` | Controlada por lease | Coordena despacho de itens, pausa/retomada e fechamento de execuções |
| `executions.items` | Paralelismo configurável | Execução unitária de tarefas de perfil com *fencing token* e emissão de eventos SSE |
| `media.processing` | CPU-bound (isolada) | Processamento `sharp` (miniaturas `300×300 WebP`, remoção EXIF, hash SHA-256) |
| `media.integrity` | Agendada (Cron) | Auditoria de integridade entre registros PostgreSQL e arquivos físicos no volume |
| `imap.monitoring` | IO-bound com timeout | Testes TCP/TLS/IMAP reais (`ImapFlow` + `mailparser`) com credenciais AES-256-GCM |
| `system.retention` | Agendada (Cron) | Expurgo de sessões expiradas/revogadas, eventos antigos e limpeza de arquivos temporários |

---

## 6. Protocolo de Streaming em Tempo Real (SSE) & Replay

Para proporcionar telemetria instantânea sem polling constante e sem o overhead operacional de manter estado bidirecional no frontend, o **Insta Vortex** implementa um canal **Server-Sent Events (SSE)** autenticado com suporte completo a **replay de histórico via `Last-Event-ID`**.

### 6.1 Fluxo de Conexão, Heartbeat e Reconexão Inteligente

```mermaid
sequenceDiagram
    autonumber
    participant UI as apps/web (SSE Client + Zustand)
    participant Nginx as Nginx (proxy_buffering off)
    participant API as apps/api (SSE Streamer)
    participant PG as PostgreSQL 16 (execution_events)

    UI->>Nginx: GET /api/events/stream (Cookie HttpOnly)
    Nginx->>API: Proxy HTTP/1.1 Keep-Alive (X-Accel-Buffering: no)
    API->>API: Valida sessão SHA-256 no banco
    API-->>UI: 200 OK (Content-Type: text/event-stream)
    API-->>UI: id: 1042 | event: execution.progress | data: {...}
    API-->>UI: : heartbeat (a cada intervalo fixo)

    Note over UI,API: Queda momentânea de rede ou troca de aba
    UI-xAPI: Conexão interrompida (último evento recebido = 1042)
    UI->>UI: Backoff exponencial com jitter (1s -> 2s -> 4s...)
    UI->>Nginx: GET /api/events/stream + Header Last-Event-ID: 1042
    Nginx->>API: Encaminha requisição com Last-Event-ID: 1042
    API->>PG: SELECT * FROM execution_events WHERE seq > 1042 ORDER BY seq ASC
    API-->>UI: Replay ordenado: id: 1043, id: 1044, id: 1045
    API-->>UI: Retoma transmissão ao vivo: id: 1046...
```

### 6.2 Especificação Conceitual do Envelope SSE

Todos os eventos transmitidos no stream seguem um contrato estrito definido em `packages/contracts`:

```text
id: <sequencial_monotonico_bigint>
event: <dominio.acao>
data: {
  "eventId": "1045",
  "type": "execution.item.completed",
  "executionId": "exec_...",
  "occurredAt": "2026-05-12T14:22:09.412Z",
  "payload": {
    "itemId": "item_...",
    "status": "SUCCEEDED",
    "completedCount": 318,
    "failedCount": 2,
    "totalCount": 500
  }
}
```

### 6.3 Integração SSE ↔ Zustand ↔ TanStack React Query v5

- **Zustand** gerencia o estado da conexão (`CONNECTING`, `OPEN`, `RECONNECTING`, `DISCONNECTED`), o último `eventId` confirmado e o buffer circular de logs ao vivo exibido no console operacional.
- **TanStack React Query v5** recebe invalidações granulares e *optimistic cache updates* disparados pelos eventos SSE (ex.: ao receber `execution.progress`, o cache do detalhe da execução é atualizado imediatamente sem precisar refazer `GET` completo a cada item).
- **Prevenção de Vazamento de Memória**: o histórico de log em tela mantém um teto fixo de entradas recentes em memória e encerra o `EventSource` automaticamente em `logout` ou revogação de sessão (`401`).

---

## 7. Pipeline de Mídia, Monitoramento IMAP & Retenção Automática

O processo **`apps/worker`** concentra toda a carga assíncrona pesada fora do *event loop* da API HTTP, garantindo que uploads de 20MB, redimensionamentos de imagem e handshakes IMAP lentos nunca afetem a latência das rotas interativas.

### 7.1 Pipeline de Mídia (`sharp`)

```mermaid
flowchart LR
    Upload["Upload Multipart <= 20MB (Nginx + Fastify)"]
    Validate["Validação MIME + Magic Bytes + UUID Opaco"]
    DiskOrig["Volume Persistente (Arquivo Original)"]
    Queue["BullMQ: media.processing"]
    Sharp["apps/worker: sharp (limitInputPixels + Strip EXIF)"]
    Thumb["Miniatura 300x300 WebP"]
    Hash["SHA-256 + Metadados no PostgreSQL"]
    Audit["Job Cron: Auditoria de Integridade de Volumes"]

    Upload --> Validate --> DiskOrig --> Queue --> Sharp
    Sharp --> Thumb --> Hash
    Audit -.->|"Verifica existência & hash"| DiskOrig
    Audit -.->|"Verifica existência"| Thumb
```

- **Padronização Visual**: todas as miniaturas são convertidas para **300×300 pixels em WebP** com compressão balanceada, reduzindo o tráfego de rede das listagens em até 90% em comparação aos originais enviados.
- **Integridade de Volumes**: o job periódico verifica se cada registro ativo no PostgreSQL possui seus arquivos correspondentes íntegros no volume montado, sinalizando inconsistências e removendo arquivos temporários órfãos de uploads interrompidos.

### 7.2 Monitoramento Real de Caixas IMAP (`ImapFlow` + `mailparser`)

- **Decifragem Just-in-Time**: a senha IMAP permanece cifrada em **AES-256-GCM** no PostgreSQL e é decifrada apenas em memória dentro do worker no instante da conexão, sem nunca ser logada.
- **Diagnóstico Real de Conectividade**: testa resolução DNS, abertura TCP, negociação TLS, autenticação IMAP e acesso à pasta `INBOX`, retornando latência em milissegundos e erro classificado em caso de falha.
- **Parsing MIME Seguro**: utiliza `mailparser` para extrair cabeçalhos, remetente, assunto e corpo textual de mensagens monitoradas sem vulnerabilidades de parsing manual de MIME/UTF-8/Quoted-Printable.

### 7.3 Jobs de Retenção Automática & Expurgo de Sessões

Para evitar crescimento descontrolado de tabelas operacionais e manter higiene de segurança contínua, o `apps/worker` executa rotinas periódicas idempotentes:

| Job de Retenção | Alvo | Política Aplicada |
| :--- | :--- | :--- |
| **Expurgo de Sessões** | Tabela `sessions` (PostgreSQL) | Remove registros expirados (após TTL de 8h + janela de auditoria) e sessões revogadas antigas |
| **Retenção de Eventos SSE** | Tabela `execution_events` | Compacta/remove eventos históricos antigos preservando a janela necessária para replay e auditoria |
| **Limpeza do Outbox** | Tabela `outbox_events` | Remove eventos já publicados (`publishedAt IS NOT NULL`) após período de retenção configurável |
| **Higiene de Mídia Órfã** | Volume de Mídia | Remove uploads temporários sem registro confirmado no banco após janela de tolerância |

---

## 8. Protocolo da Ponte de Dispositivos (`device-bridge` WebSocket/ADB)

O workspace **`apps/device-bridge`** atua como gateway especializado para integrar a plataforma web a dispositivos físicos Android executando o companion **`mobile-proxy-app` (Kotlin)** ou conectados via **ADB**.

### 8.1 Arquitetura do Despacho Serializado por Aparelho

```mermaid
sequenceDiagram
    autonumber
    participant API as apps/api / apps/worker
    participant Bridge as apps/device-bridge (WS Server)
    participant Queue as Fila Serializada por deviceId
    participant Android as Android (mobile-proxy-app / Kotlin + ADB)

    Android->>Bridge: WS Connect (/ws/devices) + Header/Auth Token
    Bridge->>Bridge: Valida Device Token + Registra Sessão (fencingToken = T)
    Bridge-->>Android: AUTH_OK (sessionId, fencingToken = T, heartbeatIntervalMs)

    loop Heartbeat Contínuo
        Android->>Bridge: PING (battery, networkState, adbReady)
        Bridge-->>Android: PONG (serverTime)
    end

    API->>Bridge: Dispatch Command (deviceId, commandId, payload)
    Bridge->>Queue: Enfileira na fila exclusiva de deviceId
    Note over Queue,Android: Apenas 1 comando IN_FLIGHT por aparelho
    Queue->>Android: EXEC_CMD (commandId, fencingToken = T, timeoutMs, payload)
    Android->>Android: Executa ação local / ADB
    Android-->>Bridge: CMD_RESULT (commandId, fencingToken = T, status, metrics)
    Bridge->>Bridge: Valida fencingToken === currentToken
    Bridge-->>API: Resultado confirmado (ou erro classificado)
```

### 8.2 Garantias Operacionais da Ponte

- **Autenticação Obrigatória no Handshake**: conexões WebSocket sem token válido são encerradas imediatamente antes de alocar filas ou estado interno.
- **Exclusão Mútua por Dispositivo**: mesmo que múltiplas execuções no BullMQ direcionem comandos ao mesmo aparelho simultaneamente, o `device-bridge` serializa rigorosamente o despacho por `deviceId`, prevenindo conflitos de estado no Android/ADB.
- **Proteção contra Reconexão Fantasma (*Fencing Tokens*)**: se um aparelho perder sinal Wi-Fi/4G e reconectar rapidamente, uma nova sessão é emitida com `fencingToken = T + 1`. Qualquer frame atrasado da conexão antiga (`T`) é descartado com segurança.
- **Timeouts Determinísticos & Circuit Breaking**: comandos que excedem o timeout configurado são marcados como `TIMED_OUT`, liberando a fila do aparelho e notificando o orquestrador para aplicar a política de retry ou fallback configurada.

---

---

## 9. Modelo de Dados Conceitual & Superfície de API

### 9.1 Diagrama Entidade-Relacionamento Conceitual (PostgreSQL 16 + Prisma 6)

> *Nota NDA*: O diagrama abaixo apresenta o modelo conceitual das entidades de domínio e seus relacionamentos estruturais, sem expor nomes proprietários internos ou definições literais do `schema.prisma`.

```mermaid
erDiagram
    OPERATOR ||--o{ SESSION : "possui (SHA-256 hash, TTL 8h)"
    PROFILE ||--o{ PROFILE_TAG : "classificado por"
    TAG ||--o{ PROFILE_TAG : "agrupa"
    PROFILE }o--o| MEDIA_ASSET : "avatar / midia"
    PROFILE }o--o| BIO_TEMPLATE : "usa template"
    PROFILE }o--o| IMAP_ACCOUNT : "vinculado a"

    EXECUTION ||--|{ EXECUTION_ITEM : "orquestra"
    EXECUTION ||--o{ EXECUTION_EVENT : "emite (SSE Replay)"
    EXECUTION ||--o{ OUTBOX_EVENT : "despacha (Transactional Outbox)"
    EXECUTION_ITEM }o--o| PROFILE : "atua sobre"
    EXECUTION_ITEM }o--o| DEVICE : "despacha para"

    DEVICE ||--o{ DEVICE_SESSION : "autentica (Fencing Token)"

    OPERATOR {
        uuid id PK
        string email UK
        string passwordHash "argon2id"
        timestamp createdAt
    }

    SESSION {
        uuid id PK
        uuid operatorId FK
        string tokenHash UK "SHA-256"
        timestamp expiresAt "8h TTL"
        timestamp revokedAt
    }

    PROFILE {
        uuid id PK
        string handle UK
        string status "ACTIVE | ARCHIVED | ERROR"
        jsonb metadata
        timestamp createdAt "Cursor Index"
    }

    MEDIA_ASSET {
        uuid id PK
        string storageKey UK
        string thumbnailKey "300x300 WebP"
        string sha256
        int sizeBytes "<= 20MB"
        string integrityStatus
    }

    IMAP_ACCOUNT {
        uuid id PK
        string host
        int port
        string encryptedSecret "AES-256-GCM"
        string healthStatus
        timestamp lastCheckedAt
    }

    EXECUTION {
        uuid id PK
        string type
        string status "QUEUED | RUNNING | PAUSED | COMPLETED"
        bigint fencingToken "Monotonic"
        timestamp leaseExpiresAt
    }

    OUTBOX_EVENT {
        bigint id PK
        uuid aggregateId
        string eventType
        jsonb payload
        timestamp publishedAt
    }

    DEVICE {
        uuid id PK
        string label
        string tokenHash
        string status "ONLINE | OFFLINE"
        bigint currentFencingToken
    }
```

### 9.2 Catálogo da Superfície de API (69+ Rotas REST + 1 WebSocket + SSE)

Todas as rotas passam por validação estrita de parâmetros, query strings e payloads via schemas Zod centralizados em `packages/contracts`, com respostas de erro normalizadas e rastreabilidade por `requestId`.

| Domínio / Grupo de Rotas | Protocolo | Capacidades Cobertas |
| :--- | :---: | :--- |
| **Autenticação, Setup & Sessões** | REST | Bootstrap inicial (`timingSafeEqual`), login (`argon2id`), perfil do operador, listagem e revogação instantânea de sessões, logout seguro |
| **Painel Analítico & Telemetria** | REST | Agregações SQL em tempo real para os 4 gráficos SVG nativos (perfis, saúde de execuções, throughput temporal, integridade de mídia/IMAP) |
| **Gestão de Perfis & Tags** | REST | CRUD completo, paginação por cursor `(createdAt, id)`, busca multi-critério, gestão de tags, arquivamento (*soft-archive*) e exportação CSV segura |
| **Geradores Sintéticos em Massa** | REST | Geração parametrizada de lotes sem colisões internas, listagem com senhas mascaradas e endpoint dedicado de revelação explícita auditada |
| **Importação Inteligente CSV/JSON** | REST | Upload e `preview` linha a linha (RFC 4180 + anti-formula injection + descarte de colunas sensíveis) e `commit` com revalidação server-side |
| **Pipeline de Mídia (`sharp`)** | REST | Upload multipart até 20MB, listagem de ativos, entrega de miniaturas `300×300 WebP`, disparo de auditoria de integridade e remoção controlada |
| **Templates de Biografias** | REST | CRUD de templates, validação sintática de variáveis, endpoint de renderização/prévia em tempo real e vinculação a lotes |
| **Orquestrador de Execuções** | REST | Criação transacional (Outbox), detalhamento, listagem de `ExecutionItems`, **pause**, **resume**, **cancel** e reprocessamento de falhas |
| **Streaming de Eventos ao Vivo** | **SSE** | Stream contínuo autenticado via cookie `HttpOnly` com suporte a `Last-Event-ID` para replay ordenado e heartbeats periódicos |
| **Monitoramento IMAP & Rede** | REST | Cadastro com cifragem **AES-256-GCM**, teste real TCP/TLS/IMAP (`ImapFlow`), inspeção segura de mensagens (`mailparser`) e histórico de saúde |
| **Ponte de Dispositivos** | REST + **WebSocket** | Registro/revogação de dispositivos, telemetria de status, despacho serializado e canal WebSocket `/ws/devices` autenticado por token |
| **Saúde & Diagnóstico** | REST | Probes de liveness/readiness verificando conectividade com PostgreSQL 16, Redis e estado dos serviços |

---

## 10. Segurança, Criptografia & Governança de Segredos

A segurança foi tratada como requisito estrutural de primeira classe desde o primeiro commit — não como uma camada cosmética adicionada ao final.

### Pilares de Segurança Implementados

| Pilar | Tecnologia / Padrão | Detalhamento |
| :--- | :--- | :--- |
| **Senhas de Operadores** | **`argon2id`** | Algoritmo *memory-hard* com salt CSPRNG único por usuário |
| **Setup Inicial Protegido** | **`crypto.timingSafeEqual`** | Comparação em tempo constante contra ataques de temporização |
| **Sessões Web** | **Cookie `HttpOnly` + `SameSite=Lax` + SHA-256** | Token opaco de 256 bits no cookie; apenas o hash SHA-256 é gravado no PostgreSQL; **expiração de 8h** e **revogação instantânea** |
| **Credenciais em Repouso** | **AES-256-GCM** (`packages/domain`) | Criptografia autenticada com IV de 96 bits único por registro, AuthTag de 128 bits e envelope versionado |
| **Logs Livres de Segredos** | **Pino Redaction** | Redação automática em tempo de serialização de cookies, `Authorization`, senhas, segredos IMAP e tokens |
| **Defesa CSV / JSON** | **RFC 4180 + Anti-Formula Injection** | Neutralização de células iniciadas por `=`, `+`, `-`, `@`, `\t`, `\r` e descarte automático de colunas sensíveis |
| **Isolamento de Rede** | **Docker Internal Network + Port Guards** | Zero exposição de portas proibidas no host (PostgreSQL e Redis isolados); ferramentas (`Bull Board`, `Mailpit`) restritas ao profile `tools` |

> Para o Modelo de Ameaças STRIDE completo, especificações do cofre AES-256-GCM, política NDA e Playbook de Resposta a Incidentes, consulte [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md).

---

## 11. Estratégia de Testes, QA & Garantia de Qualidade

A confiabilidade contínua do **Insta Vortex** em produção é sustentada por uma suíte automatizada em múltiplas camadas, combinando velocidade de feedback no domínio com verificação realista de ponta a ponta em navegador.

### Pirâmide de Testes Real do Projeto

```mermaid
flowchart TD
    E2E["18 Cenários E2E (Playwright) - Navegador Real + Stack Completa"]
    API["Testes de Integração HTTP/API (Vitest) - Rotas, Auth, Outbox, SSE"]
    Unit["Testes Unitários de Domínio (Vitest) - AES-256-GCM, CSV RFC 4180, Generators, Bio Engine"]

    E2E --> API --> Unit
```

### Cobertura das Suítes Automatizadas

| Suíte | Ferramenta | Escopo | Principais Cenários Cobertos |
| :--- | :---: | :---: | :--- |
| **Domínio & API (`88+ testes`)** | **Vitest** | `packages/domain` e `apps/api` | Cifragem/decifragem AES-256-GCM e detecção de adulteração de AuthTag; parser CSV RFC 4180; neutralização de *CSV Formula Injection*; descarte de colunas sensíveis; unicidade em geradores sintéticos; motor de templates de biografia; hashing `argon2id` e `timingSafeEqual`; validação Zod das rotas REST; transições de máquina de estado e fencing tokens; redação de segredos no Pino |
| **Jornadas Críticas (`18 cenários`)** | **Playwright** | Stack completa (`web` + `api` + `worker` + `PG` + `Redis`) | Fluxo completo de login e persistência de cookie `HttpOnly`; **revogação instantânea de sessão** e bloqueio imediato de requisições; geração em massa de perfis sintéticos com mascaramento e revelação explícita de senha; importação inteligente CSV/JSON (preview linha a linha + commit revalidado); criação, pausa, retomada e acompanhamento de execuções com **SSE ao vivo** e reconexão |

### Disciplina de Regressão na Manutenção Evolutiva

- Toda nova funcionalidade ou correção em `packages/domain` exige testes unitários determinísticos no Vitest.
- Qualquer alteração em contratos (`packages/contracts`) valida automaticamente a compilação TypeScript 5.7 em todos os **7 workspaces** do monorepo.
- Antes de promoções para produção, a suíte **Playwright E2E** valida os 18 fluxos críticos contra o ambiente containerizado completo (incluindo o proxy reverso Nginx).

---

## 12. Infraestrutura Docker Compose, Nginx & Backup/Restore

O **Insta Vortex** opera sob uma topologia **Docker Compose multi-serviço** projetada para reprodutibilidade total, isolamento de rede e operação segura com zero dependência de configurações manuais frágeis no host.

### 12.1 Serviços do Stack Docker Compose

| Serviço | Imagem / Base | Papel Operacional | Profile |
| :--- | :--- | :--- | :---: |
| **`web`** | Nginx + Bundle Vite 6 | Serve a SPA estática, atua como proxy reverso HTTP/SSE/WS com **resolver DNS do Docker (`127.0.0.11`)** e **`client_max_body_size 20m`** | Padrão |
| **`api`** | Node.js 22 (Multi-stage) | Servidor Fastify 4 com 69+ rotas REST, streaming SSE e integração com `device-bridge` | Padrão |
| **`worker`** | Node.js 22 (Multi-stage) | Consumers BullMQ 5, Outbox Relay, pipeline `sharp`, `ImapFlow` + `mailparser`, reconciliação no boot e jobs de retenção | Padrão |
| **`device-bridge`** | Node.js 22 (Multi-stage) | Servidor WebSocket autenticado para dispositivos Android (`mobile-proxy-app` / ADB) com despacho serializado | Padrão |
| **`migrate`** | Node.js 22 + Prisma 6 | Container efêmero que aplica migrações versionadas antes do startup da `api` e do `worker` | Padrão |
| **`postgres`** | `postgres:16.6-alpine` | Persistência relacional ACID, Outbox transacional, leases e agregações analíticas (sem porta exposta no host) | Padrão |
| **`redis`** | Redis Alpine | Broker persistente das filas BullMQ 5 (sem porta exposta no host) | Padrão |
| **`backup`** | PostgreSQL Tools + Cron | Executa **`pg_dump -Fc`** periódico, aplica rotação automática e suporta validação via **`pg_restore`** | Padrão |
| **`bull-board`** | Bull Board UI | Interface web de inspeção profunda de filas BullMQ | `tools` |
| **`mailpit`** | Mailpit | Sandbox SMTP/IMAP local para validação de fluxos de e-mail sem provedores externos | `tools` |

### 12.2 Destaques de Engenharia no Nginx & Operação

1. **Resolução Dinâmica de DNS do Docker**: utilizando `resolver 127.0.0.11 valid=10s`, o Nginx nunca fica preso a IPs antigos de containers reiniciados (`api` ou `device-bridge`), eliminando erros `502 Bad Gateway` pós-restart.
2. **Streaming SSE sem Buffering**: as rotas de eventos desabilitam buffering (`proxy_buffering off`, `X-Accel-Buffering: no`) e utilizam HTTP/1.1 Keep-Alive com timeouts adequados para conexões persistentes.
3. **Backup & Restore Comprovado**: o serviço `backup` gera dumps binários compactados com `pg_dump -Fc`, mantém rotação controlada por janela e conta com procedimento automatizado de verificação via `pg_restore`, assegurando recuperabilidade real em caso de desastre.
4. **Port Guards**: scripts Shell/PowerShell validam antes de cada subida que nenhuma porta proibida (como PostgreSQL ou Redis) esteja vinculada ao host.

---

---

## 13. Desafios Reais de Engenharia & Soluções Implementadas

Sistemas distribuídos em produção revelam falhas sutis que raramente aparecem em protótipos simples. Abaixo estão **8 desafios reais de engenharia** enfrentados e resolvidos durante a construção e evolução contínua do **Insta Vortex**.

### Caso 1 — `502 Bad Gateway` no Nginx Após Restart de Containers

- **Contexto do Problema**: Durante atualizações ou reinicializações individuais dos containers `api` ou `device-bridge` no Docker Compose, o container `web` (Nginx) passava a retornar `502 Bad Gateway` para todas as requisições, mesmo com a API já saudável novamente.
- **Causa Raiz**: Por padrão, quando o Nginx encontra um `proxy_pass http://api:3000` estático, ele resolve o nome DNS `api` apenas uma única vez durante o startup e mantém o endereço IP em cache indefinidamente. Ao recriar o container, o Docker atribui um novo IP na rede interna.
- **Solução Arquitetural Aplicada**:
  1. Declaração explícita do resolver DNS embutido do Docker (`resolver 127.0.0.11 valid=10s ipv6=off;`).
  2. Uso de variáveis dinâmicas de upstream no Nginx, forçando re-resolução periódica a cada 10 segundos sem recarregar o processo.
  3. Ajuste fino de timeouts e `proxy_buffering off` nas rotas SSE e WebSocket.
- **Resultado Verificado**: Restarts independentes de `api` ou `device-bridge` passaram a ocorrer sem derrubar o proxy reverso, e o cliente SSE reconecta automaticamente via `Last-Event-ID`.

### Caso 2 — Perda Silenciosa de Jobs (*Dual-Write*) Entre PostgreSQL e Redis

- **Contexto do Problema**: Ao criar uma execução em lote gravando no PostgreSQL e em seguida enfileirando no BullMQ/Redis, qualquer oscilação de rede ou restart da API entre os dois passos deixava a execução presa em `QUEUED` sem job correspondente na fila.
- **Causa Raiz**: PostgreSQL e Redis não compartilham uma transação distribuída nativa; chamadas sequenciais configuram um antipadrão clássico de *dual-write*.
- **Solução Arquitetural Aplicada**:
  1. Adoção integral do **Transactional Outbox Pattern**: a criação da execução, seus itens e o evento `outbox_events` são gravados na mesma transação ACID no PostgreSQL 16.
  2. Um relay dedicado lê eventos pendentes com `FOR UPDATE SKIP LOCKED` e publica jobs no BullMQ 5 com `jobId` determinístico (idempotente).
  3. Em caso de queda do Redis, os eventos aguardam com segurança no PostgreSQL e são drenados automaticamente assim que o broker retorna.
- **Resultado Verificado**: Zero execuções órfãs ou perdidas mesmo sob testes de caos com reinicialização abrupta de containers.

### Caso 3 — *Split-Brain* e Sobrescrita por Workers Zumbis & Dispositivos Reconectados

- **Contexto do Problema**: Em execuções longas ou conexões móveis instáveis no `device-bridge`, um worker que sofreu pausa de rede ou um socket Android que reconectou rapidamente podia enviar respostas atrasadas referentes a uma sessão anterior, corrompendo o estado já assumido por um novo executor.
- **Causa Raiz**: Sem um marcador lógico monotônico de posse do recurso, o banco de dados não consegue distinguir uma escrita legítima atual de uma escrita atrasada de um executor destituído.
- **Solução Arquitetural Aplicada**:
  1. Introdução de **Fencing Tokens** monotonicamente crescentes associados a cada lease de execução e a cada sessão autenticada no `device-bridge`.
  2. Todas as mutações de estado de `ExecutionItem` e confirmações de comando validam atomicamente `WHERE fencing_token = $expectedToken`.
  3. Na ponte de dispositivos, comandos são enfileirados em **filas estritamente serializadas por `deviceId`**, impedindo concorrência física no mesmo aparelho.
- **Resultado Verificado**: Eliminação completa de condições de corrida em execuções concorrentes e comandos ADB/Kotlin.

### Caso 4 — *CSV Formula Injection* & Ingestão Acidental de Colunas Sensíveis

- **Contexto do Problema**: Operadores frequentemente importam e exportam planilhas CSV contendo milhares de perfis provenientes de fontes heterogêneas, abrindo margem para fórmulas maliciosas executadas no Excel/LibreOffice e para upload acidental de colunas com cookies ou tokens brutos.
- **Causa Raiz**: Parsers simplistas (`split(',')`) falham em campos RFC 4180 com quebras de linha/aspas e não aplicam governança de segurança sobre conteúdo de células ou nomes de colunas.
- **Solução Arquitetural Aplicada**:
  1. Construção de parser **RFC 4180** próprio e auditável em `packages/domain` com cobertura unitária extensa no Vitest.
  2. Neutralização automática de *CSV Formula Injection* para valores iniciados por `=`, `+`, `-`, `@`, `\t` e `\r`.
  3. Lista de descarte automático de colunas sensíveis no parsing, reportada explicitamente ao operador no preview.
  4. Fluxo obrigatório em duas etapas (`preview` linha a linha → `commit` com **revalidação completa server-side**).
- **Resultado Verificado**: Ingestão segura e auditável mesmo com arquivos malformados ou contendo payloads hostis, validada em testes Vitest e Playwright E2E.

### Caso 5 — Pressão de Memória & Lentidão em Galerias com Imagens de Alta Resolução

- **Contexto do Problema**: Usuários enviam imagens de até 20MB diretamente de dispositivos móveis ou bancos de imagem. Renderizar originais nas listagens tornava a interface lenta, e processar imagens dentro da API HTTP bloqueava o *event loop* do Node.js.
- **Causa Raiz**: Decodificação de imagem é uma carga intensiva de CPU e RAM; além disso, arquivos não validados podem conter *decompression bombs* ou metadados EXIF sensíveis.
- **Solução Arquitetural Aplicada**:
  1. Sincronização do limite de 20MB entre Nginx (`client_max_body_size 20m`) e Fastify (`@fastify/multipart`), com validação de *magic bytes*.
  2. Offloading completo para a fila `media.processing` no `apps/worker` usando **`sharp`** com `limitInputPixels`, remoção de EXIF e geração de miniaturas padronizadas **`300×300 WebP`**.
  3. Job periódico de auditoria de integridade de volumes comparando hashes SHA-256 do PostgreSQL com arquivos no disco.
- **Resultado Verificado**: API HTTP permanece responsiva sob uploads simultâneos e o carregamento visual de galerias caiu em ~90% no tráfego de rede.

### Caso 6 — Perda de Progresso Visual em Execuções Longas Durante Oscilações de Rede

- **Contexto do Problema**: Operadores acompanham execuções que duram vários minutos. Em conexões Wi-Fi instáveis ou quando o navegador suspendia abas em segundo plano, atualizações intermediárias se perdiam, exigindo `F5` manual para sincronizar a tela.
- **Causa Raiz**: Streams efêmeros puramente em memória perdem qualquer evento emitido durante a janela de desconexão do cliente.
- **Solução Arquitetural Aplicada**:
  1. Persistência ordenada de eventos de execução no PostgreSQL com identificador sequencial monotônico.
  2. Implementação completa do protocolo **SSE com `Last-Event-ID`**: ao reconectar com backoff exponencial, o cliente informa o último ID processado e recebe o **replay exato** dos eventos perdidos antes de retomar o fluxo ao vivo.
  3. Integração direta com Zustand (estado de conexão e console ao vivo) e TanStack React Query v5 (invalidação cirúrgica de cache).
- **Resultado Verificado**: Experiência ao vivo contínua e resiliente, validada em cenários E2E do Playwright.

### Caso 7 — Degradação Linear de Performance em Listagens Profundas de Perfis

- **Contexto do Problema**: Com o crescimento da base de perfis, consultas paginadas com `OFFSET` passaram a apresentar aumento progressivo de latência e inconsistências quando novos lotes sintéticos eram inseridos simultaneamente.
- **Causa Raiz**: `OFFSET N` obriga o PostgreSQL a ler e descartar `N` linhas antes de entregar a página desejada, com custo $O(N)$ e vulnerabilidade a *page drift*.
- **Solução Arquitetural Aplicada**:
  1. Migração integral das listagens de larga escala para **Keyset / Cursor Pagination** baseada no par determinístico `(createdAt, id)` codificado em cursor opaco.
  2. Criação de índices B-Tree compostos alinhados à ordenação da consulta.
- **Resultado Verificado**: Latência de listagem estável em milissegundos ($O(\log N)$) independentemente da profundidade de navegação.

### Caso 8 — Governança de Portas do Host & Prevenção de Vazamento de Segredos em Logs

- **Contexto do Problema**: Em ambientes com múltiplos serviços Docker e deploys frequentes (tanto em Windows quanto em Linux), é comum expor acidentalmente portas de banco (`5432`) ou Redis (`6379`) no host, ou logar headers `Cookie`/`Authorization` durante depuração de erros HTTP.
- **Causa Raiz**: Configurações permissivas de `ports:` no Compose e serializers padrão de erro que imprimem objetos de requisição completos.
- **Solução Arquitetural Aplicada**:
  1. Isolamento estrito de PostgreSQL e Redis na rede interna Docker, sem portas publicadas no host, e segregação de `Bull Board` e `Mailpit` no profile `tools`.
  2. Scripts **Port Guards** em PowerShell/Shell executados antes da subida para bloquear qualquer exposição proibida.
  3. Configuração de **redação automática no Pino Logger** cobrindo headers sensíveis, cookies, senhas e credenciais IMAP em todos os processos Node.js.
- **Resultado Verificado**: Superfície de rede mínima no host e logs 100% estruturados e livres de segredos, verificados por testes automatizados.

---

---

## 14. Observabilidade, Métricas & SLIs/SLOs Operacionais

Manter uma plataforma distribuída **100% em produção e sob evolução contínua** exige visibilidade clara do que acontece em cada camada — da borda Nginx até o último item processado no BullMQ ou despachado ao dispositivo Android.

### 14.1 Indicadores de Nível de Serviço (SLIs / SLOs)

| Domínio | SLI (Indicador Medido) | SLO Alvo | Mecanismo de Coleta / Verificação |
| :--- | :--- | :--- | :--- |
| **Disponibilidade HTTP/SSE** | Taxa de respostas `2xx/3xx` em rotas saudáveis excluindo `4xx` de cliente | `>= 99.9%` mensal | Probes de liveness/readiness + logs estruturados Nginx/Fastify |
| **Latência de Listagens (Cursor)** | P95 de resposta em `GET /api/profiles` paginado por cursor | `< 120 ms` | Logs Pino (`responseTime`) + índices compostos PostgreSQL 16 |
| **Atraso do Outbox Relay** | Tempo entre `COMMIT` no PostgreSQL e enfileiramento no BullMQ 5 | `< 250 ms` (P95) | Diferença `publishedAt - createdAt` na tabela `outbox_events` |
| **Integridade de Execuções** | Percentual de execuções órfãs não reconciliadas após restart | `0%` (zero órfãs) | Rotina de reconciliação automática no boot do `apps/worker` |
| **Pipeline de Mídia (`sharp`)** | P95 de geração da miniatura `300×300 WebP` após upload | `< 1.5 s` | Métricas de duração na fila `media.processing` (Bull Board) |
| **Reconexão SSE + Replay** | Taxa de eventos perdidos após reconexão de rede dentro da janela | `0 eventos` | Sequencial monotônico `Last-Event-ID` persistido no PostgreSQL |
| **Recuperabilidade de Backup** | Taxa de sucesso em validação de restauração `pg_restore -Fc` | `100%` | Rotina automatizada de backup + verificação periódica |

### 14.2 Logging Estruturado & Correlação de Ponta a Ponta

Todos os processos Node.js (`apps/api`, `apps/worker`, `apps/device-bridge`) emitem **JSON estruturado via Pino**, permitindo filtragem imediata por severidade, componente e identificadores de correlação:

| Campo de Log | Exemplo Conceitual | Propósito Operacional |
| :--- | :--- | :--- |
| `level` | `info`, `warn`, `error` | Triagem rápida de anomalias e alertas |
| `service` | `api`, `worker`, `device-bridge` | Identificação imediata do runtime emissor |
| `requestId` | `req_01J...` | Correlação de toda a árvore de chamadas iniciada por uma requisição HTTP |
| `executionId` | `exec_01J...` | Rastreamento completo do ciclo de vida de um lote assíncrono |
| `fencingToken` | `42` | Auditoria de posse de lease e diagnóstico de rejeições *split-brain* |
| `deviceId` | `dev_01J...` | Correlação de eventos WebSocket/ADB por aparelho físico |
| `durationMs` | `38.4` | Monitoramento de latência de rotas, queries, `sharp` e handshakes `ImapFlow` |
| *Campos Sensíveis* | `[REDACTED]` | Cookies, `Authorization`, senhas, credenciais IMAP e tokens redigidos automaticamente |

### 14.3 Ferramentas de Diagnóstico (Profile `tools`)

Para investigações profundas sem poluir o ambiente produtivo padrão, o Docker Compose disponibiliza o profile dedicado **`tools`**:

- **Bull Board**: painel visual conectado ao Redis para inspecionar filas BullMQ (`waiting`, `active`, `delayed`, `completed`, `failed`), visualizar stack traces de falhas transitórias e acionar reprocessamento controlado quando necessário.
- **Mailpit**: servidor SMTP/IMAP local isolado usado para testar e depurar todo o pipeline `ImapFlow` + `mailparser` (incluindo anexos, codificações MIME e cenários de erro) sem depender de contas externas.

---

## 15. Arquitetura de Frontend (`apps/web`) & UX Operacional

A interface web do **Insta Vortex** foi construída como uma **ferramenta operacional de alta densidade**, projetada para operadores que gerenciam milhares de perfis e acompanham múltiplos lotes simultâneos durante horas de trabalho contínuo.

### 15.1 Separação Limpa de Estado no React 18

| Tipo de Estado | Ferramenta Adotada | Responsabilidade Exata |
| :--- | :--- | :--- |
| **Server State (Cache & Sincronização)** | **TanStack React Query v5** | Listagens paginadas por cursor, detalhes de perfis, agregações dos 4 gráficos SVG, status de contas IMAP, invalidação orientada a eventos SSE |
| **Realtime & UI Global State** | **Zustand** | Estado da conexão SSE (`CONNECTING`/`OPEN`/`RECONNECTING`), último `Last-Event-ID`, buffer circular de console ao vivo, estado de sidebar e notificações |
| **Form State & Validação** | **React Hook Form + Zod** | Formulários complexos (criação de perfis, templates de biografia, configuração IMAP, parâmetros de geradores sintéticos) reutilizando schemas de `packages/contracts` |
| **Routing & Navegação** | **React Router v6** | Rotas protegidas por sessão ativa, deep-linking de filtros e preservação de contexto entre telas |

### 15.2 Engenharia dos 4 Gráficos SVG Nativos

Em vez de adicionar +200KB de bibliotecas genéricas de gráficos, o módulo analítico implementa componentes SVG puros em TypeScript + React 18 + Tailwind CSS 3:

1. **Gráfico de Barras (Perfis por Status)**: escala dinâmica com cálculo automático de *ticks*, transição suave via CSS e *tooltip* posicionado dinamicamente sem overflow de viewport.
2. **Gráfico de Rosca / Donut (Saúde das Execuções)**: arcos calculados com `stroke-dasharray` e `stroke-dashoffset` precisos, legenda interativa e totalizador central reativo.
3. **Gráfico de Área Temporal (Throughput)**: curva suave com preenchimento gradiente SVG (`<linearGradient>`), grid horizontal discreto e destaque de ponto sob hover/foco.
4. **Gráfico Comparativo de Saúde (Mídia & IMAP)**: barras de proporção com indicadores semânticos de integridade (`OK`, `DEGRADED`, `MISSING`), atualizados automaticamente quando jobs do `apps/worker` concluem.

### 15.3 Resiliência & Segurança na Experiência do Operador

- **Zero Tokens em `localStorage` ou `sessionStorage`**: toda autenticação flui exclusivamente via cookie `HttpOnly` + `SameSite=Lax`, com detecção global de `401 Unauthorized` redirecionando graciosamente para a tela de login e encerrando imediatamente o canal SSE.
- **Revelação Controlada de Senhas Sintéticas**: campos sensíveis nas tabelas de lotes sintéticos permanecem mascarados por padrão (`••••••••••••`), exigindo clique explícito por registro e re-mascarando automaticamente após intervalo curto.
- **Feedback Instantâneo em Importações Massivas**: o fluxo CSV/JSON exibe tabela interativa de preview destacando linha a linha erros de validação, registros duplicados e colunas sensíveis descartadas antes que o operador confirme o commit.

---

## 16. Companion Android (`mobile-proxy-app` / Kotlin) & Integração ADB

Para fechar o ciclo entre a orquestração em nuvem/servidor e a execução em aparelhos físicos Android, o ecossistema inclui o aplicativo companion **`mobile-proxy-app`**, desenvolvido em **Kotlin**, operando em conjunto com o **`apps/device-bridge`**.

### Responsabilidades do Ecossistema Móvel

- **Pareamento Seguro por Token**: o dispositivo armazena de forma protegida o endpoint do `device-bridge` e o token exclusivo provisionado na plataforma, realizando handshake autenticado ao conectar.
- **Manutenção de Sessão Resiliente**: serviço em primeiro plano (*foreground service*) com política de reconexão exponencial que preserva estabilidade mesmo sob alternância entre redes Wi-Fi e dados móveis.
- **Heartbeats com Telemetria Real**: envia periodicamente estado de bateria, conectividade de rede e prontidão ADB/serviço local para o painel do Insta Vortex.
- **Execução Determinística & Fencing**: cada comando recebido carrega `commandId`, `fencingToken` e `timeoutMs`, garantindo que ações expiradas ou oriundas de sessões antigas sejam descartadas no próprio aparelho antes de qualquer efeito colateral.
- **Integração ADB Coordenada**: quando operado em estações com dispositivos conectados via USB/ADB, o `device-bridge` coordena o despacho serializado por `deviceId` evitando colisões de sessão ADB entre processos concorrentes.

---

---

## 17. Histórico Detalhado de Evolução Contínua (`v1.0.0` → `v3.2.0`)

O **Insta Vortex** está **100% concluído, entregue e operando em produção**, mantendo um **ciclo contínuo de manutenção evolutiva** focado em ganhos de throughput, observabilidade, resiliência distribuída e refinamento da experiência operacional.

### `v1.0.0` — Fundação do Monorepo, Autenticação Segura & Core de Perfis
- Estruturação do monorepo **`pnpm` com 7 workspaces** (`apps/web`, `apps/api`, `apps/worker`, `apps/device-bridge`, `packages/domain`, `packages/database`, `packages/contracts`).
- Configuração do runtime **Node.js 22 LTS + Fastify 4 + TypeScript 5.7 + Prisma ORM 6 + PostgreSQL 16.6 Alpine**.
- Implementação da autenticação com **`argon2id`**, fluxo de setup protegido por **`crypto.timingSafeEqual`** e sessões stateful via cookie **`HttpOnly` + `SameSite=Lax`** com hash **SHA-256** no banco, expiração rígida de **8 horas** e **revogação instantânea**.
- Entrega do módulo de **Gestão de Perfis em Larga Escala** com CRUD completo, tags, busca combinada, arquivamento (*soft-archive*) e **paginação por cursor (*Keyset Pagination*)** apoiada por índices compostos.
- Configuração inicial do logger **Pino** com redação automática de headers e credenciais.

### `v1.4.0` — Importação Inteligente CSV/JSON & Geradores Sintéticos em Massa
- Implementação do **parser CSV/JSON RFC 4180** puro em `packages/domain`, com cobertura unitária extensiva no Vitest.
- Adição de defesa bidirecional contra ***CSV Formula Injection*** (neutralização de células iniciadas por `=`, `+`, `-`, `@`, `\t`, `\r`) na importação e na exportação CSV segura.
- Implementação do **descarte automático de colunas sensíveis** no parsing com relatório transparente ao operador.
- Construção do fluxo em duas etapas (`Preview linha a linha` → `Commit` com **revalidação server-side obrigatória**).
- Entrega do módulo de **Geradores Sintéticos em Massa** capaz de gerar centenas/milhares de perfis sem colisões internas, com **senhas mascaradas por padrão** e revelação explícita controlada.

### `v1.8.0` — Pipeline Real de Mídia (`sharp`) & Templates de Biografias
- Construção do pipeline assíncrono de mídia no `apps/worker` com **`sharp`**: geração automática de **miniaturas `300×300 WebP`**, remoção de metadados EXIF, validação de *magic bytes* e limite `limitInputPixels`.
- Sincronização do teto de **upload multipart de 20MB** entre Nginx (`client_max_body_size 20m`) e Fastify (`@fastify/multipart`).
- Criação da rotina periódica de **verificação de integridade de volumes** comparando hashes SHA-256 no PostgreSQL contra arquivos físicos em disco.
- Entrega do módulo de **Templates de Biografias** com motor de variáveis em `packages/domain`, validação sintática e **prévia em tempo real** no `apps/web`.

### `v2.0.0` — Orquestrador Distribuído (Transactional Outbox + BullMQ 5 + SSE Replay)
- Implementação do **Transactional Outbox Pattern** gravando execuções, itens e eventos de despacho na mesma transação ACID do PostgreSQL 16.
- Integração completa com **Redis + BullMQ 5** utilizando `jobId` determinístico (idempotência) e **Fencing Tokens** para leases distribuídos.
- Adição de controles cooperativos de ciclo de vida: **pausa**, **retomada** e **cancelamento gracioso** de lotes longos.
- Construção do canal **Server-Sent Events (SSE)** autenticado com **reconexão inteligente (backoff exponencial)** e **replay ordenado de histórico via `Last-Event-ID`**.
- Implementação da **reconciliação automática no boot do `apps/worker`** para recuperar execuções interrompidas ou leases vencidos sem intervenção manual.

### `v2.4.0` — Painel Analítico SVG Nativo & Monitoramento IMAP Criptografado
- Desenvolvimento dos **4 gráficos SVG nativos de alta performance** (barras, rosca/donut, área temporal e saúde de mídia/IMAP) em React 18 + Tailwind CSS 3, sem bloat de bibliotecas de charting e alimentados por agregações reais do PostgreSQL 16.
- Centralização do cofre criptográfico **AES-256-GCM** em `packages/domain` com IV único de 96 bits, AuthTag de 128 bits e envelope versionado.
- Entrega do módulo de **Monitoramento IMAP & Conexões de Rede** com **`ImapFlow` + `mailparser`** executando testes reais TCP/TLS/IMAP e parsing MIME seguro sobre credenciais cifradas em repouso.

### `v2.8.0` — Ponte de Dispositivos (`device-bridge` WebSocket/ADB) & Companion Kotlin
- Criação do workspace **`apps/device-bridge`** com servidor WebSocket (`ws`) autenticado por token exclusivo por aparelho.
- Implementação de **despacho serializado por `deviceId`** garantindo exclusão mútua física por dispositivo e proteção contra *split-brain* via **Fencing Tokens**.
- Integração com o companion Android **`mobile-proxy-app` (Kotlin)** e fluxos coordenados via **ADB**, com heartbeats periódicos e telemetria de conectividade em tempo real na interface web.

### `v3.0.0` — Entrega 100% em Produção, Stack Docker Completa & Suíte QA
- Consolidação das **69+ rotas REST + 1 rota WebSocket + SSE** sob contratos estritos Zod em `packages/contracts`.
- Finalização da stack **Docker Compose multi-serviço**: `web` (Nginx com **resolver DNS do Docker `127.0.0.11`**), `api`, `worker`, `device-bridge`, `migrate`, `postgres:16.6-alpine`, `redis`, **`backup` (`pg_dump -Fc` + rotação + `pg_restore` validado)** e profile **`tools`** (`Bull Board` + `Mailpit`).
- Implantação dos **Port Guards** (PowerShell/Shell) bloqueando exposição de portas proibidas no host.
- Consolidação da cobertura de qualidade com **88+ testes Vitest** (`packages/domain` e `apps/api`) e **18 cenários Playwright E2E** cobrindo todas as jornadas críticas de ponta a ponta.

### `v3.1.0` — Ciclo Evolutivo: Otimização de Throughput & Retenção Automatizada
- Otimização do Outbox Relay com índices parciais (`WHERE published_at IS NULL`) e `FOR UPDATE SKIP LOCKED`, reduzindo latência P95 de despacho sob alta concorrência.
- Refinamento dos **jobs automáticos de retenção** no `apps/worker` para expurgo programado de sessões expiradas/revogadas, eventos SSE antigos e arquivos temporários órfãos.
- Ampliação dos caminhos de redação automática no Pino para cobrir exceções aninhadas de drivers de rede e IMAP.

### `v3.2.0` — Ciclo Evolutivo Atual: Resiliência Avançada & Observabilidade Refinada
- Aprimoramento do cliente SSE no `apps/web` (Zustand + TanStack React Query v5) com *jitter* na reconexão exponencial e invalidação cirúrgica de cache nos 4 gráficos SVG.
- Classificação ainda mais granular de erros TCP/TLS/IMAP no `ImapFlow` com diagnóstico de latência em milissegundos no painel.
- Hardening contínuo dos Dockerfiles multi-stage e validação periódica automatizada do procedimento de `pg_restore` em banco efêmero.

---

---

## 18. Roadmap Ativo de Manutenção Evolutiva

Por estar **100% entregue e em produção**, o **Insta Vortex** opera sob um modelo maduro de **manutenção evolutiva contínua**, no qual melhorias de throughput, observabilidade, resiliência e ergonomia operacional são incorporadas de forma incremental sem interromper a operação.

```mermaid
flowchart LR
    subgraph Now["Ciclo Atual (v3.2.x — Em Produção)"]
        N1["Otimização Contínua de Throughput BullMQ"]
        N2["Refinamento de Reconexão SSE & Cache"]
        N3["Auditoria Contínua de Volumes & pg_restore"]
    end

    subgraph Next["Próxima Onda (v3.3 — Curto Prazo)"]
        M1["Métricas Exportáveis (OpenTelemetry / Prometheus)"]
        M2["Templates de Biografia com Variantes A/B"]
        M3["Painel Avançado de Latência por Dispositivo"]
    end

    subgraph Future["Evolução Arquitetural (v4.0 — Médio/Longo Prazo)"]
        F1["Sharding Multi-Node do device-bridge (Redis Pub/Sub)"]
        F2["Read Replicas PostgreSQL para Telemetria"]
        F3["Rotação Automatizada de Chaves AES-256-GCM (v2)"]
    end

    Now --> Next --> Future
```

### Trilhas de Evolução Contínua

#### Trilha 1 — Throughput & Eficiência de Filas
- Ajuste dinâmico de concorrência por fila no **BullMQ 5** (`executions.items`, `media.processing`, `imap.monitoring`) baseado na pressão de CPU/memória do container `worker`.
- Batching inteligente de escritas de eventos de progresso no PostgreSQL 16 para reduzir IOPS em lotes superiores a 10.000 itens sem perder a granularidade do stream SSE.
- Otimização contínua do índice parcial do Transactional Outbox e políticas de `VACUUM` / retenção para manter latência estável ao longo de meses de operação ininterrupta.

#### Trilha 2 — Observabilidade & Telemetria Operacional
- Exposição opcional de métricas estruturadas compatíveis com **OpenTelemetry / Prometheus** (duração de jobs BullMQ, taxa de sucesso IMAP, latência P95 de comandos no `device-bridge`, tempo de processamento `sharp`).
- Expansão dos **4 gráficos SVG nativos** com comparativos período-a-período e exportação de relatórios analíticos agregados.
- Alertas proativos para falhas consecutivas em contas IMAP ou degradação de conectividade em aparelhos Android pareados.

#### Trilha 3 — Ponte de Dispositivos & Companion Android (`mobile-proxy-app`)
- Telemetria detalhada de RTT (tempo de ida e volta) e estabilidade de sinal por `deviceId`.
- Suporte preparado para sharding horizontal do `apps/device-bridge` utilizando roteamento consistente por `deviceId` e barramento Redis Pub/Sub.
- Evolução do companion Kotlin com diagnóstico local de prontidão ADB e políticas adaptativas de economia de bateria em background.

#### Trilha 4 — Segurança & Governança Contínua
- Automação completa do workflow de rotação de chaves do cofre **AES-256-GCM** (`v1` → `v2`) com acompanhamento de progresso via painel.
- Expansão contínua das suítes **Vitest (88+)** e **Playwright E2E (18 cenários)** a cada nova funcionalidade entregue.

---

## 19. Runbooks Operacionais & Procedimentos de Produção

Esta seção documenta os procedimentos operacionais padronizados que sustentam a estabilidade diária do **Insta Vortex** em produção (descritos de forma conceitual e sanitizada sob NDA).

### 19.1 Runbook — Subida Segura & Validação de Port Guards

**Objetivo**: Garantir que o stack Docker Compose suba de forma determinística, com migrações aplicadas e **zero portas proibidas expostas no host**.

1. **Pré-verificação de Ambiente**:
   - Confirmar presença das variáveis obrigatórias no ambiente seguro do host (`DATABASE_URL`, `REDIS_URL`, `ENCRYPTION_KEY`, `SETUP_TOKEN` quando aplicável).
   - Confirmar que o profile `tools` não está habilitado em produção.
2. **Execução dos Port Guards (PowerShell / Shell)**:
   - Executar o script de verificação de portas para validar que `5432` (PostgreSQL) e `6379` (Redis) não possuem binding externo no manifesto ativo nem conflitos no host.
   - Caso qualquer violação seja detectada, o procedimento aborta imediatamente (*fail-fast*).
3. **Ordem Determinística de Subida**:
   - `postgres:16.6-alpine` e `redis` inicializam e atingem estado `healthy`.
   - `migrate` aplica automaticamente migrações pendentes do Prisma 6 e encerra com código `0`.
   - `api`, `worker`, `device-bridge`, `web` (Nginx) e `backup` iniciam na sequência validada.
4. **Critérios de Verificação Pós-Subida**:
   - Endpoint de healthcheck da API retorna `200 OK` confirmando conectividade com PostgreSQL e Redis.
   - Logs Pino de boot do `worker` confirmam execução limpa da rotina de reconciliação inicial.
   - Acesso via Nginx entrega a SPA React 18 e estabelece stream SSE com header `X-Accel-Buffering: no`.

### 19.2 Runbook — Rotina de Backup `pg_dump -Fc` & Teste Real de `pg_restore`

**Objetivo**: Comprovar periodicamente que os backups automatizados são íntegros e restauráveis dentro do RTO esperado.

1. **Geração Automática**:
   - O container `backup` executa `pg_dump -Fc` em janela agendada, gerando dump binário comprimido no volume dedicado.
   - A rotina de rotação remove arquivos expirados conforme política de retenção, mantendo espaço em disco sob controle.
2. **Validação Estrutural & Restauração Controlada**:
   - Selecionar o arquivo `.dump` mais recente do volume de backups.
   - Executar inspeção de catálogo (`pg_restore --list`) para verificar integridade do arquivo binário.
   - Restaurar o dump em uma instância PostgreSQL efêmera isolada utilizando `pg_restore`.
3. **Checklist de Verificação Pós-Restore**:
   - Confirmar integridade das tabelas críticas (`profiles`, `executions`, `imap_accounts`, `media_assets`, `bio_templates`).
   - Confirmar que todas as credenciais IMAP permanecem no formato cifrado versionado **AES-256-GCM** (nenhum dado em texto claro).
   - Confirmar que a tabela `sessions` contém exclusivamente hashes **SHA-256**.
   - Descartar a instância efêmera de validação após registrar o resultado da auditoria.

### 19.3 Runbook — Diagnóstico Sob Demanda com Profile `tools` (Bull Board & Mailpit)

**Objetivo**: Investigar gargalos de fila ou testar cenários complexos de e-mail/IMAP sem impactar a segurança da borda produtiva.

1. **Ativação Controlada**:
   - Subir o profile `tools` apenas em ambiente de homologação ou, se necessário em diagnóstico pontual, com acesso estritamente restrito via túnel seguro (`localhost`).
2. **Inspeção de Filas no Bull Board**:
   - Filtrar filas por estado (`waiting`, `active`, `delayed`, `failed`).
   - Inspecionar o motivo de falhas transitórias (ex.: timeout de provedor IMAP externo ou desconexão de dispositivo) correlacionando `executionId` e `fencingToken` com os logs estruturados Pino.
   - Acionar reprocessamento seletivo apenas após confirmar que a causa raiz foi mitigada.
3. **Validação de Fluxos IMAP no Mailpit**:
   - Enviar mensagens de teste com anexos, caracteres especiais UTF-8 e headers MIME complexos para o Mailpit local.
   - Executar o teste de conectividade e parsing do `ImapFlow` + `mailparser` contra o sandbox e validar o relatório estruturado retornado pela API.
4. **Encerramento**:
   - Derrubar os containers do profile `tools` imediatamente após a conclusão da investigação.

### 19.4 Runbook — Reconciliação de Execuções & Diagnóstico de *Fencing Tokens*

**Objetivo**: Entender e validar o comportamento do orquestrador após reinicializações inesperadas ou quedas de rede.

1. **Comportamento Automático no Boot**:
   - Ao reiniciar o container `worker`, o *Boot Reconciler* identifica qualquer execução em `RUNNING` cujo lease expirou.
   - O `fencing_token` é incrementado atomicamente no PostgreSQL 16, itens presos em `PROCESSING` são movidos para `RETRY_SCHEDULED` e reenfileirados no BullMQ 5 com `jobId` idempotente.
2. **Verificação nos Logs Pino**:
   - Buscar pelo evento `execution.recovered` correlacionado ao `executionId`.
   - Caso um worker antigo ou dispositivo reconectado envie uma escrita atrasada, confirmar nos logs a rejeição esperada `STALE_FENCING_TOKEN` — evidência de que a proteção contra *split-brain* atuou corretamente.
3. **Verificação na Interface Web**:
   - Confirmar que o stream SSE entregou o evento de recuperação ao operador (ou via replay `Last-Event-ID` após reconexão) e que a barra de progresso continuou sem duplicar itens já `SUCCEEDED`.

---

## 20. Matriz de Competências de Engenharia Demonstradas

Esta matriz consolida as competências práticas de **Senior Full-Stack & Distributed Systems Engineering** aplicadas e comprovadas em produção no **Insta Vortex**:

| Área de Competência | Evidência Concreta no Projeto |
| :--- | :--- |
| **Arquitetura de Sistemas Distribuídos** | Monorepo `pnpm` (7 workspaces), Transactional Outbox Pattern, BullMQ 5 com jobs idempotentes, *Fencing Tokens*, reconciliação automática no boot e despacho serializado por dispositivo |
| **Backend & API Engineering** | Node.js 22 LTS, Fastify 4, TypeScript 5.7, **69+ rotas REST + 1 WebSocket + SSE**, contratos Zod compartilhados, paginação por cursor $O(\log N)$ e logs estruturados Pino |
| **Frontend Engineering & Data Viz** | React 18, Vite 6, Tailwind CSS 3, TanStack React Query v5, Zustand, React Hook Form + Zod, **4 gráficos SVG nativos** sem bloat e cliente SSE com reconexão + replay |
| **Banco de Dados & Modelagem** | PostgreSQL 16.6 Alpine, Prisma ORM 6, transações ACID, índices compostos e parciais, `FOR UPDATE SKIP LOCKED`, agregações analíticas diretas e backups `pg_dump -Fc`/`pg_restore` |
| **Segurança & Criptografia Aplicada** | `argon2id`, `timingSafeEqual`, cookies `HttpOnly` + `SameSite=Lax` + SHA-256 + TTL 8h + revogação instantânea, cofre **AES-256-GCM**, redação Pino, defesa contra *CSV Formula Injection* e Port Guards |
| **Processamento de Mídia & Protocolos** | Pipeline real com **`sharp`** (20MB → `300×300 WebP`, strip EXIF, auditoria de volumes), **`ImapFlow` + `mailparser`** sobre TLS, WebSocket (`ws`) + ADB |
| **Mobile Companion & Integração** | Integração estruturada com aplicativo companion Android em **Kotlin** (`mobile-proxy-app`) via WebSocket autenticado |
| **DevOps, Infraestrutura & QA** | Docker Compose multi-serviço, Nginx com Docker DNS Resolver (`127.0.0.11`), **88+ testes Vitest**, **18 cenários Playwright E2E**, Bull Board, Mailpit e automação Shell/PowerShell |

---

---

## 21. Especificação de Contratos, Envelopes & Convenções de API

Todas as **69+ rotas REST**, o canal **Server-Sent Events (SSE)** e o gateway **WebSocket (`device-bridge`)** compartilham uma linguagem de contratos rigorosa centralizada em **`packages/contracts`** (Zod + TypeScript 5.7). Isso elimina divergências silenciosas entre frontend, backend, worker e ponte de dispositivos.

### 21.1 Convenções de Envelope HTTP

#### Resposta de Recurso Único
```json
{
  "data": {
    "id": "0196a1b2-...",
    "status": "ACTIVE",
    "createdAt": "2026-05-12T14:00:00.000Z"
  },
  "meta": {
    "requestId": "req_01J..."
  }
}
```

#### Resposta de Listagem com Paginação por Cursor (*Keyset Pagination*)
```json
{
  "data": [
    {
      "id": "0196a1b2-...",
      "handle": "profile_sample_01",
      "status": "ACTIVE",
      "tags": ["lote-a", "verificado"],
      "createdAt": "2026-05-12T14:00:00.000Z"
    }
  ],
  "pageInfo": {
    "nextCursor": "eyJjcmVhdGVkQXQiOiIyMDI2LTA1LTEyVDE0OjAwOjAwLjAwMFoiLCJpZCI6IjAxOTZhMWIyLS4uLiJ9",
    "hasNextPage": true,
    "limit": 50
  },
  "meta": {
    "requestId": "req_01J..."
  }
}
```

#### Resposta de Erro Padronizada
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Os dados enviados não atendem ao contrato esperado.",
    "details": [
      {
        "path": "batchSize",
        "message": "Deve estar dentro do limite permitido para geração em lote."
      }
    ],
    "requestId": "req_01J..."
  }
}
```

### 21.2 Catálogo de Códigos de Erro de Domínio

| Código de Erro | HTTP Status | Significado Operacional | Comportamento no `apps/web` |
| :--- | :---: | :--- | :--- |
| `UNAUTHORIZED` | `401` | Sessão ausente, expirada (TTL 8h) ou revogada | Encerra SSE, limpa cache autenticado e redireciona para login |
| `FORBIDDEN` | `403` | Ação não permitida no estado atual (ex.: setup já concluído) | Exibe alerta contextual sem expor detalhes internos |
| `VALIDATION_ERROR` | `400` | Falha de validação Zod (`packages/contracts`) | Mapeia erros diretamente para os campos do React Hook Form |
| `INVALID_CURSOR` | `400` | Cursor Base64URL malformado ou adulterado | Reinicia listagem para a primeira página com notificação segura |
| `NOT_FOUND` | `404` | Entidade não encontrada ou já removida | Exibe *empty state* com ação de retorno |
| `CONFLICT` | `409` | Violação de unicidade (ex.: handle duplicado) | Destaca conflito sem perder preenchimento do formulário |
| `STALE_FENCING_TOKEN` | `409` | Tentativa de escrita de executor/dispositivo destituído | Rejeitado silenciosamente na reconciliação; auditado no Pino |
| `INVALID_STATE_TRANSITION` | `409` | Transição inválida na máquina de estados (ex.: pausar lote `COMPLETED`) | Atualiza estado via React Query e informa estado atual |
| `PAYLOAD_TOO_LARGE` | `413` | Upload excedeu o teto de 20MB (Nginx / Fastify) | Exibe limite de 20MB e orienta compressão |
| `UNSUPPORTED_MEDIA_TYPE` | `415` | *Magic bytes* incompatíveis com formatos de imagem aceitos | Bloqueia upload e exibe formatos válidos |
| `INTERNAL_ERROR` | `500` | Erro inesperado tratado globalmente | Exibe `requestId` para correlação rápida nos logs Pino |

---

## 22. Engenharia de Banco de Dados & Indexação PostgreSQL 16

O **PostgreSQL 16.6 Alpine** desempenha quatro papéis simultâneos no Insta Vortex: banco OLTP principal, motor do **Transactional Outbox**, armazenamento do histórico ordenado para **replay SSE (`Last-Event-ID`)** e motor de agregações reais para os **4 gráficos SVG nativos**.

### 22.1 Decisões de Modelagem & Indexação

1. **Índices Compostos para Cursor Pagination**:
   - Todas as listagens volumosas (perfis, execuções, itens de execução, ativos de mídia) utilizam índices B-Tree compostos `(created_at DESC, id DESC)`.
   - A condição de cursor `WHERE (created_at, id) < ($cursorCreatedAt, $cursorId)` permite ao planejador do PostgreSQL executar *Index Scan* direto, mantendo latência constante $O(\log N)$ mesmo após centenas de páginas.

2. **Índice Parcial Exclusivo para o Outbox Relay**:
   - A tabela `outbox_events` recebe alta rotatividade de inserções e marcações de publicação.
   - Um índice parcial `CREATE INDEX ... ON outbox_events (id ASC) WHERE published_at IS NULL` garante que o índice contenha **apenas eventos ainda não publicados** (tipicamente 0 a dezenas de linhas), tornando a leitura com `FOR UPDATE SKIP LOCKED` virtualmente instantânea.

3. **Índice Parcial para Reconciliação de Leases no Boot**:
   - Apenas execuções em estado `RUNNING` possuem leases ativos.
   - Um índice parcial filtrado por `WHERE status = 'RUNNING'` permite ao `apps/worker` localizar execuções órfãs no startup em sub-milissegundos, sem varrer milhares de execuções históricas já `COMPLETED`.

4. **Agregações Analíticas Diretas sem Bloat**:
   - Os 4 gráficos SVG do dashboard executam queries agregadas (`COUNT`, `GROUP BY`, séries temporais com `date_trunc`) otimizadas por índices de status e timestamp.
   - Nenhum registro bruto desnecessário trafega pela rede para ser agregado no navegador.

5. **Transações Curtas e Determinísticas**:
   - Nenhuma chamada de rede externa (`ImapFlow`, WebSocket do `device-bridge`) ou operação pesada de CPU (`sharp`) ocorre dentro de transações abertas do Prisma 6.
   - Isso garante que o pool de conexões do PostgreSQL nunca seja bloqueado por lentidão de terceiros.

---

## 23. Catálogo de Qualidade — 88+ Testes Vitest & 18 Cenários Playwright E2E

A confiabilidade de uma plataforma entregue em produção e mantida em evolução contínua depende de provas automatizadas reais. Abaixo está o mapeamento completo da cobertura implementada no **Insta Vortex**.

### 23.1 Suítes Unitárias & de Integração (`88+ testes` — Vitest)

| Grupo de Testes | Workspace | Foco Técnico Validado |
| :--- | :---: | :--- |
| **Cofre Criptográfico AES-256-GCM** | `packages/domain` | Round-trip de cifragem/decifragem, unicidade de IV (96 bits), formato versionado `v1`, rejeição em adulteração de ciphertext, IV ou `AuthTag` (128 bits) |
| **Parser CSV/JSON RFC 4180** | `packages/domain` | Campos entre aspas, escapes `""`, quebras de linha embutidas, BOM UTF-8, delimitadores `,`/`;`, detecção de linhas malformadas com número exato da linha |
| **Anti CSV Formula Injection & Colunas Sensíveis** | `packages/domain` | Neutralização de células iniciadas por `=`, `+`, `-`, `@`, `\t`, `\r`; descarte automático de cabeçalhos proibidos (`cookie`, `session_token`, etc.) |
| **Geradores Sintéticos em Massa** | `packages/domain` | Geração de centenas/milhares de registros sem colisões internas de handle/e-mail, respeito a padrões e limites máximos de lote |
| **Motor de Templates de Biografia** | `packages/domain` | Extração e validação de variáveis `{{...}}`, detecção de variáveis não resolvidas, renderização determinística e contador de caracteres |
| **Paginação por Cursor** | `packages/domain` | Codificação/decodificação Base64URL segura, rejeição de cursores adulterados ou truncados |
| **Autenticação, Setup & Sessões** | `apps/api` | Hashing `argon2id`, comparação `timingSafeEqual` no setup, cookies `HttpOnly` + `SameSite=Lax`, hash SHA-256 no banco, TTL 8h e revogação instantânea |
| **Contratos REST, Outbox & Fencing** | `apps/api` | Validação Zod de rotas críticas, gravação transacional no Outbox, transições válidas/inválidas de estado, rejeição `STALE_FENCING_TOKEN` |
| **Redação Automática Pino** | `apps/api` | Garantia de substituição por `[REDACTED]` para cookies, `Authorization`, senhas, credenciais IMAP e tokens de dispositivos |

### 23.2 Catálogo dos 18 Cenários E2E Automatizados (Playwright)

Executados em navegador real contra o stack containerizado completo (incluindo proxy reverso Nginx, Fastify API, Worker BullMQ, PostgreSQL 16 e Redis):

| # | Cenário E2E (Playwright) | Fluxo Validado de Ponta a Ponta |
| :-: | :--- | :--- |
| 1 | **Setup Inicial Seguro** | Provisionamento do primeiro administrador com validação do token de setup e bloqueio subsequente da rota |
| 2 | **Login & Persistência de Sessão** | Autenticação `argon2id`, emissão de cookie `HttpOnly` + `SameSite=Lax` e carregamento do painel autenticado |
| 3 | **Bloqueio de Rotas Protegidas** | Tentativa de acesso sem sessão redirecionando corretamente e retornando `401` na API |
| 4 | **Revogação Instantânea de Sessão** | Encerramento de sessão ativa derrubando imediatamente requisições subsequentes e desconectando SSE |
| 5 | **Logout Seguro** | Limpeza de cookie, encerramento do stream SSE e invalidação do hash SHA-256 no banco |
| 6 | **Painel Analítico (4 Gráficos SVG)** | Renderização real dos 4 gráficos SVG nativos refletindo dados reais agregados do PostgreSQL 16 |
| 7 | **CRUD Completo de Perfis** | Criação, edição, associação de tags, busca combinada e arquivamento (*soft-archive*) |
| 8 | **Paginação por Cursor** | Navegação multi-página consistente sem duplicação de registros sob inserções recentes |
| 9 | **Exportação CSV Segura** | Download de CSV RFC 4180 com neutralização verificada contra *CSV Formula Injection* |
| 10 | **Geração Sintética em Massa** | Criação de lote volumoso sem colisões internas e atualização imediata da listagem |
| 11 | **Mascaramento & Revelação de Senhas** | Confirmação de senhas mascaradas por padrão e exibição controlada apenas após ação explícita |
| 12 | **Importação CSV — Preview Linha a Linha** | Upload de arquivo misto (linhas válidas, inválidas, duplicadas e colunas sensíveis descartadas) exibido corretamente no preview |
| 13 | **Importação CSV/JSON — Commit Revalidado** | Confirmação de importação persistindo apenas registros válidos após revalidação server-side |
| 14 | **Pipeline de Mídia (`sharp`)** | Upload multipart de imagem, processamento assíncrono no `worker` e exibição da miniatura `300×300 WebP` |
| 15 | **Templates de Biografias & Prévia** | Criação de template com variáveis `{{...}}`, validação sintática e renderização da prévia em tempo real |
| 16 | **Execução em Lote & SSE ao Vivo** | Disparo de execução via Transactional Outbox + BullMQ com atualização em tempo real do progresso via SSE |
| 17 | **Pausa, Retomada & Cancelamento** | Controle cooperativo de ciclo de vida de uma execução em andamento preservando itens já concluídos |
| 18 | **Reconexão SSE & Replay (`Last-Event-ID`)** | Simulação de interrupção de rede com recuperação automática dos eventos perdidos sem recarregar a página |

---

---

## 24. FAQ Técnico para Recrutadores, Tech Leads & Arquitetos

Abaixo estão respostas objetivas às perguntas mais frequentes feitas em entrevistas técnicas e revisões arquiteturais sobre as decisões adotadas no **Insta Vortex**.

### 1. Por que escolher **Fastify 4** em vez de Express ou NestJS?
- **Performance & Baixo Overhead**: Fastify oferece serialização JSON otimizada e menor latência P95 sob cargas simultâneas de REST + SSE.
- **Encapsulamento de Plugins**: permite isolar escopos de autenticação, multipart (20MB) e rotas de cada um dos 9 módulos sem acoplamento implícito.
- **Pino Nativo**: integração direta com redação automática de segredos em nível de serialização, essencial para a postura de segurança do projeto.
- **Simplicidade Tipada**: combinado com `packages/contracts` (Zod) e TypeScript 5.7, entrega rigor de contratos equivalente a frameworks mais pesados com muito menos *boilerplate* e menor tempo de cold start.

### 2. Por que implementar o **Transactional Outbox Pattern** em vez de chamar `queue.add()` diretamente na rota?
- Chamar `prisma.execution.create()` seguido de `bullQueue.add()` cria uma janela de falha (*dual-write*): se o processo reiniciar ou o Redis oscilar entre os dois comandos, o banco registra uma execução que **nunca será processada**.
- Com o **Transactional Outbox**, a execução, seus itens e o evento `outbox_events` são confirmados na **mesma transação ACID** do PostgreSQL 16.
- O Outbox Relay lê pendentes com `FOR UPDATE SKIP LOCKED` e publica jobs com `jobId` determinístico no BullMQ 5 — garantindo entrega *at-least-once* com processamento idempotente.

### 3. Como os **Fencing Tokens** evitam corrupção de dados em workers e no `device-bridge`?
- Em sistemas distribuídos, timeouts não garantem que o executor antigo parou de rodar — ele pode apenas ter sofrido uma pausa longa de GC ou perda breve de rede.
- Sempre que um novo lease é adquirido (seja por um worker no boot ou por uma nova conexão WebSocket de um aparelho Android), um **fencing token** inteiro é incrementado monotonicamente.
- Toda escrita crítica no PostgreSQL exige `WHERE fencing_token = $expectedToken`, e todo frame `CMD_RESULT` no `device-bridge` valida `incomingToken === currentSessionToken`. Respostas atrasadas de executores destituídos são descartadas matematicamente.

### 4. Por que usar **Server-Sent Events (SSE)** com `Last-Event-ID` em vez de WebSockets para o dashboard?
- O fluxo de telemetria e progresso de execuções do servidor para o navegador é **inerentemente unidirecional** (comandos como `pause`/`resume`/`cancel` são mutações REST idempotentes).
- SSE opera sobre HTTP padrão, aproveita nativamente cookies **`HttpOnly` + `SameSite=Lax`** através do Nginx (`proxy_buffering off`), possui reconexão nativa e suporta o cabeçalho padrão **`Last-Event-ID`** para replay ordenado de eventos perdidos a partir do PostgreSQL.
- WebSockets foram reservados exclusivamente para onde bidirecionalidade de baixa latência é indispensável: a ponte **`device-bridge`** com dispositivos Android/ADB.

### 5. Por que construir **4 Gráficos SVG Nativos** em vez de usar Chart.js, Recharts ou ECharts?
- Bibliotecas genéricas de charting adicionam centenas de kilobytes ao bundle, frequentemente causam re-renders custosos sob atualizações SSE frequentes e criam atrito com estilização Tailwind CSS 3.
- Com SVG nativo em React 18, obtivemos bundle mínimo no Vite 6, renderização suave a 60fps, acessibilidade direta (`aria-label`, navegação por teclado) e integração imediata com os dados já agregados no PostgreSQL 16.

### 6. Por que adotar **Sessões Opacas (`HttpOnly` + `SHA-256`)** em vez de JWT em `localStorage`?
- Tokens em `localStorage` são legíveis por qualquer script em caso de XSS; cookies `HttpOnly` são inacessíveis ao JavaScript.
- A revogação instantânea (requisito crítico de segurança operacional) é trivial com sessões stateful: marcar `revokedAt` no PostgreSQL bloqueia imediatamente requisições REST e derruba streams SSE ativos.
- Persistir apenas o hash **SHA-256** do token no banco garante que mesmo um acesso indevido à tabela `sessions` não permita forjar cookies válidos.

### 7. Por que centralizar a criptografia **AES-256-GCM** em `packages/domain`?
- Credenciais IMAP e de rede são cifradas por `apps/api` e decifradas por `apps/worker`.
- Centralizar a lógica em `packages/domain` garante consistência absoluta de algoritmo, tamanho de IV (96 bits via CSPRNG), verificação de `AuthTag` (128 bits) e formato versionado (`v1`), além de permitir testes unitários exaustivos no Vitest sem subir containers.

### 8. Por que criar um parser **CSV RFC 4180** próprio com neutralização de *CSV Formula Injection*?
- Splits simples quebram em campos com aspas, vírgulas internas ou quebras de linha embutidas.
- Mais importante: planilhas importadas e exportadas por operadores são um vetor clássico de **CSV Formula Injection** (`=`, `+`, `-`, `@`, `\t`, `\r`) e de vazamento acidental de colunas sensíveis (cookies/tokens).
- Ter um parser auditável em `packages/domain` permite combinar conformidade RFC 4180, descarte automático de colunas proibidas, preview linha a linha e **revalidação obrigatória server-side no commit**.

### 9. Por que separar **`apps/device-bridge`** da **`apps/api`**?
- Conexões WebSocket persistentes com dispositivos físicos Android (`mobile-proxy-app` em Kotlin) e filas serializadas por `deviceId`/ADB possuem ciclo de vida, perfil de memória e estratégia de escala distintos de uma API REST.
- Separar `device-bridge` em workspace e container dedicados permite reiniciar ou evoluir a API REST sem derrubar os sockets ativos dos dispositivos móveis (e vice-versa).

### 10. Como o **Nginx** evita erros `502 Bad Gateway` quando `api` ou `device-bridge` reiniciam no Docker?
- Configurando explicitamente o resolver DNS embutido do Docker (`resolver 127.0.0.11 valid=10s ipv6=off;`) com upstreams resolvidos via variáveis, obrigando o Nginx a atualizar o IP interno do container automaticamente sem exigir restart manual do proxy.

### 11. Como o projeto garante que os backups do PostgreSQL realmente funcionam?
- O serviço `backup` no Docker Compose gera dumps binários compactados via **`pg_dump -Fc`** com rotação automática.
- Além da geração, o processo operacional inclui **validação real via `pg_restore`** em instância isolada, confirmando integridade estrutural, contagem de registros e preservação do formato cifrado AES-256-GCM.

### 12. Qual a estratégia de testes adotada para sustentar evolução contínua em produção?
- Combinação equilibrada de **88+ testes Vitest** (testes unitários ultrarrápidos em `packages/domain` e testes de integração HTTP/segurança em `apps/api`) com **18 cenários Playwright E2E** executados em navegador real contra o stack containerizado completo — validando login, revogação de sessão, geração sintética, importação CSV/JSON e SSE ao vivo.

---

---

## 25. Especificação Detalhada dos Fluxos Operacionais de Ponta a Ponta

Para ilustrar como os **7 workspaces** colaboram em harmonia sob cargas reais de produção, esta seção apresenta a anatomia completa de quatro jornadas operacionais representativas da plataforma **Insta Vortex**.

### 25.1 Jornada A — Importação em Massa de 5.000 Perfis via CSV com Auditoria de Segurança

#### Passo 1 — Seleção e Upload (`apps/web`)
- O operador arrasta um arquivo `.csv` na interface React 18 construída com Tailwind CSS 3 e React Hook Form.
- O cliente valida preliminarmente extensão, tamanho máximo permitido e opções de delimitador antes de disparar o `POST /api/imports/preview`.

#### Passo 2 — Parsing RFC 4180 & Higienização (`apps/api` + `packages/domain`)
- O endpoint autenticado via cookie `HttpOnly` (hash SHA-256 validado no PostgreSQL) encaminha o conteúdo para o parser **RFC 4180** de `packages/domain`.
- O parser processa o arquivo em passagem única ($O(C)$), preservando campos entre aspas com vírgulas ou quebras de linha embutidas e removendo eventual BOM UTF-8.
- Cabeçalhos identificados na lista de bloqueio de colunas sensíveis (como `cookie`, `session_token`, `access_token`, `private_key`) são **descartados automaticamente**, e seus nomes são registrados em `strippedColumns`.
- Células iniciadas por caracteres de fórmula (`=`, `+`, `-`, `@`, `\t`, `\r`) passam pela política anti-*CSV Formula Injection*.

#### Passo 3 — Preview Linha a Linha & Detecção de Conflitos (`apps/api` + `packages/database`)
- Cada linha é validada contra o schema Zod de `packages/contracts`.
- Os identificadores únicos extraídos são consultados em lote no PostgreSQL 16 para sinalizar duplicatas pré-existentes sem executar queries N+1.
- A resposta devolve um resumo estruturado exibido imediatamente na grade de preview do `apps/web`:
  - Total de linhas lidas.
  - Quantidade de linhas válidas prontas para commit.
  - Lista detalhada de linhas inválidas (com número da linha e mensagem por campo).
  - Lista de registros duplicados e política de resolução selecionável.
  - Aviso explícito das colunas sensíveis descartadas automaticamente.

#### Passo 4 — Commit com Revalidação Server-Side (`apps/api` + `packages/database`)
- Ao clicar em **Confirmar Importação**, o servidor **reexecuta integralmente** o parsing, a sanitização anti-injection, o descarte de colunas sensíveis e a validação Zod.
- A persistência ocorre dentro de transação controlada no PostgreSQL 16 com respeito às constraints `UNIQUE`.
- Os **4 gráficos SVG nativos** do painel analítico recebem invalidação seletiva via TanStack React Query v5 e refletem instantaneamente os novos perfis importados.

---

### 25.2 Jornada B — Upload de Mídia de Alta Resolução & Processamento `sharp`

#### Passo 1 — Envio Multipart até 20MB (`apps/web` → Nginx → `apps/api`)
- O Nginx aceita a requisição respeitando `client_max_body_size 20m` e encaminha via upstream resolvido dinamicamente pelo Docker DNS (`127.0.0.11`).
- O `@fastify/multipart` transmite o binário em stream (sem carregar 20MB no heap do V8), valida os *magic bytes* reais do formato de imagem e grava o arquivo sob nome UUID opaco no volume `media_storage`.

#### Passo 2 — Transactional Outbox & Enfileiramento (`apps/api` → PostgreSQL → `apps/worker`)
- Dentro de uma única transação ACID, a API grava o metadado da mídia com status `PENDING` e insere um evento no `outbox_events`.
- O Outbox Relay publica o job idempotente na fila `media.processing` do **BullMQ 5**.

#### Passo 3 — Transformação Real com `sharp` (`apps/worker`)
- O consumer dedicado lê o arquivo original com `limitInputPixels` ativo (proteção contra *decompression bombs*).
- Remove todos os metadados EXIF, IPTC, XMP e coordenadas GPS.
- Gera a miniatura padronizada **`300×300` em formato WebP** otimizado e calcula o hash **SHA-256** de integridade.
- Atualiza o registro no PostgreSQL para `READY` e emite o evento SSE `media.processed`.

#### Passo 4 — Atualização Instantânea & Auditoria Contínua (`apps/web` + `apps/worker`)
- O navegador recebe `media.processed` pelo stream SSE e substitui automaticamente o *skeleton loader* pela miniatura WebP sem exigir recarregamento manual.
- Periodicamente, o job `media.integrity` verifica se todos os registros ativos continuam íntegros no volume físico, removendo sobras de uploads abortados.

---

### 25.3 Jornada C — Execução em Lote com Pausa, Queda de Rede & Reconexão SSE

#### Passo 1 — Criação Atômica & Início (`apps/api` → PostgreSQL → BullMQ 5)
- O operador cria uma execução vinculando um lote de perfis, um template de biografia validado e (opcionalmente) um dispositivo Android alvo.
- PostgreSQL grava `executions` (`QUEUED`, `fencing_token = 1`), todos os `execution_items` (`PENDING`) e o evento no `outbox_events` na mesma transação.
- O Outbox Relay despacha os jobs idempotentes para o BullMQ 5; o `worker` adquire o lease e transita o lote para `RUNNING`.

#### Passo 2 — Acompanhamento ao Vivo & Oscilação de Rede (`apps/web` ↔ SSE)
- Cada item finalizado grava um `execution_event` com `seq` monotônico no PostgreSQL e transmite pelo stream SSE (`id: 4012`, `id: 4013`, ...).
- Suponha que a conexão Wi-Fi do operador caia no evento `4013` e retorne 12 segundos depois, quando o lote já está no evento `4048`.
- O cliente SSE (Zustand) reconecta com backoff exponencial enviando automaticamente **`Last-Event-ID: 4013`**.
- A API consulta `WHERE seq > 4013 ORDER BY seq ASC` no PostgreSQL, entrega em milissegundos o **replay ordenado de `4014` até `4048`** e retoma o stream ao vivo a partir de `4049` — zero eventos perdidos.

#### Passo 3 — Pausa Cooperativa, Restart de Container & Retomada
- O operador aciona **Pausar**; o lote muda para `PAUSED`, concluindo de forma limpa o item atual e interrompendo novos despachos.
- Caso o container `worker` sofra reinicialização inesperada durante uma fase `RUNNING`, o **Boot Reconciler** detecta o lease expirado, incrementa `fencing_token` (`1 → 2`), rejeita qualquer escrita tardia do executor antigo (`STALE_FENCING_TOKEN`) e retoma exatamente dos itens ainda `PENDING`.

---

### 25.4 Jornada D — Teste Real IMAP & Despacho Serializado no `device-bridge`

#### Validação Real de Caixa IMAP (`ImapFlow` + `mailparser`)
- O operador cadastra uma conta IMAP; `apps/api` cifra a senha imediatamente com **AES-256-GCM** (`packages/domain`) e persiste apenas o envelope `v1:<iv>:<tag>:<ciphertext>`.
- Ao solicitar teste de conectividade, o `apps/worker` decifra a senha em memória efêmera, abre conexão TLS real via `ImapFlow`, valida autenticação e `INBOX`, mede latência em ms, analisa mensagens via `mailparser` (quando aplicável) e fecha a sessão em `finally` descartando a credencial da memória.
- Nenhum log Pino jamais imprime a senha (`[REDACTED]`).

#### Despacho Coordenado para Aparelho Android (`device-bridge` + `mobile-proxy-app`)
- O aparelho Android executando o companion em **Kotlin** conecta em `/ws/devices` autenticando-se com seu token exclusivo e recebendo `fencingToken = T`.
- Quando duas execuções simultâneas enviam comandos para o mesmo `deviceId`, o **`apps/device-bridge`** os posiciona na **fila estritamente serializada daquele aparelho**, garantindo no máximo 1 comando `IN_FLIGHT` por vez.
- Ao concluir, o aparelho devolve `CMD_RESULT` contendo `fencingToken = T`; o bridge valida o token, libera o próximo comando da fila e reporta o resultado estruturado ao orquestrador.

---

---

## 26. Especificação dos 4 Gráficos SVG Nativos & Motor Analítico

Um diferencial visível na performance do **`apps/web`** é a implementação de todo o **Painel Analítico & Telemetria** usando **gráficos SVG nativos em React 18 + TypeScript 5.7 + Tailwind CSS 3**, sem dependência de bibliotecas pesadas de charting e alimentados diretamente por agregações reais do **PostgreSQL 16**.

### 26.1 Especificação Técnica de Cada Gráfico

#### Gráfico 1 — Distribuição de Perfis por Status (Gráfico de Barras SVG)
- **Fonte de Dados**: agregação `COUNT(*) ... GROUP BY status` diretamente no PostgreSQL 16, respeitando filtros de arquivamento (*soft-archive*).
- **Engenharia SVG**:
  - Cálculo determinístico de escala máxima arredondada (*nice ticks*) em função pura testável.
  - Barras renderizadas com `<rect>` responsivos em `viewBox` fluido, cantos suavizados e transições CSS leves.
  - Suporte completo a acessibilidade (`role="img"`, `aria-label`, `<title>` por barra e foco via teclado).
- **Sincronização**: invalidado automaticamente via TanStack React Query v5 após commits de importação CSV/JSON, criação de lotes sintéticos ou conclusão de execuções.

#### Gráfico 2 — Saúde das Execuções em Lote (Gráfico de Rosca / Donut SVG)
- **Fonte de Dados**: distribuição real de execuções e itens por estado (`COMPLETED`, `RUNNING`, `PAUSED`, `COMPLETED_WITH_ERRORS`, `FAILED`, `CANCELLED`).
- **Engenharia SVG**:
  - Cálculo geométrico exato de segmentos circulares usando circunferência $C = 2\pi r$, `stroke-dasharray` e `stroke-dashoffset` acumulados.
  - Totalizador central dinâmico exibindo taxa global de sucesso e volume total processado.
  - Tratamento elegante de *empty state* quando a instância recém-provisionada ainda não possui execuções.

#### Gráfico 3 — Throughput Temporal de Processamento (Gráfico de Área SVG)
- **Fonte de Dados**: série temporal agregada via `date_trunc` no PostgreSQL 16 sobre eventos concluídos no `apps/worker`.
- **Engenharia SVG**:
  - Construção de `<path>` contínuo para a linha de tendência e polígono fechado preenchido com `<linearGradient>` suave.
  - Linhas de grade horizontais sutis, marcadores interativos sob hover/foco e formatação localizada em PT-BR para timestamps e contadores.
  - Atualização incremental suave à medida que o stream **SSE** reporta lotes concluídos.

#### Gráfico 4 — Integridade de Mídia & Conectividade IMAP/Dispositivos (Comparativo SVG)
- **Fonte de Dados**: consolidação real de status de ativos processados pelo `sharp` (`READY`, `PENDING`, `MISSING_FILE`), saúde das contas IMAP testadas via `ImapFlow` (`HEALTHY`, `ERROR`) e aparelhos ativos no `device-bridge`.
- **Engenharia SVG**:
  - Barras horizontais proporcionais com códigos semânticos de cor, percentuais calculados com precisão e atalho direto para a tela de diagnóstico correspondente.

### 26.2 Ganhos Mensuráveis da Abordagem SVG Nativa

| Dimensão | Bibliotecas Pesadas de Charting | Gráficos SVG Nativos (Insta Vortex) |
| :--- | :--- | :--- |
| **Impacto no Bundle Vite 6** | +150KB a +400KB (minified) | **< 10KB** (código React + utilitários puros) |
| **Re-renders sob SSE ao Vivo** | Frequentemente recriam canvas/SVG inteiro | **Atualização declarativa cirúrgica** no React 18 |
| **Estilização Tailwind CSS 3** | Requer overrides complexos de temas internos | **Integração nativa** com tokens CSS e tema da plataforma |
| **Acessibilidade (a11y)** | Frequentemente limitada em `<canvas>` | **DOM SVG semântico** navegável por leitores de tela |

---

## 27. Especificação do Motor de Templates de Biografias & Geradores Sintéticos

Ambos os motores residem em **`packages/domain`** como módulos puros, determinísticos e extensivamente cobertos pela suíte **Vitest**.

### 27.1 Motor de Templates de Biografias (`packages/domain`)

O motor permite que operadores criem modelos reutilizáveis de biografias com variáveis dinâmicas, garantindo consistência editorial em larga escala sem risco de execução arbitrária de código (zero `eval`, zero template engine insegura).

- **Sintaxe de Variáveis**: placeholders declarativos no formato `{{nome_variavel}}` extraídos por analisador léxico em passagem única.
- **Validação Sintática Antecipada**:
  - Detecta chaves não fechadas (`{{cidade`), nomes inválidos de variável e placeholders vazios (`{{}}`).
  - Sinaliza em tempo real no editor (`apps/web`) variáveis presentes no texto que não possuem valor de fallback ou mapeamento no perfil.
- **Prévia em Tempo Real**:
  - A cada tecla digitada no formulário (React Hook Form + Zod), a prévia renderizada é recalculada instantaneamente junto com contador de caracteres, alertas de limite e destaque visual de variáveis substituídas.
- **Aplicação em Lote**:
  - Durante uma execução orquestrada pelo BullMQ 5, cada `ExecutionItem` resolve o template de forma determinística contra os atributos do perfil alvo, registrando o resultado auditável.

### 27.2 Geradores Sintéticos em Massa (`packages/domain`)

Projetado para provisionamento controlado de centenas ou milhares de perfis sintéticos em uma única operação:

1. **Garantia de Unicidade Interna (Zero Colisões no Lote)**:
   - Durante a geração de um lote de $N$ perfis, um conjunto indexado (`Set`) garante que nenhum handle, identificador ou endereço gerado colida com outro item do mesmo lote.
   - Antes da persistência final, o servidor valida colisões contra registros já existentes no PostgreSQL 16 (reforçado por constraints `UNIQUE`).
2. **Geração Segura de Credenciais**:
   - Senhas sintéticas são geradas utilizando fonte criptograficamente segura (`crypto.randomBytes`), atendendo a regras de complexidade e comprimento configuráveis.
3. **Mascaramento Padrão & Revelação Explícita**:
   - Na listagem de perfis e lotes do `apps/web`, todas as senhas sintéticas são exibidas mascaradas (`••••••••••••`).
   - A visualização em texto claro exige ação explícita do operador em um endpoint dedicado por registro, com registro de auditoria no Pino e re-mascaramento automático na interface.

---

## 28. Anatomia do Parser CSV/JSON RFC 4180 & Fluxo Preview → Commit

O módulo de **Importação Inteligente CSV/JSON** é uma das peças de engenharia mais críticas do Insta Vortex por lidar diretamente com arquivos produzidos externamente.

### 28.1 Regras Estritas do Parser RFC 4180 (`packages/domain`)

```mermaid
flowchart LR
    Raw["Arquivo Bruto CSV/JSON"]
    BOM["1. Remoção de BOM UTF-8 & Normalização CRLF/LF"]
    Lex["2. Máquina de Estados RFC 4180 (Aspas, Escapes, Multiline)"]
    Strip["3. Descarte Automático de Colunas Sensíveis"]
    Sanitize["4. Neutralização Anti CSV Formula Injection"]
    Zod["5. Validação por Linha (packages/contracts)"]
    Report["6. Relatório de Preview (Válidas / Inválidas / Duplicadas)"]

    Raw --> BOM --> Lex --> Strip --> Sanitize --> Zod --> Report
```

### 28.2 Tratamento de Casos Complexos Validados em Vitest

| Caso de Entrada | Comportamento do Parser RFC 4180 |
| :--- | :--- |
| **Campo com vírgula interna** (`"São Paulo, SP"`) | Preservado integralmente como uma única célula |
| **Aspas duplas escapadas** (`"Bio ""Oficial"" 2026"`) | Decodificado corretamente como `Bio "Oficial" 2026` |
| **Quebra de linha dentro de célula entre aspas** | Mantido como texto da mesma linha lógica sem quebrar o registro |
| **BOM UTF-8 (`\uFEFF`) vindo do Excel** | Removido automaticamente do primeiro cabeçalho |
| **Coluna sensível (`cookie`, `session_token`, `access_token`)** | Descartada automaticamente e listada no aviso de segurança do preview |
| **Célula iniciada por `=`, `+`, `-`, `@`, `\t`, `\r`** | Neutralizada contra *CSV Formula Injection* na ingestão e na exportação |
| **Adulteração entre Preview e Commit** | Bloqueada pela **revalidação server-side obrigatória** no endpoint `/commit` |

---

---

## 29. Topologia Detalhada de Infraestrutura Docker Compose, Redes & Healthchecks

A infraestrutura containerizada do **Insta Vortex** foi desenhada para oferecer **isolamento de rede**, **migrações determinísticas**, **recuperação automática** e **backups validados**, eliminando configurações artesanais em servidores.

### 29.1 Diagrama de Rede Interna, Volumes e Profiles Docker

```mermaid
flowchart TD
    Host["Host (Apenas Porta Controlada do Proxy Reverso)"]

    subgraph InternalNet["Rede Interna Docker (vortex_net — Isolada)"]
        Web["web (Nginx + SPA Vite 6 | DNS 127.0.0.11 | 20MB limit)"]
        API["api (Fastify 4 + Node 22)"]
        Worker["worker (BullMQ 5 + sharp + ImapFlow)"]
        Bridge["device-bridge (WebSocket/ADB)"]
        Migrate["migrate (Prisma 6 — Efêmero)"]
        PG["postgres:16.6-alpine (Sem Porta no Host)"]
        Redis["redis (Sem Porta no Host)"]
        Backup["backup (pg_dump -Fc + Rotação)"]
    end

    subgraph ToolsProfile["Profile Opcional: tools (Desativado em Produção)"]
        BullBoard["bull-board (Inspeção BullMQ)"]
        Mailpit["mailpit (Sandbox SMTP/IMAP)"]
    end

    subgraph Volumes["Volumes Persistentes"]
        VPG["pg_data"]
        VRedis["redis_data"]
        VMedia["media_storage (Originais + WebP 300x300)"]
        VBackup["pg_backups (Dumps pg_dump -Fc)"]
    end

    Host --> Web
    Web --> API
    Web --> Bridge
    API --> PG
    API --> Redis
    API --> VMedia
    Worker --> PG
    Worker --> Redis
    Worker --> VMedia
    Migrate --> PG
    Backup --> PG
    Backup --> VBackup
    PG --> VPG
    Redis --> VRedis
    BullBoard -.-> Redis
    Worker -.-> Mailpit
```

### 29.2 Especificação de Dependências & Healthchecks por Serviço

| Serviço | Healthcheck Aplicado | Dependência de Boot | Política de Restart |
| :--- | :--- | :--- | :--- |
| **`postgres:16.6-alpine`** | `pg_isready` contra banco alvo | Nenhuma (base) | `unless-stopped` |
| **`redis`** | `redis-cli ping` | Nenhuma (base) | `unless-stopped` |
| **`migrate`** | Exit code `0` (`prisma migrate deploy`) | `postgres` (`service_healthy`) | `no` (efêmero) |
| **`api`** | HTTP probe `/health` (verifica PG + Redis) | `migrate` (`service_completed_successfully`), `redis` (`service_healthy`) | `unless-stopped` |
| **`worker`** | Heartbeat de processo + boot reconciler | `migrate` (`service_completed_successfully`), `redis` (`service_healthy`) | `unless-stopped` |
| **`device-bridge`** | Probe de readiness do servidor WS | `api` / rede interna ativa | `unless-stopped` |
| **`web` (Nginx)** | HTTP probe da borda estática | `api`, `device-bridge` | `unless-stopped` |
| **`backup`** | Validação de execução `pg_dump -Fc` | `postgres` (`service_healthy`) | `unless-stopped` |
| **`bull-board` / `mailpit`** | Probes próprios sob profile `tools` | `redis` (Bull Board) | Apenas sob `--profile tools` |

### 29.3 Automação Multiplataforma (PowerShell & Shell)

Para suportar engenharia e operação tanto em **Windows (PowerShell)** quanto em **Linux (Bash/Sh)**, o diretório `infra/scripts/` mantém automações padronizadas:

1. **Port Guards**:
   - Inspecionam manifestos e portas ativas antes do `docker compose up`.
   - Bloqueiam imediatamente qualquer exposição acidental de `5432` (PostgreSQL) ou `6379` (Redis) no host.
2. **Validação de Backup & Restore (`pg_restore`)**:
   - Automatizam a criação de banco temporário, execução de `pg_restore -Fc`, conferência de integridade estrutural e limpeza do ambiente temporário.
3. **Orquestração de QA**:
   - Executam compilação TypeScript nos 7 workspaces, suíte **Vitest (88+)** e suíte **Playwright E2E (18 cenários)** de forma reproduzível.

---

## 30. Engenharia de Release & Processo de Manutenção Evolutiva Contínua

Como o **Insta Vortex** opera **100% em produção** sob **manutenção evolutiva ativa**, toda mudança — desde uma otimização de índice no PostgreSQL até um novo recurso de telemetria — passa por um pipeline disciplinado de engenharia de release:

### 30.1 Ciclo de Vida de Uma Melhoria Evolutiva

```mermaid
flowchart LR
    S1["1. Contrato & Domínio (packages/contracts + packages/domain)"]
    S2["2. Testes Unitários & API (88+ Vitest)"]
    S3["3. UI & Worker (apps/web + apps/api + apps/worker)"]
    S4["4. Build Multi-Stage & Port Guards"]
    S5["5. E2E em Stack Real (18 Cenários Playwright)"]
    S6["6. Snapshot pg_dump -Fc & Deploy Controlado"]
    S7["7. Monitoramento Pino + SSE + Métricas"]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7
```

### 30.2 Critérios de Aceite Obrigatórios (*Definition of Done*)

Para qualquer entrega no ciclo evolutivo, exige-se:

- **Tipagem Estrita**: `tsc --noEmit` verde nos **7 workspaces** do monorepo (`pnpm`).
- **Segurança Preservada**: nenhum campo sensível sem redação no Pino, nenhuma credencial fora do cofre **AES-256-GCM**, nenhuma regressão na autenticação **`argon2id` + `HttpOnly` + SHA-256**.
- **Qualidade Automatizada**: 100% dos **88+ testes Vitest** e dos **18 cenários Playwright E2E** aprovados.
- **Compatibilidade de Dados**: migrações Prisma 6 testadas em banco com dados reais/simulados e compatíveis com rollback via backup **`pg_dump -Fc`**.
- **Zero Impacto na Borda**: Nginx validado com resolver DNS interno (`127.0.0.11`), `client_max_body_size 20m` e streaming SSE sem buffering.

---

---

## 31. Referência Técnica Consolidada dos 4 Protocolos da Plataforma

O **Insta Vortex** coordena quatro protocolos complementares — **REST (69+ rotas)**, **SSE (Streaming + Replay)**, **WebSocket (`device-bridge`)** e **Transactional Outbox + BullMQ 5**. Esta seção consolida os formatos conceituais e invariantes de cada protocolo (sanitizados sob NDA).

### 31.1 Protocolo REST — Fluxo de Autenticação, Validação & Paginação

```text
Requisição HTTP/1.1 (via Nginx Same-Origin Proxy):
  GET /api/profiles?status=ACTIVE&tag=lote-a&limit=50&cursor=<base64url>
  Cookie: vortex_session=<256_bit_opaque_token>

Pipeline Interno Fastify 4 (apps/api):
  [1] onRequest      -> Atribui requestId + inicia timer Pino (headers sensíveis [REDACTED])
  [2] preHandler     -> Calcula SHA-256(cookie) -> valida sessão no PostgreSQL (TTL 8h, not revoked)
  [3] preValidation  -> Valida query/body via Zod (packages/contracts) + decodifica cursor Base64URL
  [4] handler        -> Executa consulta O(log N) via Prisma 6 com índice composto (created_at, id)
  [5] onSend         -> Serializa DTO seguro (sem passwordHash, tokenHash ou encryptedSecret)
```

### 31.2 Protocolo SSE — Stream em Tempo Real, Heartbeat & Replay `Last-Event-ID`

```text
Abertura / Reconexão do Stream (apps/web -> Nginx -> apps/api):
  GET /api/events/stream
  Cookie: vortex_session=<256_bit_opaque_token>
  Last-Event-ID: 4013

Cabeçalhos de Resposta (Sem Buffering no Proxy):
  HTTP/1.1 200 OK
  Content-Type: text/event-stream; charset=utf-8
  Cache-Control: no-cache, no-transform
  Connection: keep-alive
  X-Accel-Buffering: no

Fluxo Emitido:
  : heartbeat 2026-05-12T14:22:00.000Z

  id: 4014
  event: execution.item.progress
  data: {"eventId":"4014","executionId":"exec_...","completed":319,"total":500,"status":"RUNNING"}

  id: 4015
  event: media.processed
  data: {"eventId":"4015","mediaId":"med_...","thumbnailFormat":"webp","dimensions":"300x300"}
```

### 31.3 Protocolo WebSocket — Ponte de Dispositivos (`device-bridge` / Kotlin / ADB)

```text
1. Handshake Autenticado (Android mobile-proxy-app -> apps/device-bridge):
   -> {"type":"AUTH","deviceId":"dev_01","token":"<device_secret>","appVersion":"2.8.0"}
   <- {"type":"AUTH_OK","sessionId":"sess_99","fencingToken":17,"heartbeatIntervalMs":15000}

2. Telemetria Contínua:
   -> {"type":"PING","sessionId":"sess_99","fencingToken":17,"batteryPct":84,"adbReady":true}
   <- {"type":"PONG","serverTime":"2026-05-12T14:22:15.000Z"}

3. Despacho Estritamente Serializado (1 comando IN_FLIGHT por deviceId):
   <- {"type":"EXEC_CMD","commandId":"cmd_512","fencingToken":17,"timeoutMs":30000,"action":"..."}
   -> {"type":"CMD_PROGRESS","commandId":"cmd_512","fencingToken":17,"pct":50}
   -> {"type":"CMD_RESULT","commandId":"cmd_512","fencingToken":17,"status":"SUCCEEDED","durationMs":4120}

4. Proteção contra Split-Brain:
   Qualquer frame recebido com fencingToken < 17 é rejeitado imediatamente com erro STALE_FENCING_TOKEN.
```

### 31.4 Protocolo Transactional Outbox → BullMQ 5 → Boot Reconciliation

```text
Transação ACID no PostgreSQL 16 (apps/api):
  BEGIN;
    INSERT INTO executions (id, status, fencing_token, ...) VALUES (..., 'QUEUED', 1, ...);
    INSERT INTO execution_items (...) VALUES (...);
    INSERT INTO outbox_events (aggregate_id, event_type, payload, published_at)
      VALUES (..., 'EXECUTION_CREATED', {...}, NULL);
  COMMIT;

Despacho pelo Outbox Relay (apps/worker):
  SELECT * FROM outbox_events
    WHERE published_at IS NULL
    ORDER BY id ASC
    LIMIT 50
    FOR UPDATE SKIP LOCKED;
  -> BullMQ queue.add('execution.dispatch', payload, { jobId: deterministicKey })
  -> UPDATE outbox_events SET published_at = NOW() WHERE id IN (...);

Reconciliação Automática no Boot (apps/worker):
  1. Detecta executions WHERE status = 'RUNNING' AND lease_expires_at < NOW().
  2. Incrementa fencing_token (T -> T + 1) atomicamente.
  3. Move itens inacabados em PROCESSING para RETRY_SCHEDULED e reenfileira com jobId idempotente.
  4. Emite evento SSE execution.recovered para visibilidade imediata no painel.
```

---

## 32. Resumo Executivo de Entregas & Impacto de Engenharia

O **Insta Vortex** demonstra na prática a capacidade de arquitetar, implementar, testar, proteger e operar em produção uma **plataforma distribuída full-stack completa**, unindo rigor de engenharia de software com foco pragmático em operabilidade real:

| Pilar da Entrega | Resultado Comprovado em Produção |
| :--- | :--- |
| **Escopo & Maturidade** | **100% Concluído, Entregue e em Produção**, sob ciclo ativo de manutenção evolutiva (`v1.0.0` → `v3.2.0`) |
| **Arquitetura Monorepo** | **7 workspaces `pnpm`** (`web`, `api`, `worker`, `device-bridge`, `domain`, `database`, `contracts`) + companion **Kotlin/Android** |
| **Cobertura Funcional** | **9 módulos completos** sustentados por **69+ rotas REST + 1 WebSocket + SSE** |
| **Engenharia Distribuída** | **Transactional Outbox**, **BullMQ 5**, **Fencing Tokens**, **Boot Reconciliation**, **SSE `Last-Event-ID` Replay** e **Despacho Serializado por Dispositivo** |
| **Segurança Defense-in-Depth** | **`argon2id`**, **`timingSafeEqual`**, cookies **`HttpOnly` + `SameSite=Lax` + SHA-256 (TTL 8h + revogação instantânea)**, **AES-256-GCM**, **Pino Redaction**, **CSV RFC 4180 Anti-Injection** e **Port Guards** |
| **Mídia & E-mail Reais** | Pipeline **`sharp`** (20MB → `300×300 WebP`, strip EXIF, integridade de volumes) e **`ImapFlow` + `mailparser`** sobre TLS |
| **Performance & UX** | **4 gráficos SVG nativos** sem bloat, paginação por cursor $O(\log N)$, React 18 + Vite 6 + TanStack Query v5 + Zustand |
| **Qualidade & Infraestrutura** | **88+ testes Vitest** + **18 cenários Playwright E2E**, Docker Compose multi-serviço, Nginx com Docker DNS `127.0.0.11` e backup **`pg_dump -Fc` / `pg_restore`** validado |

---

## Apêndice A — Guia de Avaliação Rápida para Recrutadores & Tech Leads

Para facilitar entrevistas técnicas e avaliações de portfólio por líderes de engenharia, arquitetos e recrutadores, este guia mapeia rapidamente **onde encontrar evidências concretas** de cada competência sênior neste repositório.

### A.1 O que Avaliar em 5 Minutos

1. **Arquitetura Distribuída & Resiliência**:
   - Leia a [Seção 5 (Transactional Outbox & Fencing Tokens)](#5-arquitetura-de-filas-transactional-outbox--fencing-tokens) e a [Seção 6 (SSE & Replay via `Last-Event-ID`)](#6-protocolo-de-streaming-em-tempo-real-sse--replay).
   - Aprofunde nos **10 ADRs** e nas **Máquinas de Estado Formais** em [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md).
2. **Segurança Aplicada & Criptografia Real**:
   - Leia a [Seção 10 (Segurança, Criptografia & Governança)](#10-seguran%C3%A7a-criptografia--governan%C3%A7a-de-segredos).
   - Aprofunde no **Modelo STRIDE**, **OWASP Top 10**, cofre **AES-256-GCM**, `argon2id`, `timingSafeEqual`, redação Pino e defesa contra *CSV Formula Injection* em [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md).
3. **Full-Stack TypeScript em Escala & UX Operacional**:
   - Leia a [Seção 4 (Deep-Dive nos 9 Módulos)](#4-deep-dive-nos-9-m%C3%B3dulos-principais-da-plataforma), a [Seção 15 (Frontend `apps/web`)](#15-arquitetura-de-frontend-appsweb--ux-operacional) e a [Seção 26 (4 Gráficos SVG Nativos)](#26-especifica%C3%A7%C3%A3o-dos-4-gr%C3%A1ficos-svg-nativos--motor-anal%C3%ADtico).
4. **Qualidade, DevOps & Operação Real em Produção**:
   - Leia a [Seção 12 (Docker Compose, Nginx & Backup/Restore)](#12-infraestrutura-docker-compose-nginx--backuprestore), a [Seção 13 (8 Estudos de Caso Reais)](#13-desafios-reais-de-engenharia--solu%C3%A7%C3%B5es-implementadas) e a [Seção 23 (88+ Vitest + 18 Playwright E2E)](#23-cat%C3%A1logo-de-qualidade--88-testes-vitest--18-cen%C3%A1rios-playwright-e2e).

### A.2 Perguntas Sugeridas para Entrevista Técnica (Sobre este Projeto)

- *"Como o Transactional Outbox com `FOR UPDATE SKIP LOCKED` e `jobId` determinístico resolve o problema de dual-write entre PostgreSQL 16 e BullMQ 5?"*
- *"Como os Fencing Tokens protegem tanto o reconciliador no boot do `worker` quanto o despacho serializado no `device-bridge` contra split-brain?"*
- *"Por que você escolheu sessões stateful com cookie `HttpOnly` + `SameSite=Lax` + hash SHA-256 no banco em vez de JWT em `localStorage`?"*
- *"Como o Nginx foi configurado com `resolver 127.0.0.11` para evitar `502 Bad Gateway` após restarts de containers no Docker Compose?"*
- *"Como funciona o fluxo de importação CSV/JSON RFC 4180 em duas etapas (preview + commit revalidado) com neutralização de CSV Formula Injection e descarte de colunas sensíveis?"*
- *"Quais trade-offs levaram à construção dos 4 gráficos SVG nativos em React 18 em vez de adotar uma biblioteca de charting?"*

---

## Apêndice B — Matriz Completa de Ciclo de Vida de Dados, Retenção & Recuperação

Esta tabela consolida a governança completa de cada classe de dado persistida ou processada no **Insta Vortex**, da criação até o arquivamento, retenção ou expurgo automatizado:

| Classe de Dado | Armazenamento | Proteção em Repouso | Retenção / Higiene | Recuperação (DR) |
| :--- | :--- | :--- | :--- | :--- |
| **Credenciais de Operadores** | PostgreSQL 16 (`operators`) | Hash **`argon2id`** (salt CSPRNG) | Persistente enquanto conta ativa | Incluída no `pg_dump -Fc` |
| **Sessões Autenticadas** | PostgreSQL 16 (`sessions`) | Apenas hash **SHA-256** do token | **TTL 8h** + revogação instantânea + expurgo automático no `worker` | Efêmera (operadores reautenticam) |
| **Perfis & Tags** | PostgreSQL 16 (`profiles`, `tags`) | Acesso autenticado + Cursor Pagination | Arquivamento seguro (*soft-archive*) | `pg_dump -Fc` + `pg_restore` validado |
| **Senhas de Lotes Sintéticos** | PostgreSQL 16 | Mascaradas por padrão na UI; revelação explícita auditada | Vinculadas ao ciclo de vida do perfil | `pg_dump -Fc` + `pg_restore` validado |
| **Credenciais IMAP & Rede** | PostgreSQL 16 (`imap_accounts`) | **AES-256-GCM** (`packages/domain`, IV 96 bits, AuthTag 128 bits, envelope `v1`) | Atualização/rotação controlada; nunca logadas (Pino redaction) | `pg_dump -Fc` + `ENCRYPTION_KEY` em cofre separado |
| **Ativos de Mídia** | Volume `media_storage` + metadados PG | Nomes UUID opacos, strip EXIF, `300×300 WebP`, hash SHA-256 | Auditoria periódica de integridade + limpeza de órfãos no `worker` | Volume persistente + verificação de integridade |
| **Templates de Biografias** | PostgreSQL 16 (`bio_templates`) | Validação Zod + motor puro sem `eval` | Versionamento/edição controlada | `pg_dump -Fc` + `pg_restore` validado |
| **Execuções & Itens** | PostgreSQL 16 + BullMQ 5 | Leases + **Fencing Tokens** + Outbox transacional | Reconciliação no boot + retenção de histórico | PostgreSQL é a fonte de verdade |
| **Eventos SSE & Outbox** | PostgreSQL 16 (`execution_events`, `outbox_events`) | Sequencial monotônico (`Last-Event-ID`) | Limpeza automática periódica no `apps/worker` | Janela ativa preservada no `pg_dump -Fc` |
| **Dispositivos Android** | PostgreSQL 16 + `device-bridge` | Token exclusivo por `deviceId` (hash no banco) + revogação imediata | Desconexão automática em timeout de heartbeat | `pg_dump -Fc` + reconexão automática Kotlin |

---

## Apêndice C — Matriz de Ambientes & Comportamento por Profile

Para garantir paridade entre desenvolvimento, QA automatizado e operação produtiva sem comprometer a superfície de segurança, o **Insta Vortex** distingue rigorosamente seus perfis de execução:

| Dimensão | Desenvolvimento Local | QA Automatizado (Playwright / Vitest) | Produção (Docker Compose) |
| :--- | :--- | :--- | :--- |
| **Proxy Reverso (`web`)** | Vite Dev Server / Nginx | Nginx containerizado (mesma conf de produção) | Nginx containerizado (`127.0.0.11`, `20m`, `server_tokens off`) |
| **Banco de Dados** | `postgres:16.6-alpine` | `postgres:16.6-alpine` isolado + `migrate` | `postgres:16.6-alpine` sem porta no host (Port Guard) |
| **Filas & Broker** | `redis` + BullMQ 5 | `redis` + BullMQ 5 + `worker` ativo | `redis` sem porta no host + `worker` com Boot Reconciler |
| **Profile `tools`** | `Bull Board` + `Mailpit` opcionais | `Mailpit` para testes de fluxo de e-mail | **Desativado por padrão** (somente sob demanda isolada) |
| **Backups (`backup`)** | Opcional | Validação de `pg_dump -Fc` / `pg_restore` | **Ativo continuamente** com rotação automática |
| **Logging (`Pino`)** | Estruturado + redação ativa | Estruturado + redação verificada em testes | JSON estruturado + redação automática `[REDACTED]` |
| **Sessões & Cookies** | `HttpOnly` + `SameSite=Lax` + SHA-256 | Verificados pelos 18 cenários Playwright E2E | `HttpOnly` + `SameSite=Lax` + `Secure` (TLS) + TTL 8h |

---

## Apêndice D — Glossário Técnico Rápido

- **AES-256-GCM**: Criptografia autenticada (*AEAD*) adotada em `packages/domain` para proteger credenciais IMAP e de rede em repouso com verificação obrigatória de `AuthTag`.
- **`argon2id`**: Algoritmo moderno *memory-hard* de hashing de senhas usado na autenticação de operadores.
- **Boot Reconciler**: Rotina executada automaticamente na inicialização do `apps/worker` para recuperar execuções órfãs e renovar leases com novo *fencing token*.
- **CSV Formula Injection**: Ataque em planilhas eletrônicas neutralizado pelo parser/exportador RFC 4180 em `packages/domain`.
- **Fencing Token**: Inteiro monotonicamente crescente que previne *split-brain* em workers distribuídos e reconexões WebSocket no `device-bridge`.
- **Keyset / Cursor Pagination**: Paginação $O(\log N)$ baseada em `(createdAt, id)` que elimina a degradação linear do `OFFSET`.
- **Port Guards**: Scripts PowerShell/Shell que impedem exposição acidental de portas proibidas (PostgreSQL/Redis) no host.
- **SSE Replay (`Last-Event-ID`)**: Recuperação ordenada de eventos perdidos durante desconexões temporárias de rede no navegador.
- **Transactional Outbox Pattern**: Persistência atômica de entidade + evento de despacho no PostgreSQL 16 antes da publicação no BullMQ 5.

---

## Apêndice E — Engenharia de Performance, Profiling & Otimização Contínua

No ciclo ativo de **manutenção evolutiva** do **Insta Vortex**, decisões de performance são orientadas por medição real em cada camada da stack, evitando otimizações especulativas e protegendo os pontos mais críticos de throughput.

### E.1 Alavancas de Performance por Camada

#### Camada 1 — PostgreSQL 16.6 Alpine
- **Eliminação de *Sequential Scans* em Listagens**:
  - Todas as listagens volumosas utilizam **Cursor Pagination** `(createdAt, id)` com índices B-Tree compostos.
  - Filtros frequentes por `archived_at` e `status` operam em índices alinhados para manter respostas P95 abaixo de `120 ms`.
- **Índices Parciais de Alta Seletividade**:
  - `outbox_events WHERE published_at IS NULL` mantém o índice do relay com tamanho próximo de zero.
  - `executions WHERE status = 'RUNNING'` mantém a varredura de reconciliação no boot instantânea.
- **Agregações Analíticas Nativas**:
  - Os **4 gráficos SVG** executam consultas agregadas compactas direto no PostgreSQL 16, eliminando transferência de milhares de linhas brutas via JSON.
- **Proteção do Pool de Conexões (Prisma 6)**:
  - Transações interativas permanecem estritamente curtas — nenhuma chamada externa (`ImapFlow`, `sharp`, WebSocket do `device-bridge`) é executada com transação SQL aberta.

#### Camada 2 — Node.js 22 LTS + Fastify 4 (`apps/api`)
- **Event Loop Protegido**:
  - Operações intensivas de CPU (`sharp`) e IO externo imprevisível (`ImapFlow`) foram completamente deslocadas para o `apps/worker`.
  - Uploads multipart de até **20MB** utilizam streaming direto para disco via `@fastify/multipart`, prevenindo picos de memória no heap do V8.
- **Serialização & Logging de Baixo Overhead**:
  - Fastify 4 + Pino assíncrono garantem baixa latência mesmo sob dezenas de streams **SSE** simultâneos.

#### Camada 3 — Processamento Assíncrono (`apps/worker` + BullMQ 5)
- **Segregação de Filas por Perfil de Carga**:
  - `media.processing` (CPU-bound `sharp`), `imap.monitoring` (IO-bound externo `ImapFlow`) e `executions.items` (orquestração principal) operam em filas separadas com concorrência independente.
- **Concorrência Sem Contenção no Outbox**:
  - `FOR UPDATE SKIP LOCKED` permite múltiplas instâncias consumindo o Outbox em paralelo sem bloqueio mútuo.
- **Idempotência de Baixo Custo**:
  - `jobId` determinístico evita reprocessamentos redundantes já na camada do Redis/BullMQ antes mesmo de tocar o PostgreSQL.

#### Camada 4 — Frontend (`apps/web` — React 18 + Vite 6)
- **Bundle Enxuto & Code Splitting**:
  - Zero bibliotecas pesadas de gráficos (os **4 gráficos SVG nativos** somam menos de 10KB) e divisão de chunks por rota no Vite 6.
- **Miniaturas `300×300 WebP`**:
  - Redução de ~90% no tráfego de rede nas galerias em comparação às imagens originais de até 20MB.
- **Cache Inteligente & Memória Estável**:
  - TanStack React Query v5 recebe invalidações cirúrgicas por domínio via SSE; Zustand mantém um buffer circular fixo para logs ao vivo.

---

## Apêndice F — Production Readiness Review (Checklist de Prontidão em Produção)

Este checklist resume todos os critérios de prontidão operacional verificados na entrega 100% concluída do **Insta Vortex** e mantidos continuamente a cada release evolutiva:

```mermaid
flowchart LR
    G1["Gate 1: Arquitetura & Contratos (7 Workspaces + Zod)"]
    G2["Gate 2: Segurança & Criptografia (Argon2id + AES-256-GCM + Pino)"]
    G3["Gate 3: Confiabilidade (Outbox + Fencing + Boot Reconciler)"]
    G4["Gate 4: Qualidade (88+ Vitest + 18 Playwright E2E)"]
    G5["Gate 5: Infraestrutura (Docker + Nginx DNS + pg_dump/pg_restore + Port Guards)"]

    G1 --> G2 --> G3 --> G4 --> G5
```

### F.1 Checklist de Arquitetura & Código
- [x] Monorepo **`pnpm` com 7 workspaces** compilando com TypeScript 5.7 estrito sem erros.
- [x] Fronteiras respeitadas (`packages/contracts` compartilhado; `packages/domain` puro sem acoplamento de infraestrutura).
- [x] **69+ rotas REST + 1 WebSocket + SSE** documentadas em contratos Zod com envelopes padronizados de resposta e erro.
- [x] Paginação por cursor (*Keyset Pagination*) ativa em todas as listagens de larga escala.

### F.2 Checklist de Confiabilidade & Sistemas Distribuídos
- [x] **Transactional Outbox Pattern** garantindo atomicidade entre PostgreSQL 16 e BullMQ 5.
- [x] **Fencing Tokens** monotonicamente crescentes ativos em leases de execução e sessões do `device-bridge`.
- [x] **Reconciliação automática no boot** do `apps/worker` validada para recuperação de execuções interrompidas.
- [x] **SSE com reconexão exponencial e replay `Last-Event-ID`** operando sem buffering através do Nginx.
- [x] **Despacho serializado por `deviceId`** no `apps/device-bridge` integrado ao companion Android/Kotlin (`mobile-proxy-app`).

### F.3 Checklist de Segurança & Conformidade NDA
- [x] Hashing **`argon2id`** para operadores e **`crypto.timingSafeEqual`** no token de setup inicial.
- [x] Sessões via cookie **`HttpOnly` + `SameSite=Lax`** com **hash SHA-256** no banco, **expiração de 8h** e **revogação instantânea**.
- [x] Cofre **AES-256-GCM** centralizado em `packages/domain` com IV único de 96 bits e AuthTag de 128 bits.
- [x] Redação automática de segredos ativa no **Pino Logger** em todos os processos Node.js.
- [x] Parser **CSV/JSON RFC 4180** com neutralização de ***CSV Formula Injection***, descarte automático de colunas sensíveis e **revalidação server-side no commit**.
- [x] **Port Guards** confirmando zero portas proibidas (PostgreSQL/Redis) expostas no host e profile `tools` desativado em produção.

### F.4 Checklist de Operação, Backups & Qualidade
- [x] **88+ testes Vitest** (`packages/domain` e `apps/api`) passando 100%.
- [x] **18 cenários Playwright E2E** passando 100% contra o stack Docker Compose completo.
- [x] Nginx configurado com **resolver DNS do Docker (`127.0.0.11`)** e **`client_max_body_size 20m`**.
- [x] Pipeline **`sharp`** validado (WebP `300×300`, strip EXIF, auditoria de integridade de volumes).
- [x] Monitoramento **`ImapFlow` + `mailparser`** validado sobre credenciais cifradas.
- [x] Serviço **`backup`** executando **`pg_dump -Fc`** com rotação automática e restauração comprovada via **`pg_restore`**.
- [x] Jobs automáticos de **retenção de dados** e **expurgo de sessões expiradas** ativos no `apps/worker`.

---

## Apêndice G — Estudo Comparativo de Trade-Offs Arquiteturais

Decisões de engenharia sênior são definidas pela clareza dos **trade-offs** assumidos conscientemente. A matriz abaixo documenta as principais escolhas do **Insta Vortex**, as alternativas descartadas e o impacto real observado em produção:

### G.1 Decisões de Backend, Dados & Assincronismo

| Decisão Adotada | Alternativa Descartada | Por que Escolhemos Esta Opção | Trade-Off Assumido & Mitigação |
| :--- | :--- | :--- | :--- |
| **Monorepo `pnpm` (7 workspaces)** | Múltiplos repositórios independentes | Tipagem *end-to-end* imediata via `packages/contracts`, reuso real de `packages/domain` e refatorações atômicas | Exige disciplina de fronteiras e Dockerfiles multi-stage; mitigado por compilação estrita TS 5.7 |
| **Fastify 4 + Zod** | Express legado ou NestJS pesado | Menor overhead de serialização, plugins encapsulados, Pino nativo com redação de segredos | Exige padronização própria de bootstrap/error handler; mitigado por arquitetura modular limpa |
| **Transactional Outbox + BullMQ 5** | `queue.add()` direto na rota HTTP | Elimina perda silenciosa de jobs (*dual-write*) entre PostgreSQL 16 e Redis | Adiciona dezenas de ms de latência de despacho; mitigado por índice parcial + `FOR UPDATE SKIP LOCKED` |
| **Fencing Tokens Monotônicos** | Locks simples baseados apenas em TTL | Impede *split-brain* quando um worker ou socket Android acorda após pausa longa | Exige checagem `WHERE fencing_token = $token` em toda mutação; mitigado por helpers transacionais |
| **Paginação por Cursor `(createdAt, id)`** | `OFFSET / LIMIT` tradicional | Latência constante $O(\log N)$ em grandes volumes e zero duplicação sob inserções concorrentes | Sem salto arbitrário por número de página; mitigado por filtros combinados, tags e busca indexada |
| **`pg_dump -Fc` + `pg_restore` Validado** | Backups SQL texto puro não testados | Compactação binária, restauração paralela e prova real de recuperabilidade | Requer volume dedicado e rotação; mitigado pelo container `backup` automatizado |

### G.2 Decisões de Frontend, Tempo Real & Segurança

| Decisão Adotada | Alternativa Descartada | Por que Escolhemos Esta Opção | Trade-Off Assumido & Mitigação |
| :--- | :--- | :--- | :--- |
| **4 Gráficos SVG Nativos (React 18)** | Chart.js / Recharts / ECharts | Zero *bundle bloat*, 60fps sob atualizações SSE, integração direta com Tailwind CSS 3 e a11y nativa | Requer manutenção dos utilitários de escala; mitigado por funções puras testadas no Vitest |
| **SSE + `Last-Event-ID` Replay** | Polling HTTP ou WebSocket no dashboard | Fluxo unidirecional eficiente sobre HTTP, compatível com cookie `HttpOnly` e recuperação exata pós-queda | Requer heartbeats e `proxy_buffering off` no Nginx; validado nos 18 cenários Playwright E2E |
| **WebSocket Dedicado no `device-bridge`** | Embutir sockets móveis na `apps/api` | Isola ciclo de vida de conexões persistentes Android/Kotlin e filas serializadas por `deviceId` | Um container adicional no Compose; mitigado por build multi-stage enxuto e DNS interno Docker |
| **Sessões Opacas (`HttpOnly` + SHA-256)** | JWT armazenado em `localStorage` | Imune a leitura por XSS, **revogação instantânea** (REST + SSE) e zero forja via dump de banco | Requer lookup de sessão no banco; mitigado por índice `UNIQUE(token_hash)` em sub-milissegundo |
| **`AES-256-GCM` em `packages/domain`** | Credenciais em texto claro ou criptografia espalhada | Confidencialidade + autenticidade (`AuthTag`) consistentes entre `api` e `worker` com envelope versionado `v1` | Exige custódia separada da `ENCRYPTION_KEY`; mitigado por validação *fail-fast* no boot |
| **Parser CSV RFC 4180 Próprio** | `split(',')` ou trust cego no preview | Trata aspas/multiline corretamente, neutraliza *CSV Formula Injection* e descarta colunas sensíveis | Exige cobertura rigorosa de casos de borda; mitigado por suíte unitária extensa no Vitest |

---

## Apêndice H — Mapa de Navegação por Perfil de Leitor

Este repositório foi estruturado para atender diferentes perfis técnicos em avaliações de portfólio, entrevistas de engenharia e diligências arquiteturais. Escolha a trilha correspondente ao seu interesse:

### H.1 Para Recrutadores Técnicos & Hiring Managers
- **Visão de Impacto & Escopo Real**: [Seção 1 (Visão Executiva)](#1-vis%C3%A3o-executiva--contexto-de-neg%C3%B3cio) e [Seção 32 (Resumo Executivo de Entregas)](#32-resumo-executivo-de-entregas--impacto-de-engenharia).
- **Stack Completa & Maturidade**: [Seção 3 (Matriz de Tecnologias & Linguagens)](#3-matriz-completa-de-tecnologias-linguagens--vers%C3%B5es) e [Seção 20 (Matriz de Competências)](#20-matriz-de-compet%C3%AAncias-de-engenharia-demonstradas).
- **Histórico de Entrega & Evolução Contínua**: [Seção 17 (Changelog `v1.0.0` → `v3.2.0`)](#17-hist%C3%B3rico-detalhado-de-evolu%C3%A7%C3%A3o-cont%C3%ADnua-v100--v320) e [Apêndice A (Guia de Avaliação Rápida)](#ap%C3%AAndice-a--guia-de-avalia%C3%A7%C3%A3o-r%C3%A1pida-para-recrutadores--tech-leads).

### H.2 Para Staff / Principal Engineers & Arquitetos de Software
- **Sistemas Distribuídos & Resiliência**:
  - [Seção 2 (Arquitetura Monorepo & Topologia)](#2-arquitetura-distribu%C3%ADda--monorepo)
  - [Seção 5 (Transactional Outbox, BullMQ 5 & Fencing Tokens)](#5-arquitetura-de-filas-transactional-outbox--fencing-tokens)
  - [Seção 6 (SSE & Replay `Last-Event-ID`)](#6-protocolo-de-streaming-em-tempo-real-sse--replay)
  - [Seção 8 (Ponte de Dispositivos WebSocket/ADB)](#8-protocolo-da-ponte-de-dispositivos-device-bridge-websocketadb)
- **Trade-Offs & ADRs**:
  - [Seção 13 (8 Desafios Reais de Engenharia)](#13-desafios-reais-de-engenharia--solu%C3%A7%C3%B5es-implementadas)
  - [Seção 24 (FAQ Técnico Aprofundado)](#24-faq-t%C3%A9cnico-para-recrutadores-tech-leads--arquitetos)
  - [Apêndice G (Trade-Offs Arquiteturais)](#ap%C3%AAndice-g--estudo-comparativo-de-trade-offs-arquiteturais)
  - Documento dedicado: [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) (10 ADRs, máquinas de estado formais e estratégia multi-node).

### H.3 Para Engenheiros de Segurança (AppSec / InfoSec)
- **Visão Consolidada**: [Seção 10 (Segurança, Criptografia & Governança)](#10-seguran%C3%A7a-criptografia--governan%C3%A7a-de-segredos) e [Seção 28 (Parser CSV RFC 4180 & Anti-Injection)](#28-anatomia-do-parser-csvjson-rfc-4180--fluxo-preview--commit).
- **Análise Profunda**: [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md) — Política NDA, Modelo STRIDE, OWASP Top 10, `argon2id`, `timingSafeEqual`, sessões `HttpOnly` + SHA-256, cofre **AES-256-GCM**, redação Pino, Port Guards, DLP e Playbook de Incidentes.
- **Termos Legais**: [LICENSE-NDA.md](./LICENSE-NDA.md).

### H.4 Para Engenheiros de Infraestrutura, SRE & QA
- **Infraestrutura & Operação**:
  - [Seção 12 (Docker Compose, Nginx DNS `127.0.0.11` & Backup/Restore)](#12-infraestrutura-docker-compose-nginx--backuprestore)
  - [Seção 14 (Observabilidade & SLIs/SLOs)](#14-observabilidade-m%C3%A9tricas--slisslos-operacionais)
  - [Seção 19 (Runbooks Operacionais)](#19-runbooks-operacionais--procedimentos-de-produ%C3%A7%C3%A3o)
  - [Seção 29 (Topologia Docker, Volumes & Healthchecks)](#29-topologia-detalhada-de-infraestrutura-docker-compose-redes--healthchecks)
- **Qualidade Automatizada**:
  - [Seção 11 (Estratégia de Testes)](#11-estrat%C3%A9gia-de-testes-qa--garantia-de-qualidade)
  - [Seção 23 (Catálogo dos 88+ Testes Vitest & 18 Cenários Playwright E2E)](#23-cat%C3%A1logo-de-qualidade--88-testes-vitest--18-cen%C3%A1rios-playwright-e2e)
  - [Apêndice F (Production Readiness Review)](#ap%C3%AAndice-f--production-readiness-review-checklist-de-prontid%C3%A3o-em-produ%C3%A7%C3%A3o)

---

## 33. Documentação Complementar & Contato

### Mapa de Documentos deste Repositório

| Documento | Conteúdo Principal |
| :--- | :--- |
| [**README.md**](./README.md) | Visão executiva completa, arquitetura distribuída, deep-dive nos 9 módulos, protocolos, QA, runbooks, desafios reais, changelog (`v1.0.0`–`v3.2.0`) e FAQ técnico |
| [**docs/ARCHITECTURE.md**](./docs/ARCHITECTURE.md) | Blueprint arquitetural aprofundado, 10 ADRs detalhados, máquinas de estado formais, recuperação de falhas, estratégia de escala horizontal e fitness functions |
| [**docs/SECURITY_AND_NDA.md**](./docs/SECURITY_AND_NDA.md) | Política de Sigilo (NDA), Modelo de Ameaças STRIDE, OWASP Top 10, `argon2id`, cofre `AES-256-GCM`, redação Pino, defesa CSV, Port Guards e Playbook de Incidentes |
| [**LICENSE-NDA.md**](./LICENSE-NDA.md) | Aviso legal formal de Propriedade Intelectual, Contrato de Sigilo (NDA) e limites de uso deste portfólio documental |

### Contato — Engenharia Freelance Sênior (Full-Stack & Sistemas Distribuídos)

Interessado em discutir as decisões arquiteturais deste projeto em profundidade (dentro dos limites do NDA), avaliar minha experiência para posições **Senior / Staff Full-Stack & Distributed Systems**, ou contratar desenvolvimento freelance sob medida?

- **Perfil**: Senior Full-Stack & Distributed Systems Engineer (TypeScript, Node.js, Fastify, React, PostgreSQL, Redis/BullMQ, Docker, Security & Mobile Companion Integration)
- **Disponibilidade**: Projetos Freelance Estratégicos, Consultoria Arquitetural e Posições Sênior/Staff
- **Canais**: Utilize os links oficiais do perfil GitHub / LinkedIn / E-mail profissional vinculados à conta proprietária deste portfólio.

---

<div align="center">

**Insta Vortex** — *Engenharia Full-Stack & Sistemas Distribuídos em Produção*  
Documentação Técnica de Portfólio sanitizada em estrita conformidade com [LICENSE-NDA.md](./LICENSE-NDA.md).

</div>
