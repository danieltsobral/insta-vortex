# Segurança, Criptografia & Governança NDA — Insta Vortex

> [!CAUTION]
> **DOCUMENTO DE ARQUITETURA DE SEGURANÇA & CONFORMIDADE NDA**
>
> Este documento descreve os controles de segurança, arquitetura criptográfica, modelo de ameaças e políticas de sigilo aplicados ao projeto **Insta Vortex**. Em estrita observância ao **Contrato de Confidencialidade (NDA)** firmado em regime Freelance, nenhuma chave real, hash de produção, credencial, cookie, endereço interno ou trecho de código proprietário consta neste material.

---

## Sumário

1. [Política de Sigilo (NDA) & Proteção de Propriedade Intelectual](#1-pol%C3%ADtica-de-sigilo-nda--prote%C3%A7%C3%A3o-de-propriedade-intelectual)
2. [Modelo de Ameaças STRIDE & Fronteiras de Confiança](#2-modelo-de-amea%C3%A7as-stride--fronteiras-de-confian%C3%A7a)
3. [Autenticação, Hashing `argon2id` & Gestão de Sessões](#3-autentica%C3%A7%C3%A3o-hashing-argon2id--gest%C3%A3o-de-sess%C3%B5es)
4. [Cofre Criptográfico AES-256-GCM em Repouso](#4-cofre-criptogr%C3%A1fico-aes-256-gcm-em-repouso)
5. [Redação Automática de Segredos em Logs Estruturados (Pino)](#5-reda%C3%A7%C3%A3o-autom%C3%A1tica-de-segredos-em-logs-estruturados-pino)
6. [Defesa contra CSV Formula Injection & Validação Estrita de Entradas](#6-defesa-contra-csv-formula-injection--valida%C3%A7%C3%A3o-estrita-de-entradas)
7. [Isolamento de Rede, Governança de Portas Docker & Port Guards](#7-isolamento-de-rede-governan%C3%A7a-de-portas-docker--port-guards)
8. [Segurança da Ponte de Dispositivos (`device-bridge` WebSocket/ADB)](#8-seguran%C3%A7a-da-ponte-de-dispositivos-device-bridge-websocketadb)
9. [Retenção Automatizada de Dados & Conformidade](#9-reten%C3%A7%C3%A3o-automatizada-de-dados--conformidade)
10. [Playbook de Resposta a Incidentes & Checklist de Hardening](#10-playbook-de-resposta-a-incidentes--checklist-de-hardening)

---

## 1. Política de Sigilo (NDA) & Proteção de Propriedade Intelectual

O **Insta Vortex** foi desenvolvido sob contrato de prestação de serviços **Freelance (Senior Full-Stack & Distributed Systems Engineering)** contendo cláusulas explícitas de sigilo industrial, propriedade intelectual e proteção de dados operacionais.

### Matriz de Classificação Documental

| Categoria de Informação | Permitido neste Portfólio? | Tratamento Aplicado |
| :--- | :---: | :--- |
| Arquitetura de alto nível, padrões distribuídos e ADRs | **Sim** | Descritos com fidelidade técnica e diagramas Mermaid conceituais |
| Stack tecnológica, versões, métricas de testes e estrutura de workspaces | **Sim** | Apresentados de forma exata para avaliação técnica |
| Código-fonte proprietário (`*.ts`, `*.tsx`, `*.kt`, `*.prisma`) | **Não** | 100% omitido; apenas pseudoprotocolos e especificações conceituais |
| Credenciais, senhas, cookies, sessões, tokens de dispositivos ou chaves AES | **Não** | 100% omitidos e jamais versionados em qualquer repositório |
| Dados reais de contas, perfis, caixas IMAP, IPs ou domínios do cliente | **Não** | 100% omitidos; todos os exemplos são puramente abstratos |
| Identidade comercial do contratante e regras proprietárias sensíveis | **Não** | Mantidos sob sigilo contratual integral |

### Princípio de Sanitização Documental

Toda a documentação presente neste repositório passou por revisão de conformidade para garantir que:

1. Demonstra com clareza a profundidade de engenharia, rigor arquitetural e domínio técnico do desenvolvedor.
2. Preserva integralmente a vantagem competitiva, a superfície de segurança e a confidencialidade do contratante.
3. Não fornece vetores de enumeração, nomes internos de endpoints sensíveis específicos do cliente ou configurações de infraestrutura exploráveis.

---

## 2. Modelo de Ameaças STRIDE & Fronteiras de Confiança

A arquitetura de segurança do **Insta Vortex** foi desenhada com base em **Defense-in-Depth**, assumindo que nenhuma camada isolada é infalível e estabelecendo fronteiras explícitas de confiança (*Trust Boundaries*).

### Diagrama de Fronteiras de Confiança

```mermaid
flowchart TD
    subgraph Untrusted["Zona Não Confiável (Internet / Rede Externa)"]
        Browser["Navegador do Operador"]
        CSVFile["Arquivos CSV/JSON & Imagens Enviados"]
        ExtIMAP["Servidores IMAP Externos"]
    end

    subgraph DMZ["Fronteira 1: Borda HTTP (Nginx Reverse Proxy)"]
        Nginx["Nginx (TLS Termination, 20MB Limit, Header Hardening)"]
    end

    subgraph AppZone["Fronteira 2: Rede Interna Docker (Aplicação)"]
        API["apps/api (Auth, Validation, Rate/Session Guard)"]
        Worker["apps/worker (sharp, ImapFlow, Retention)"]
        Bridge["apps/device-bridge (Token Auth + Fencing)"]
    end

    subgraph DeviceZone["Fronteira 3: Dispositivos Pareados"]
        Android["Companion Kotlin (mobile-proxy-app / ADB)"]
    end

    subgraph DataZone["Fronteira 4: Persistência & Segredos"]
        PG["PostgreSQL 16 (SHA-256 Sessions + AES-256-GCM Ciphertext)"]
        Redis["Redis (Interno - Sem Porta no Host)"]
        VaultKey["Chave Mestra em Env (Nunca Persistida no Banco)"]
    end

    Browser -->|"HTTPS + Cookie HttpOnly"| Nginx
    CSVFile -->|"Upload Multipart"| Nginx
    Nginx -->|"Proxy Interno"| API
    Nginx -->|"WS Upgrade"| Bridge
    Android <-->|"WSS + Device Token"| Bridge

    API --> PG
    API --> Redis
    Worker --> PG
    Worker --> Redis
    Worker -->|"TLS"| ExtIMAP
    VaultKey -.->|"Injetada em Memória"| API
    VaultKey -.->|"Injetada em Memória"| Worker
```

### Matriz STRIDE Completa

| Ameaça STRIDE | Cenário de Ataque Concreto | Controles Mitigadores Implementados |
| :--- | :--- | :--- |
| **S — Spoofing** (Falsificação de Identidade) | Roubo de token de sessão via XSS; ataque de temporização no token de setup inicial; dispositivo falso tentando conectar ao `device-bridge`. | Cookies `HttpOnly` + `SameSite=Lax` (inacessíveis via JS); hash SHA-256 da sessão no banco; `crypto.timingSafeEqual` no setup token; autenticação obrigatória por token dedicado no WebSocket do `device-bridge`. |
| **T — Tampering** (Adulteração de Dados) | Modificação de ciphertext de credenciais IMAP no banco; adulteração de arquivos CSV para executar fórmulas no Excel; worker zumbi sobrescrevendo estado de tarefa. | Criptografia autenticada **AES-256-GCM** com verificação de `AuthTag`; neutralização de *CSV Formula Injection* na importação e exportação; **Fencing Tokens** monotonicamente crescentes validados atomicamente no SQL. |
| **R — Repudiation** (Repúdio) | Operador nega ter disparado execução em massa, revelado senha ou revogado sessão. | Logs estruturados imutáveis via **Pino** com `requestId`, `actorId` e timestamp; trilha de eventos de execução persistida no PostgreSQL (também usada para replay SSE); revelação de senhas sintéticas apenas sob ação explícita. |
| **I — Information Disclosure** (Vazamento de Dados) | Dump de banco expondo senhas de usuários ou credenciais IMAP; logs vazando cookies, headers `Authorization` ou senhas; CSV importando colunas sensíveis indevidas. | Senhas de usuários com **Argon2id**; credenciais externas com **AES-256-GCM** (chave fora do banco); redação automática de segredos no Pino; descarte automático de colunas sensíveis no parser RFC 4180; portas de banco/Redis não expostas no host. |
| **D — Denial of Service** (Negação de Serviço) | Upload de payload gigantesco (image bomb / multipart flood); importação CSV malformada travando memória; abertura excessiva de streams SSE ou reconexões em tempestade. | `client_max_body_size 20m` no Nginx e limites no `@fastify/multipart`; processamento de imagem isolado no `apps/worker` com limites de pixel no `sharp`; validação de tamanho de lote; backoff exponencial no cliente SSE e heartbeats controlados. |
| **E — Elevation of Privilege** (Elevação de Privilégio) | Reutilização de sessão revogada ou expirada; acesso direto ao Bull Board ou PostgreSQL a partir do host ou rede pública. | Verificação de sessão contra banco em toda requisição autenticada (revogação instantânea + TTL 8h); isolamento de ferramentas administrativas (`Bull Board`, `Mailpit`) no profile Docker `tools` fora do stack padrão de produção; Port Guards ativos. |

---

## 3. Autenticação, Hashing `argon2id` & Gestão de Sessões

A camada de autenticação foi construída para eliminar classes inteiras de vulnerabilidades comuns em aplicações web modernas (como vazamento de JWT em `localStorage`, incapacidade de revogação imediata e *timing attacks* em rotas de bootstrap).

### 3.1 Hashing de Senhas com `argon2id`

Todas as senhas de operadores são processadas com **Argon2id** — algoritmo vencedor da *Password Hashing Competition (PHC)* que combina resistência contra ataques de canal lateral (*side-channel*, característica do Argon2i) e contra cracking acelerado por GPU/ASIC (*memory-hard*, característica do Argon2d).

- **Salt criptográfico único por usuário**: gerado via CSPRNG (`crypto.randomBytes`), impedindo ataques de *rainbow tables*.
- **Parâmetros calibrados**: custo de memória, iterações e paralelismo ajustados para o hardware alvo em Node.js 22, garantindo tempo de verificação imperceptível para humanos e proibitivo para força bruta em escala.
- **Zero armazenamento em texto claro**: a senha em texto plano existe apenas transitoriamente na pilha de execução durante o login/alteração e nunca é logada ou serializada.

### 3.2 Proteção do Fluxo de Setup Inicial com `timingSafeEqual`

Durante o provisionamento inicial de uma nova instância (criação do primeiro administrador), o sistema exige um token de setup fornecido via variável de ambiente.

- A comparação entre o token recebido na requisição e o token configurado é feita exclusivamente via **`crypto.timingSafeEqual`** sobre buffers normalizados (com proteção contra diferença de comprimento via hash prévio de tamanho fixo).
- Isso neutraliza ataques de temporização (*timing side-channel attacks*) que permitiriam inferir o token byte a byte medindo variações de microssegundos na resposta HTTP.
- Após a conclusão do setup inicial, a rota de bootstrap torna-se permanentemente inoperante enquanto houver conta administrativa ativa.

### 3.3 Sessões Stateful com Cookie `HttpOnly` + `SameSite=Lax` + Hash SHA-256

Em vez de armazenar tokens JWT em `localStorage` (vulnerável a XSS e difícil de revogar imediatamente), o Insta Vortex utiliza **sessões opacas de alta entropia** com validação server-side:

```mermaid
sequenceDiagram
    autonumber
    participant Browser as Navegador (apps/web)
    participant API as Fastify API (apps/api)
    participant DB as PostgreSQL 16

    Browser->>API: POST /api/auth/login (email + senha)
    API->>DB: Busca usuário por email
    API->>API: Verifica senha com argon2id
    API->>API: Gera sessionToken aleatório (256 bits CSPRNG)
    API->>API: Calcula tokenHash = SHA-256(sessionToken)
    API->>DB: INSERT sessions (tokenHash, userId, expiresAt = now + 8h)
    API-->>Browser: 200 OK + Set-Cookie (session=sessionToken, HttpOnly, SameSite=Lax, Path=/)

    Note over Browser,DB: Requisições Subsequentes (REST & SSE)
    Browser->>API: GET /api/profiles (Cookie enviado automaticamente)
    API->>API: Calcula SHA-256(cookie.session)
    API->>DB: SELECT session WHERE tokenHash = ? AND revokedAt IS NULL AND expiresAt > NOW()
    alt Sessão válida
        API-->>Browser: 200 OK (dados autorizados)
    else Sessão revogada ou expirada
        API-->>Browser: 401 Unauthorized (Cookie limpo)
    end
```

### Garantias do Modelo de Sessão

| Propriedade | Implementação | Benefício de Segurança |
| :--- | :--- | :--- |
| **Proteção contra XSS** | Cookie `HttpOnly` | Scripts JavaScript no navegador jamais conseguem ler o token de sessão |
| **Proteção contra CSRF** | `SameSite=Lax` + validação de origem | Impede envio indevido de cookies em requisições mutáveis cross-site |
| **Proteção em Dump de Banco** | Apenas **SHA-256** do token é persistido no PostgreSQL | Mesmo com leitura total da tabela `sessions`, um atacante não consegue forjar cookies válidos |
| **Janela de Exposição Limitada** | **Expiração rígida de 8 horas** | Reduz drasticamente o impacto de estações deixadas desbloqueadas |
| **Revogação Instantânea** | Marcação imediata de `revokedAt` (logout individual ou revogação global) | Encerra acesso em milissegundos, inclusive desconectando streams SSE ativos |
| **Higiene Automática** | Job de expurgo no `apps/worker` | Remove sessões expiradas e revogadas antigas conforme política de retenção |

---

---

## 4. Cofre Criptográfico AES-256-GCM em Repouso

O Insta Vortex manipula credenciais externas indispensáveis à operação — em especial credenciais de acesso a caixas **IMAP** e parâmetros de **conexões de rede/proxy**. Diferente das senhas de usuários da plataforma (que usam hash unidirecional `argon2id`), credenciais externas precisam ser recuperadas em tempo de execução pelo `apps/worker` para estabelecer conexões reais via `ImapFlow`.

Para proteger esses dados contra vazamentos de banco de dados ou backups comprometidos, toda a criptografia em repouso foi centralizada em `packages/domain`.

### 4.1 Especificação Criptográfica

| Parâmetro | Valor Adotado | Justificativa de Segurança |
| :--- | :--- | :--- |
| **Algoritmo** | **AES-256-GCM** (AEAD — *Authenticated Encryption with Associated Data*) | Garante simultaneamente **confidencialidade** (cifragem AES-256) e **integridade/autenticidade** (GMAC AuthTag), detectando qualquer adulteração no ciphertext. |
| **Tamanho da Chave** | **256 bits (32 bytes)** | Resistência criptográfica padrão industrial; injetada exclusivamente via variável de ambiente segura (`ENCRYPTION_KEY`), nunca gravada no PostgreSQL. |
| **IV / Nonce** | **96 bits (12 bytes)** gerados via `crypto.randomBytes(12)` por operação | Tamanho recomendado pelo NIST SP 800-38D para GCM; cada cifragem do mesmo texto claro gera um ciphertext completamente distinto (segurança semântica). |
| **Authentication Tag** | **128 bits (16 bytes)** | Impede ataques de *bit-flipping* ou substituição silenciosa de registros cifrados no banco. |
| **Envelope Versionado** | `v1:<iv_base64>:<tag_base64>:<ciphertext_base64>` | Permite identificação imediata da versão do algoritmo e suporta **rotação progressiva de chaves** (`v1` → `v2`) sem *downtime*. |

### 4.2 Fluxo de Cifragem, Armazenamento e Uso

```mermaid
sequenceDiagram
    autonumber
    participant UI as apps/web (Operador)
    participant API as apps/api
    participant Domain as packages/domain (AES-256-GCM)
    participant PG as PostgreSQL 16
    participant Worker as apps/worker (ImapFlow)

    UI->>API: POST /api/imap-accounts (host, port, user, secret)
    API->>Domain: encryptSecret(secret, MASTER_KEY)
    Domain->>Domain: Gera IV 12B aleatório + cifra AES-256-GCM + gera AuthTag 16B
    Domain-->>API: "v1:<iv>:<tag>:<ciphertext>"
    API->>PG: INSERT imap_accounts (encryptedSecret)
    API-->>UI: 201 Created (secret omitido/mascarado na resposta)

    Note over Worker,PG: Execução de Teste / Monitoramento IMAP
    Worker->>PG: SELECT encryptedSecret FROM imap_accounts
    Worker->>Domain: decryptSecret(encryptedSecret, MASTER_KEY)
    Domain->>Domain: Valida versão + verifica AuthTag + decifra em memória
    Domain-->>Worker: plaintext (escopo efêmero em memória)
    Worker->>Worker: Conecta via ImapFlow (TLS) e descarta referência após uso
```

### 4.3 Proteções Adicionais do Cofre

- **Falha Fechada (*Fail-Closed*)**: se a chave mestra estiver ausente, com tamanho inválido ou se a `AuthTag` falhar na verificação (indício de corrupção ou adulteração), o serviço aborta imediatamente a operação sem expor detalhes internos da falha criptográfica na resposta HTTP.
- **Imunidade a Vazamento em Respostas REST**: DTOs de serialização em `packages/contracts` excluem estruturalmente campos cifrados ou decifrados de credenciais em endpoints de listagem e detalhe.
- **Rotação Controlada de Chaves**: o formato versionado do envelope permite introduzir uma nova chave (`v2`), decifrar registros antigos com a chave `v1`, recifrá-los em lote para `v2` e aposentar a chave antiga de forma auditável.

---

## 5. Redação Automática de Segredos em Logs Estruturados (Pino)

Em sistemas distribuídos em produção, logs são frequentemente uma das maiores fontes acidentais de vazamento de segredos (cookies de sessão, cabeçalhos `Authorization`, senhas em payloads de erro ou credenciais IMAP).

O Insta Vortex configura o **Pino Logger** nativo do Fastify 4 (e dos processos `worker` e `device-bridge`) com **redação automática em nível de serialização** antes de qualquer byte ser escrito em `stdout`.

### Caminhos e Campos Redigidos Automaticamente

| Categoria | Padrões / Caminhos Redigidos | Valor Emitido no Log |
| :--- | :--- | :--- |
| **Headers HTTP** | `req.headers.authorization`, `req.headers.cookie`, `res.headers["set-cookie"]`, `req.headers["x-device-token"]`, `req.headers["x-setup-token"]` | `[REDACTED]` |
| **Autenticação & Contas** | `*.password`, `*.passwordHash`, `*.currentPassword`, `*.newPassword`, `*.setupToken`, `*.sessionToken` | `[REDACTED]` |
| **Credenciais Externas** | `*.imapPassword`, `*.proxyPassword`, `*.encryptedSecret`, `*.secret`, `*.apiKey`, `*.token` | `[REDACTED]` |
| **Payloads Sensíveis** | `body.password`, `body.credentials.*`, `err.config.headers.Authorization` | `[REDACTED]` |

### Boas Práticas Complementares de Logging

- **Correlação por `requestId` e `executionId`**: permite rastrear uma operação de ponta a ponta (Nginx → API → Outbox → BullMQ → Worker → Device Bridge) sem precisar logar o corpo bruto da requisição.
- **Sanitização de Erros de Bibliotecas Externas**: exceções disparadas por drivers de rede (`ImapFlow`, `ws`, `Prisma`) passam por um normalizador que extrai código de erro, mensagem segura e stack trace controlada, removendo objetos de conexão que possam conter credenciais em propriedades internas.

---

## 6. Defesa contra CSV Formula Injection & Validação Estrita de Entradas

O módulo de importação/exportação em massa (CSV/JSON) e o pipeline de upload de mídia constituem as maiores superfícies de entrada de dados não confiáveis da plataforma.

### 6.1 Parser RFC 4180 & Neutralização de *CSV Formula Injection*

Planilhas eletrônicas (Microsoft Excel, LibreOffice Calc, Google Sheets) interpretam células iniciadas por caracteres específicos como fórmulas executáveis, possibilitando ataques de **CSV Injection / DDE Injection** quando um operador abre um arquivo exportado.

O parser implementado em `packages/domain` aplica defesa bidirecional:

1. **Conformidade estrita RFC 4180**:
   - Suporte completo a campos delimitados por aspas duplas, escapes `""`, quebras de linha internas e normalização de BOM UTF-8.
   - Rejeição determinística de registros estruturalmente corrompidos (número incompatível de colunas, aspas não fechadas) com indicação exata do número da linha no preview.
2. **Neutralização de *Formula Injection***:
   - Qualquer valor textual cujo primeiro caractere significativo seja `=`, `+`, `-`, `@`, `\t` (tab) ou `\r` (carriage return) é sanitizado/neutralizado de forma segura antes da geração do CSV de exportação (e sinalizado/higienizado na ingestão), impedindo execução arbitrária em planilhas.
3. **Descarte Automático de Colunas Sensíveis**:
   - Cabeçalhos correspondentes a dados sensíveis proibidos (ex.: `cookie`, `cookies`, `session_id`, `session_token`, `access_token`, `refresh_token`, `private_key`, `secret_key`) são **descartados automaticamente** durante o parsing.
   - O operador recebe no preview um resumo transparente listando quais colunas foram ignoradas por política de segurança.
4. **Revalidação Server-Side no Commit**:
   - O estágio de `preview` serve apenas para feedback visual. Ao confirmar o `commit`, o servidor reexecuta integralmente o parsing, a validação de schema Zod (`packages/contracts`), a sanitização e a verificação de unicidade no PostgreSQL — eliminando ataques de adulteração do payload entre preview e commit (*TOCTOU / client-side tampering*).

### 6.2 Hardening de Upload de Mídia (`sharp`)

- **Limites Duplos de Tamanho**: bloqueio precoce no Nginx (`client_max_body_size 20m`) e validação redundante no `@fastify/multipart` antes de gravar em disco.
- **Validação de *Magic Bytes***: a extensão e o header `Content-Type` declarados pelo cliente nunca são confiados isoladamente; o binário é validado pela assinatura real do formato de imagem.
- **Proteção contra *Decompression Bombs***: o processamento via `sharp` no `apps/worker` aplica limite estrito de pixels de entrada (`limitInputPixels`), impedindo que um PNG/WebP malicioso de poucos kilobytes expanda para gigabytes de RAM ao ser decodificado.
- **Sanitização de Metadados**: todos os metadados EXIF, IPTC, XMP e coordenadas GPS são descartados na geração das miniaturas `300×300 WebP`.
- **Nomes de Arquivo Opacos**: arquivos gravados no volume utilizam UUID/hash controlado pelo servidor, eliminando qualquer vetor de *Path Traversal* (`../../etc/passwd`).

---

---

## 7. Isolamento de Rede, Governança de Portas Docker & Port Guards

Uma arquitetura segura de aplicação pode ser comprometida se serviços internos (PostgreSQL, Redis, Bull Board, Mailpit) forem expostos inadvertidamente em interfaces de rede públicas do host. O **Insta Vortex** aplica governança rigorosa de rede e portas tanto em produção quanto em ambientes de desenvolvimento e homologação.

### 7.1 Topologia de Rede Docker & Política de Exposição

| Serviço Docker | Rede Interna | Exposto no Host? | Política de Acesso |
| :--- | :---: | :---: | :--- |
| **`web` (Nginx)** | `vortex_net` | **Sim** (porta controlada) | Único ponto de entrada HTTP/SSE/WS para operadores |
| **`api` (Fastify 4)** | `vortex_net` | **Não** (produção) | Acessível exclusivamente via proxy reverso Nginx |
| **`worker` (BullMQ)** | `vortex_net` | **Não** | Sem servidor HTTP público; apenas consumo interno Redis/PG |
| **`device-bridge` (WS)** | `vortex_net` | Via proxy / porta controlada | Handshake WebSocket obrigatoriamente autenticado por token |
| **`postgres` (16.6 Alpine)** | `vortex_net` | **Não** (porta proibida no host) | Acessível apenas por `api`, `worker`, `migrate` e `backup` |
| **`redis`** | `vortex_net` | **Não** (porta proibida no host) | Acessível apenas por `api`, `worker` e `bull-board` (profile `tools`) |
| **`migrate`** | `vortex_net` | **Não** (efêmero) | Executa migrações Prisma e encerra imediatamente |
| **`backup`** | `vortex_net` | **Não** | Executa `pg_dump -Fc` interno e grava no volume de backups |
| **`bull-board` & `mailpit`** | `vortex_net` | **Apenas sob profile `tools`** | Desabilitados por padrão em produção; ativação explícita sob demanda |

### 7.2 Port Guards (Shell / PowerShell)

Os scripts de automação e validação pré-deploy incluem **Port Guards** automatizados (compatíveis com Windows PowerShell e Linux Shell) que:

1. Verificam o manifesto Docker Compose e os listeners ativos do host para garantir que **nenhuma porta proibida** (ex.: `5432` do PostgreSQL ou `6379` do Redis) seja exposta externamente em `0.0.0.0`.
2. Detectam conflitos de porta antes da subida do stack, falhando rapidamente (*fail-fast*) com diagnóstico claro em vez de subir serviços parcialmente degradados.
3. Validam que o profile `tools` (`Bull Board` e `Mailpit`) não esteja ativo em execuções marcadas como ambiente produtivo.

### 7.3 Hardening de Cabeçalhos no Nginx

O servidor Nginx em `apps/web` reforça a camada de borda com:

- `server_tokens off;` — oculta versão exata do Nginx nas respostas HTTP.
- `X-Content-Type-Options: nosniff` — impede *MIME-type sniffing* em uploads de mídia.
- `X-Frame-Options: DENY` — bloqueia ataques de *Clickjacking*.
- `Referrer-Policy: strict-origin-when-cross-origin` — evita vazamento de parâmetros internos em cabeçalhos `Referer`.
- `client_max_body_size 20m` — alinha exatamente o teto de upload ao limite do pipeline `sharp`.

---

## 8. Segurança da Ponte de Dispositivos (`device-bridge` WebSocket/ADB)

A ponte de dispositivos conecta a infraestrutura de servidor a aparelhos Android físicos (`mobile-proxy-app` em Kotlin / ADB), exigindo controles específicos contra sequestro de sessão, replay e execução concorrente não autorizada.

### Controles Implementados

1. **Autenticação Obrigatória por Token Dedicado**:
   - Cada dispositivo pareado possui um token exclusivo de alta entropia.
   - A validação ocorre antes de registrar o socket na tabela ativa de dispositivos; falhas retornam fechamento imediato com código WebSocket apropriado e log estruturado (com token redigido).
2. **Isolamento por `deviceId` (Despacho Serializado)**:
   - Comandos enviados a um dispositivo entram em fila estritamente serializada pertencente àquele `deviceId`, impedindo que comandos de sessões distintas interfiram entre si no mesmo aparelho.
3. **Fencing Tokens contra Replay e Reconexão Fantasma**:
   - Cada nova conexão autenticada recebe um `fencingToken` monotonicamente superior ao anterior.
   - Respostas ou eventos recebidos de um socket antigo com `fencingToken` defasado são rejeitados e auditados, eliminando condições de corrida e ataques de replay de frames.
4. **Validação Estrita de Frames via Zod (`packages/contracts`)**:
   - Todo frame JSON recebido pelo WebSocket é validado contra schemas estritos antes do processamento; payloads malformados ou acima do limite de tamanho são descartados imediatamente.
5. **Timeouts & Encerramento de Conexões Inativas**:
   - Mecanismo de *heartbeat* (`PING/PONG`) encerra automaticamente sockets sem resposta dentro da janela configurada, liberando recursos e marcando o aparelho como `OFFLINE`.

---

## 9. Retenção Automatizada de Dados & Conformidade

A minimização de dados é parte ativa da postura de segurança do Insta Vortex: dados transitórios não permanecem acumulados indefinidamente no banco ou nos volumes.

### Política de Retenção Automatizada (`apps/worker`)

| Classe de Dado | Mecanismo de Retenção | Objetivo de Segurança & Compliance |
| :--- | :--- | :--- |
| **Sessões Expiradas/Revogadas** | Expurgo periódico automático no `apps/worker` | Minimiza superfície histórica na tabela `sessions` após TTL de 8h |
| **Eventos de Replay SSE** | Janela deslizante de retenção configurável | Mantém histórico suficiente para reconexão e auditoria sem crescer indefinidamente |
| **Eventos de Outbox Publicados** | Limpeza periódica de registros com `publishedAt IS NOT NULL` | Mantém performance de índices e tamanho enxuto do banco |
| **Arquivos Temporários / Órfãos** | Rotina de integridade de volumes de mídia | Remove sobras de uploads interrompidos antes de consolidarem |
| **Backups `pg_dump -Fc`** | Rotação automática no container `backup` | Garante janelas de recuperação sem acúmulo ilimitado de dumps antigos |

---

## 10. Playbook de Resposta a Incidentes & Checklist de Hardening

### 10.1 Playbook Operacional de Resposta Rápida

| Incidente Potencial | Contenção Imediata | Erradicação & Recuperação |
| :--- | :--- | :--- |
| **Suspeita de comprometimento de conta de operador** | Acionar revogação instantânea de todas as sessões ativas do usuário (invalida imediatamente REST e SSE). | Rotacionar senha (novo hash `argon2id`), auditar logs Pino por `actorId` e `requestId`. |
| **Suspeita de exposição da `ENCRYPTION_KEY`** | Isolar ambiente e gerar nova chave mestra de 256 bits via CSPRNG. | Executar rotina de recifragem do cofre **AES-256-GCM** (`v1` → `v2`), rotacionar credenciais IMAP externas e invalidar chave antiga. |
| **Comprometimento de dispositivo Android pareado** | Revogar o token do dispositivo no painel administrativo (encerra socket no `device-bridge` imediatamente). | Emitir novo token após higienização do aparelho; revisar histórico de comandos executados pelo `deviceId`. |
| **Detecção de arquivo corrompido ou falha de volume** | Pausar execuções ativas via orquestrador cooperativo. | Executar auditoria de integridade de volumes e restaurar dump mais recente validado via `pg_restore -Fc`. |

### 10.2 Checklist de Hardening Verificado em Produção

- [x] **Hashing `argon2id`** ativo para todas as credenciais de operadores.
- [x] **Comparação `timingSafeEqual`** aplicada no token de setup inicial.
- [x] **Cookies `HttpOnly` + `SameSite=Lax`** com **hash SHA-256** no PostgreSQL, **TTL 8h** e **revogação instantânea**.
- [x] **Criptografia AES-256-GCM** centralizada em `packages/domain` com IV único de 96 bits e AuthTag de 128 bits.
- [x] **Redação automática Pino** validada em testes para headers, cookies, senhas e segredos IMAP.
- [x] **Parser CSV/JSON RFC 4180** com neutralização de *CSV Formula Injection*, descarte de colunas sensíveis e revalidação server-side no commit.
- [x] **Upload de mídia <= 20MB** com validação de *magic bytes*, remoção EXIF e `limitInputPixels` no `sharp`.
- [x] **Zero exposição de portas proibidas** (PostgreSQL e Redis estritamente isolados na rede interna Docker, validados por Port Guards).
- [x] **Profile `tools`** (`Bull Board` e `Mailpit`) desabilitado por padrão no stack produtivo.
- [x] **Cobertura de segurança em testes**: fluxos de autenticação, revogação de sessão, CSV injection e criptografia validados continuamente nas suítes **Vitest (88+)** e **Playwright E2E (18 cenários)**.

---

## 11. Arquitetura de Auditoria, Trilha de Eventos & Non-Repudiation

Para atender à dimensão **Repudiation** do modelo STRIDE e fornecer rastreabilidade operacional em produção, o **Insta Vortex** combina logs estruturados **Pino** com trilhas de eventos persistidas no PostgreSQL 16.

### 11.1 Taxonomia de Eventos Auditados

| Categoria | Evento | Metadados Capturados (Sem Segredos) |
| :--- | :--- | :--- |
| **Autenticação** | `auth.setup.completed`, `auth.login.succeeded`, `auth.login.failed` | `requestId`, `operatorId` (ou email normalizado), IP de origem, `userAgent`, motivo de falha |
| **Sessões** | `session.created`, `session.revoked`, `session.revoked_all`, `session.purged` | `sessionId`, `actorId`, `targetSessionId`, `expiresAt`, `reason` |
| **Perfis & Lotes** | `profiles.synthetic.generated`, `profiles.password.revealed`, `profiles.exported_csv` | `actorId`, `batchSize`, `profileId`, `filterSummary`, `timestamp` |
| **Importações** | `import.preview.executed`, `import.commit.completed` | `actorId`, `format` (CSV/JSON), `validRows`, `invalidRows`, `strippedSensitiveColumns` |
| **Credenciais & IMAP** | `imap.account.created`, `imap.account.updated`, `imap.connectivity.tested` | `actorId`, `accountId`, `host`, `port`, `resultStatus`, `latencyMs` (segredo nunca logado) |
| **Execuções** | `execution.created`, `execution.paused`, `execution.resumed`, `execution.cancelled`, `execution.recovered` | `executionId`, `actorId`, `fencingToken`, `totalItems`, `completedItems` |
| **Dispositivos** | `device.registered`, `device.connected`, `device.auth_failed`, `device.token.revoked` | `deviceId`, `sessionId`, `fencingToken`, `reason` (token sempre `[REDACTED]`) |

### 11.2 Correlação Distribuída

Cada requisição HTTP que entra pelo Nginx recebe um `requestId` propagado ao Fastify 4, aos registros do Transactional Outbox, aos jobs do BullMQ 5 e aos logs do `apps/worker` e `apps/device-bridge`. Isso permite reconstruir a linha do tempo exata de qualquer operação sem expor conteúdo confidencial.

---

## 12. Ciclo de Vida de Chaves Criptográficas & Rotação Zero-Downtime

A criptografia **AES-256-GCM** centralizada em `packages/domain` foi projetada desde o início para suportar **rotação controlada de chaves** sem indisponibilidade da plataforma.

### 12.1 Estágios do Ciclo de Vida da Chave

1. **Geração**: chave simétrica de 256 bits (32 bytes) gerada exclusivamente via CSPRNG criptograficamente seguro fora do repositório de código.
2. **Injeção em Runtime**: fornecida apenas por variáveis de ambiente aos containers `api` e `worker`; nunca gravada em imagens Docker, arquivos versionados ou tabelas do PostgreSQL.
3. **Envelope Versionado**: cada registro cifrado armazena o identificador de versão da chave (`v1:<iv>:<tag>:<ciphertext>`), desacoplando o formato persistido de uma única chave fixa.
4. **Rotação Progressiva (`v1` → `v2`)**:
   - Introduz-se a nova chave (`v2`) como chave ativa para novas cifragens, mantendo `v1` em modo somente-leitura para decifragem.
   - Executa-se uma rotina idempotente em lote que lê registros `v1`, valida a `AuthTag`, decifra em memória, recifra com novo IV aleatório sob `v2` e atualiza atomicamente no PostgreSQL.
   - Após confirmar 0 registros remanescentes em `v1`, a chave antiga é removida do ambiente e destruída com segurança.

```mermaid
flowchart LR
    V1["Estado Inicial: Somente Chave v1 Ativa"]
    Dual["Janela Dual: Cifra com v2 / Decifra v1 e v2"]
    Reenc["Job Idempotente de Recifragem v1 -> v2"]
    Verify["Verificação SQL: 0 registros com prefixo v1:"]
    Retire["Remoção e Revogação Definitiva da Chave v1"]

    V1 --> Dual --> Reenc --> Verify --> Retire
```

---

## 13. Segurança de Cadeia de Suprimentos (Supply Chain) & Hardening de Containers

Além da segurança em nível de aplicação, o processo de build e empacotamento do **Insta Vortex** aplica controles rigorosos contra vulnerabilidades de cadeia de suprimentos e escalação de privilégio em containers.

### Controles de Build & Empacotamento Docker

| Controle | Implementação | Benefício de Segurança |
| :--- | :--- | :--- |
| **Lockfile Determinístico** | `pnpm-lock.yaml` com `--frozen-lockfile` nos Dockerfiles | Impede instalação silenciosa de versões não auditadas de dependências transitivas |
| **Multi-Stage Dockerfiles** | Separação estrita entre estágio de compilação (TypeScript/Vite/Prisma) e estágio de runtime | Imagens finais enxutas, sem código-fonte desnecessário, compiladores ou `devDependencies` |
| **Imagens Base Mínimas** | `postgres:16.6-alpine`, `redis:alpine`, Node.js 22 slim/alpine | Reduz drasticamente o número de binários do sistema operacional e CVEs potenciais |
| **Princípio do Menor Privilégio** | Processos de aplicação executados sob usuário não-root dedicado no container | Limita impacto lateral caso ocorra comprometimento em nível de processo |
| **Separação do Container `migrate`** | Migrações DDL executam em container efêmero dedicado | Reduz privilégios necessários em runtime contínuo e garante determinismo na evolução do schema |
| **Isolamento de Ferramentas (`tools`)** | `Bull Board` e `Mailpit` isolados em Docker Compose profile separado | Evita que interfaces de depuração e sandbox de e-mail subam acidentalmente em produção |

---

---

## 14. Matriz de Testes de Segurança Automatizados (Vitest + Playwright)

No **Insta Vortex**, os controles de segurança não são apenas especificações em papel — eles são **verificados continuamente por testes automatizados** em toda evolução da plataforma.

### 14.1 Mapeamento Controle de Segurança → Prova Automatizada

| Controle de Segurança | Camada de Teste | Cenários Verificados Automaticamente |
| :--- | :---: | :--- |
| **Hashing `argon2id`** | Vitest (`apps/api`) | Confirma que senhas são armazenadas como hash `argon2id` válido, que dois hashes da mesma senha diferem (salt único) e que senhas incorretas são rejeitadas |
| **Setup Token (`timingSafeEqual`)** | Vitest (`apps/api`) | Valida aceitação com token exato, rejeição com token inválido ou de comprimento divergente, e bloqueio da rota após bootstrap concluído |
| **Cookies `HttpOnly` + `SameSite=Lax` + SHA-256** | Vitest + Playwright E2E | Verifica flags `HttpOnly` e `SameSite=Lax` no `Set-Cookie`, confirma que o token bruto nunca é persistido no banco (apenas SHA-256) e que `document.cookie` não expõe o token |
| **Revogação Instantânea & Expiração 8h** | Vitest + Playwright E2E | Revoga sessão ativa e comprova bloqueio imediato (`401`) na requisição seguinte e encerramento do stream SSE |
| **Cofre `AES-256-GCM`** | Vitest (`packages/domain`) | Confirma round-trip cifragem/decifragem, unicidade de IV para o mesmo plaintext, rejeição imediata quando 1 bit do ciphertext, IV ou `AuthTag` é adulterado |
| **Redação Automática Pino** | Vitest (`apps/api`) | Serializa objetos contendo cookies, `Authorization`, `password` e `imapPassword` e confirma substituição estrita por `[REDACTED]` |
| **CSV Formula Injection & RFC 4180** | Vitest (`packages/domain`) + Playwright | Testa células iniciadas por `=`, `+`, `-`, `@`, `\t`, `\r`, campos com aspas/quebras de linha e confirma neutralização segura |
| **Descarte de Colunas Sensíveis** | Vitest + Playwright E2E | Envia CSV contendo colunas proibidas (ex.: cookies/tokens) e comprova descarte automático antes da persistência com aviso no preview |
| **Revalidação Server-Side no Commit** | Vitest (`apps/api`) | Simula adulteração do payload entre o preview e o commit e comprova rejeição estrita pelo servidor |
| **Senhas Sintéticas Mascaradas** | Playwright E2E | Confirma que senhas geradas em massa iniciam mascaradas na UI e só são exibidas após ação explícita de revelação |
| **Fencing Tokens & Leases** | Vitest (`apps/api`) | Simula escrita tardia com `fencingToken` inferior ao atual e comprova rejeição atômica sem corrupção de estado |

---

## 15. Guia de Governança para Operadores & Administração Segura

A segurança operacional contínua da plataforma depende da combinação entre controles técnicos automatizados e boas práticas disciplinares por parte dos administradores do ambiente.

### 15.1 Gestão Segura de Variáveis de Ambiente & Segredos

1. **Nunca versionar `.env` de produção**: arquivos de ambiente reais existem exclusivamente no servidor de destino com permissões restritas de leitura (`chmod 600` em Linux / ACL restrita em Windows).
2. **Separação Física entre Backup e Chave Mestra**: o volume de dumps `pg_dump -Fc` e a `ENCRYPTION_KEY` (AES-256-GCM) devem ser armazenados em locais independentes. Um backup comprometido sem a chave mestra não expõe credenciais IMAP ou de rede.
3. **Rotação Programada de Credenciais**: recomenda-se rotação periódica de senhas administrativas, tokens de dispositivos Android (`device-bridge`) e, quando aplicável, da chave mestra do cofre criptográfico via envelope versionado (`v1` → `v2`).

### 15.2 Operação Segura do Profile `tools`

- Os containers **`bull-board`** e **`mailpit`** existem exclusivamente sob o profile Docker **`tools`**.
- Em produção, o stack deve operar sempre sem o profile `tools` ativo.
- Caso a engenharia precise inspecionar filas no Bull Board durante um diagnóstico emergencial, a exposição deve ocorrer somente via túnel SSH autenticado (`localhost`) e o profile deve ser desativado imediatamente após o diagnóstico.

### 15.3 Gestão de Dispositivos Android (`device-bridge`)

- **Provisionamento Individual**: cada aparelho físico Android (`mobile-proxy-app`) recebe seu próprio token exclusivo; jamais reutilizar o mesmo token em múltiplos aparelhos.
- **Revogação Imediata**: em caso de perda, manutenção física ou substituição de um aparelho, revogar o token imediatamente no painel administrativo (disparando o frame `REVOKE` e encerrando a conexão ativa no `device-bridge`).
- **Auditoria de Conectividade**: monitorar tentativas repetidas de `device.auth_failed` nos logs estruturados Pino como indicador precoce de token inválido ou tentativa de acesso não autorizado.

---

## 16. Matriz de Risco Residual & Controles Compensatórios

Nenhum sistema complexo possui risco zero. A tabela abaixo documenta os riscos residuais conhecidos e os controles compensatórios que os mantêm dentro de níveis aceitáveis para operação em produção:

| Risco Residual | Probabilidade | Impacto | Controle Compensatório Ativo |
| :--- | :---: | :---: | :--- |
| **Comprometimento do host Docker (acesso root ao servidor)** | Baixa | Crítico | Hardening do SO host, containers não-root, portas internas fechadas via Port Guards, backups externos validados |
| **Estação de operador deixada desbloqueada** | Média | Médio | Expiração rígida de sessão em **8 horas**, revogação instantânea remota e mascaramento padrão de senhas sintéticas |
| **Indisponibilidade de provedor IMAP externo** | Média | Baixo | Timeouts estritos no `ImapFlow`, classificação granular de erros e isolamento no `apps/worker` sem afetar a API |
| **Ataque de volume (DDoS) na borda pública** | Média | Médio | Limites `client_max_body_size 20m` no Nginx, validação precoce de payload e recomendação de firewall/WAF na borda da rede do cliente |
| **Perda acidental da `ENCRYPTION_KEY`** | Baixa | Alto | Procedimento documentado de custódia em cofre de segredos offline separado dos volumes Docker |

---

## 17. Declaração Formal de Conformidade NDA & Limites de Divulgação

Este documento, em conjunto com [README.md](../README.md), [docs/ARCHITECTURE.md](./ARCHITECTURE.md) e [LICENSE-NDA.md](../LICENSE-NDA.md), constitui a documentação pública autorizada de portfólio técnico do projeto **Insta Vortex**.

- **Conformidade Integral**: todos os detalhes aqui descritos refletem fielmente as práticas de engenharia e segurança implementadas pelo autor em regime freelance, respeitando rigorosamente o **Acordo de Confidencialidade (NDA)**.
- **Zero Exposição de Ativos Privados**: não há divulgação de código-fonte proprietário, endpoints privados sensíveis, domínios de produção, chaves, credenciais, cookies ou dados de contas reais.
- **Evolução Contínua**: conforme novas melhorias de segurança, observabilidade e hardening são incorporadas no ciclo ativo de manutenção evolutiva do projeto, esta documentação é atualizada mantendo o mesmo padrão de sanitização NDA.

---

## 18. Análise Completa OWASP Top 10 & ASVS Aplicada ao Insta Vortex

Para validar que nenhuma classe crítica de vulnerabilidade web ou distribuída foi negligenciada, a arquitetura de segurança do **Insta Vortex** foi continuamente auditada contra o **OWASP Top 10** e os controles essenciais do **OWASP ASVS**.

### Matriz de Conformidade OWASP Top 10

| Categoria OWASP | Risco Aplicável ao Domínio | Controles Concretos no Insta Vortex |
| :--- | :--- | :--- |
| **A01: Broken Access Control** | Acesso não autorizado a rotas REST, SSE ou comandos de dispositivos; uso de sessão revogada. | Todas as 69+ rotas protegidas validam sessão no PostgreSQL (`SHA-256`, `revokedAt IS NULL`, `expiresAt > NOW()`); revogação instantânea encerra REST e SSE; `device-bridge` exige token dedicado por `deviceId`. |
| **A02: Cryptographic Failures** | Exposição de senhas de operadores, tokens de sessão ou credenciais IMAP/rede em dumps de banco ou backups. | Senhas de operadores com **`argon2id`**; sessões armazenadas apenas como hash **SHA-256**; credenciais externas cifradas com **AES-256-GCM** (`packages/domain`, IV 96 bits único, AuthTag 128 bits, chave fora do banco). |
| **A03: Injection** | SQL Injection, CSV Formula Injection em planilhas exportadas/importadas, XSS via payloads de perfil ou biografia. | Consultas parametrizadas via **Prisma ORM 6**; validação estrita **Zod** (`packages/contracts`); parser **RFC 4180** com neutralização de *CSV Formula Injection*; escape automático no React 18; cookies `HttpOnly`. |
| **A04: Insecure Design** | *Dual-write* corrompendo estado; *split-brain* em workers/dispositivos; confiança cega em preview do cliente. | **Transactional Outbox Pattern**; **Fencing Tokens** monotonicamente crescentes; **revalidação server-side obrigatória no commit** de importações; filas serializadas por `deviceId`. |
| **A05: Security Misconfiguration** | Exposição de PostgreSQL/Redis no host; Bull Board aberto em produção; limites de upload inconsistentes; banners de versão. | **Port Guards** (PowerShell/Shell) bloqueando portas proibidas; `Bull Board` e `Mailpit` isolados no profile Docker `tools`; `server_tokens off` e headers de hardening no Nginx; `client_max_body_size 20m`. |
| **A06: Vulnerable and Outdated Components** | Dependências transitivas não auditadas ou runtimes obsoletos. | **Node.js 22 LTS**, **PostgreSQL 16.6 Alpine**, **Fastify 4**, **Prisma 6**, **React 18**, **Vite 6**; lockfile travado (`pnpm-lock.yaml --frozen-lockfile`) em builds multi-stage. |
| **A07: Identification & Authentication Failures** | Força bruta, *timing attacks* no setup inicial, roubo de JWT em `localStorage`, sessões eternas. | `argon2id` *memory-hard*; **`crypto.timingSafeEqual`** no token de setup; cookies opacos **`HttpOnly` + `SameSite=Lax`** (zero tokens em `localStorage`); **TTL rígido de 8h** e expurgo automático no `worker`. |
| **A08: Software and Data Integrity Failures** | Adulteração de ciphertext no banco; arquivos de mídia corrompidos ou falsificados; payloads alterados entre preview e commit. | Verificação obrigatória de **AuthTag (AES-256-GCM)**; validação de *magic bytes* e hashes **SHA-256** no pipeline `sharp` com auditoria periódica de volumes; revalidação server-side no commit. |
| **A09: Security Logging & Monitoring Failures** | Falta de rastreabilidade de incidentes ou vazamento acidental de segredos nos logs. | Logs JSON estruturados **Pino** com `requestId`/`executionId`/`fencingToken` e **redação automática** de cookies, headers `Authorization`, senhas e credenciais IMAP; eventos persistidos no PostgreSQL. |
| **A10: Server-Side Request Forgery (SSRF)** | Abuso do módulo de teste de conectividade IMAP/rede para escanear serviços internos da rede Docker. | Validação estrita de schemas Zod para hosts/portas de destino, isolamento de execução no `apps/worker`, timeouts rígidos no `ImapFlow` e governança de rede interna Docker. |

---

## 19. Segurança de Transporte, Borda HTTP, SSE & WebSocket

### 19.1 Hardening da Borda Nginx (`apps/web`)

A camada Nginx funciona como o único ponto de terminação HTTP exposto da plataforma, aplicando controles defensivos consistentes antes que qualquer requisição alcance o Fastify 4 ou o `device-bridge`:

- **Política de Tamanho & Timeout**: `client_max_body_size 20m` alinhado ao limite do pipeline `sharp`; timeouts diferenciados para rotas REST rápidas vs rotas SSE/WebSocket de longa duração.
- **Cabeçalhos Defensivos**: `server_tokens off`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` e `Referrer-Policy: strict-origin-when-cross-origin`.
- **Resolução Dinâmica Segura**: `resolver 127.0.0.11 valid=10s ipv6=off` restringindo a resolução de nomes internos exclusivamente ao DNS embutido do Docker Engine, sem vazamento de consultas internas.
- **Same-Origin Proxy**: ao servir a SPA e encaminhar `/api/*` e `/events` sob a mesma origem, o navegador aplica rigorosamente `SameSite=Lax` sem necessidade de políticas CORS permissivas (`Access-Control-Allow-Origin: *`).

### 19.2 Proteção de Canais Persistentes (SSE & WebSocket)

| Canal | Ameaça Específica | Proteção Aplicada |
| :--- | :--- | :--- |
| **Server-Sent Events (`/api/events/stream`)** | Permanência de stream aberto após revogação de sessão; ataque de exaustão de conexões; vazamento de eventos entre sessões. | Autenticação obrigatória por cookie `HttpOnly` + hash SHA-256; encerramento ativo em revogação de sessão; heartbeats periódicos com detecção de socket morto; `Last-Event-ID` validado como inteiro positivo estrito. |
| **WebSocket (`device-bridge` / `/ws/devices`)** | Cross-Site WebSocket Hijacking (CSWSH); replay de frames de sessão antiga; *flood* de payloads gigantes. | Autenticação explícita por token exclusivo de dispositivo (independente de cookies do navegador); validação Zod de cada frame; limite máximo de payload por mensagem; **Fencing Tokens** rejeitando frames de sessões destituídas. |

---

## 20. Protocolo de Prevenção de Vazamento de Dados (DLP) em 5 Vetores

O **Insta Vortex** aplica prevenção estrutural contra vazamento acidental de dados sensíveis (*Data Loss Prevention*) em todos os cinco pontos onde informações entram ou saem da plataforma:

```mermaid
flowchart TD
    V1["Vetor 1: Interface Web (UI)"] --> C1["Senhas sintéticas mascaradas por padrão; revelação explícita auditada; zero tokens em localStorage"]
    V2["Vetor 2: Respostas REST (API)"] --> C2["DTOs Zod em packages/contracts excluem passwordHash, tokenHash e encryptedSecret"]
    V3["Vetor 3: Logs de Produção"] --> C3["Pino Redaction substitui cookies, Authorization, senhas e tokens por [REDACTED]"]
    V4["Vetor 4: Import/Export CSV"] --> C4["Descarte automático de colunas sensíveis na entrada + anti CSV Formula Injection na saída"]
    V5["Vetor 5: Backups & Volumes"] --> C5["pg_dump -Fc contém apenas AES-256-GCM + hashes; ENCRYPTION_KEY isolada fora do volume"]
```

### Resumo das Garantias de DLP

1. **Na Interface (`apps/web`)**: operadores conseguem trabalhar em ambientes compartilhados ou gravações de tela sem expor credenciais sintéticas ou senhas IMAP em texto claro.
2. **Na Camada de API (`apps/api`)**: mesmo que uma nova rota liste entidades inteiras, a serialização orientada a contratos impede que campos internos sensíveis do Prisma vazem no JSON de resposta.
3. **Nos Logs (`Pino`)**: ferramentas de agregação de logs e consoles Docker recebem telemetria rica para diagnóstico sem nunca armazenar cookies de sessão ou segredos.
4. **Nos Arquivos Trocados (`CSV/JSON` & Mídia)**: colunas sensíveis são descartadas na entrada, fórmulas são neutralizadas na saída e metadados EXIF/GPS são removidos das imagens pelo `sharp`.
5. **Na Continuidade de Dados (`backup`)**: o fluxo `pg_dump -Fc` + `pg_restore` preserva integralmente o isolamento criptográfico — restaurar o banco sem a chave mestra mantém todas as credenciais externas matematicamente ilegíveis.

---

## 21. Análise de Casos de Borda de Segurança (Edge Cases & Falhas Controladas)

A robustez real de uma arquitetura de segurança é medida nos **casos de borda** — momentos em que fluxos concorrentes, erros de rede ou tentativas de manipulação colidem com o caminho feliz. Abaixo estão 8 cenários críticos formalmente tratados no **Insta Vortex**:

### Caso 1 — Revogação de Sessão Enquanto um Stream SSE Está Aberto
- **Cenário**: Um operador tem o dashboard aberto com stream SSE ativo em uma estação, e um administrador (ou o próprio usuário em outro dispositivo) aciona a revogação instantânea da sessão.
- **Comportamento Seguro**:
  1. A sessão é marcada com `revokedAt = NOW()` no PostgreSQL 16.
  2. O gerenciador de streams SSE em `apps/api` encerra ativamente todas as conexões associadas àquela sessão revogada.
  3. Se o cliente tentar reconectar usando o cookie antigo, o `auth-guard` rejeita imediatamente com `401 Unauthorized` e limpa o cookie no navegador.

### Caso 2 — Tentativa de Reutilização da Rota de Setup Após Bootstrap
- **Cenário**: Um atacante tenta invocar o endpoint de provisionamento inicial após o sistema já estar em produção, mesmo tentando adivinhar o `SETUP_TOKEN`.
- **Comportamento Seguro**:
  1. A rota verifica primeiramente se já existe administrador provisionado no banco e retorna erro de estado bloqueado (`403` / `409`).
  2. Enquanto o bootstrap está aberto, a validação do token usa exclusivamente `crypto.timingSafeEqual`, eliminando vazamento por tempo de resposta.

### Caso 3 — Adulteração de Payload Entre `Preview` e `Commit` na Importação CSV/JSON
- **Cenário**: Um cliente malicioso (ou proxy interceptador) altera o payload JSON após o preview bem-sucedido, injetando fórmulas CSV (`=CMD|...`), colunas sensíveis (`cookie`, `session_token`) ou tipos inválidos diretamente no endpoint `/commit`.
- **Comportamento Seguro**:
  1. O servidor **jamais confia no resultado do preview**.
  2. O endpoint de commit reexecuta o parser RFC 4180, o filtro de descarte de colunas sensíveis, a neutralização de *CSV Formula Injection* e a validação completa Zod antes de iniciar a transação no PostgreSQL.

### Caso 4 — Cookie de Sessão Truncado, Corrompido ou Forjado
- **Cenário**: Um atacante envia um valor arbitrário no cookie de sessão tentando provocar exceção não tratada ou *bypass*.
- **Comportamento Seguro**:
  1. O middleware calcula `SHA-256` sobre o valor recebido (sem executar `JSON.parse` nem decodificação insegura) e realiza lookup parametrizado via Prisma 6.
  2. Nenhum registro correspondente é encontrado → resposta uniforme `401 Unauthorized`, sem revelar se o token expirou, foi revogado ou nunca existiu (*zero user/session enumeration*).

### Caso 5 — Adulteração de 1 Bit no Ciphertext AES-256-GCM no Banco
- **Cenário**: Um registro cifrado na tabela `imap_accounts` sofre corrupção de disco ou adulteração deliberada.
- **Comportamento Seguro**:
  1. Ao decifrar em `packages/domain`, a verificação da `AuthTag` de 128 bits falha imediatamente antes de retornar qualquer byte de plaintext.
  2. A operação aborta em modo *fail-closed*, registra alerta estruturado nos logs Pino (sem expor dados da chave) e marca a conta para auditoria operacional.

### Caso 6 — Reconexão de Dispositivo Android com Token Revogado
- **Cenário**: Um aparelho físico foi removido da operação e teve seu token revogado, mas o app `mobile-proxy-app` continua tentando reconectar em loop.
- **Comportamento Seguro**:
  1. O handshake `AUTH` no `apps/device-bridge` rejeita a conexão antes de alocar fila ou atualizar status para `ONLINE`.
  2. O evento `device.auth_failed` é registrado no Pino (com token `[REDACTED]`), permitindo detecção rápida de tentativas persistentes.

### Caso 7 — Adulteração de Cursor de Paginação (`Base64URL`)
- **Cenário**: Um usuário modifica manualmente o parâmetro `cursor` na query string tentando injetar datas inválidas ou manipular a cláusula `WHERE` da paginação.
- **Comportamento Seguro**:
  1. O decodificador em `packages/domain` valida a estrutura JSON decodificada contra um schema Zod estrito (`createdAt` ISO válido + `id` UUID válido).
  2. Qualquer cursor malformado resulta em `400 Bad Request` determinístico antes de tocar o PostgreSQL 16.

### Caso 8 — Upload de Arquivo Falso (Extensão `.jpg` Contendo Script ou Image Bomb)
- **Cenário**: Um atacante renomeia um arquivo executável/HTML para `.jpg` ou envia um PNG de dimensões absurdas (ex.: 100.000×100.000 pixels) para esgotar a RAM do servidor.
- **Comportamento Seguro**:
  1. A API valida tamanho (<= 20MB) e *magic bytes* reais do arquivo antes de enfileirar.
  2. O `apps/worker` processa o arquivo com `sharp` sob `limitInputPixels` estrito, rejeitando *decompression bombs* e removendo todos os metadados EXIF na geração da miniatura `300×300 WebP`.

---

## 22. Especificação de Validação de Entrada & Sanitização por Módulo

Todos os 9 módulos aplicam validação em múltiplas camadas (*Client-side UX via React Hook Form + Zod* e *Server-side Enforcement via Fastify + `packages/contracts`*):

| Módulo | Superfície de Entrada | Regras Estritas Aplicadas |
| :--- | :--- | :--- |
| **1. Painel Analítico** | Query params de janela temporal e filtros | Enums fechados e intervalos de data validados por Zod; zero interpolação SQL |
| **2. Gestão de Perfis** | CRUD, tags, busca, cursor, exportação CSV | Limites de tamanho de string, normalização de tags, validação de cursor Base64URL, neutralização anti-formula injection na exportação |
| **3. Geradores Sintéticos** | Quantidade de lote, prefixos, padrões | Teto máximo por requisição para evitar DoS; caracteres permitidos validados; senhas nunca expostas em listagens padrão |
| **4. Importação CSV/JSON** | Arquivo até teto configurado, delimitador, opções de commit | Parser RFC 4180, anti-formula injection, descarte automático de colunas sensíveis, revalidação integral no commit |
| **5. Pipeline de Mídia** | Multipart form-data (<= 20MB) | `client_max_body_size 20m` no Nginx, validação de *magic bytes*, nomes UUID opacos (anti *Path Traversal*), `limitInputPixels` e strip EXIF no `sharp` |
| **6. Templates de Biografia** | Corpo do template e variáveis de prévia | Limite de caracteres, parser determinístico de placeholders `{{...}}` sem uso de `eval` ou execução dinâmica de código |
| **7. Orquestrador de Execuções** | IDs de alvo, parâmetros de lote, ações pause/resume/cancel | Validação de transição na máquina de estados + verificação de *Fencing Token* |
| **8. Monitoramento IMAP** | Host, porta, TLS, usuário e segredo | Validação de porta numérica e formato de host, cifragem imediata **AES-256-GCM**, redação Pino e timeouts estritos no `ImapFlow` |
| **9. Ponte de Dispositivos** | Handshake WS, frames JSON e comandos ADB | Autenticação por token no `AUTH`, validação Zod de todo frame, limite de payload WS e verificação de `fencingToken` |

---

## 23. Auditoria de Segurança no Ciclo de Vida (SDLC) & Controles de Deploy

No ciclo de **manutenção evolutiva contínua** do Insta Vortex, cada release segue um portão de qualidade e segurança (*Security & Quality Gate*) antes de ser promovida para produção:

### Gate 1 — Pré-Merge (Desenvolvimento & Revisão)
- [x] Compilação TypeScript 5.7 estrita sem erros nos **7 workspaces** do monorepo `pnpm`.
- [x] Execução integral dos **88+ testes Vitest** (`packages/domain` e `apps/api`), incluindo todos os testes de criptografia AES-256-GCM, `argon2id`, `timingSafeEqual`, RFC 4180, anti-formula injection e redação Pino.
- [x] Revisão de fronteiras de workspace garantindo que nenhum módulo de servidor/criptografia vaze para `apps/web`.

### Gate 2 — Pré-Release (Integração Containerizada)
- [x] Build limpo dos Dockerfiles multi-stage com `pnpm --frozen-lockfile` e usuários não-root.
- [x] Execução dos **Port Guards** confirmando zero portas proibidas expostas no host.
- [x] Execução integral dos **18 cenários Playwright E2E** contra o stack containerizado (incluindo login, revogação instantânea de sessão, geração em massa, importação CSV/JSON e SSE ao vivo).

### Gate 3 — Pós-Deploy & Operação Contínua
- [x] Verificação de healthchecks (`api`, `worker`, `device-bridge`, `postgres`, `redis`, `web`).
- [x] Confirmação nos logs Pino de ausência de campos sensíveis não redigidos e de boot limpo do reconciliador do `worker`.
- [x] Execução agendada do serviço `backup` (`pg_dump -Fc`) e validação periódica de restauração real via `pg_restore`.

---

## 24. Especificação Técnica do Modelo de Sessões & Comparativo Arquitetural

A escolha de **sessões stateful opacas via cookie `HttpOnly` + `SameSite=Lax` com hash SHA-256 no PostgreSQL 16** (em vez de JWT stateless em `localStorage`) foi uma decisão deliberada de segurança voltada para ambientes operacionais críticos.

### 24.1 Anatomia dos Atributos do Cookie de Sessão

| Atributo | Configuração | Proteção Conferida |
| :--- | :--- | :--- |
| **`HttpOnly`** | Ativado (`true`) | Bloqueia leitura do token via `document.cookie`, mitigando exfiltração de sessão em cenários de XSS |
| **`SameSite`** | `Lax` | Bloqueia envio automático do cookie em requisições mutáveis cross-site (`POST`/`PUT`/`PATCH`/`DELETE`), mitigando CSRF |
| **`Secure`** | Ativado em HTTPS/Produção | Garante que o cookie trafegue exclusivamente sobre conexões cifradas TLS |
| **`Path`** | `/` | Escopo controlado sob proxy reverso same-origin (Nginx) |
| **`Max-Age` / Expiração** | **8 horas** (alinhado a `sessions.expiresAt` no banco) | Impõe janela máxima estrita tanto no navegador quanto no servidor (fonte de verdade) |

### 24.2 Por que Sessões Opacas + SHA-256 vs JWT em `localStorage`?

| Critério de Segurança | JWT em `localStorage` | Sessão Opaca `HttpOnly` + SHA-256 (Insta Vortex) |
| :--- | :--- | :--- |
| **Exposição a XSS** | Alta — qualquer script consegue ler `localStorage` | **Mitigada** — inacessível via JavaScript (`HttpOnly`) |
| **Revogação Instantânea** | Complexa (exige blocklist que anula vantagem stateless) | **Nativa e imediata** — `UPDATE sessions SET revoked_at = NOW()` |
| **Encerramento de SSE Ativo** | Requer validação paralela e sincronização de expiração | **Imediato** — revogação derruba o stream SSE associado |
| **Impacto de Dump de Banco** | Chave de assinatura vazada compromete todos os tokens | **Zero forja de sessão** — banco guarda apenas `SHA-256(token)` |
| **Auditoria de Sessões Ativas** | Não rastreia sessões individuais sem estado no banco | **Completa** — operador visualiza e revoga sessões específicas |

---

## 25. Criptografia Aplicada (`packages/domain`) — Invariantes & Vetores Negativos

### 25.1 Justificativa da Escolha de `argon2id` para Senhas de Operadores

| Algoritmo | Resistência a GPU/ASIC (*Memory-Hard*) | Resistência a *Side-Channel* | Decisão no Insta Vortex |
| :--- | :---: | :---: | :--- |
| `PBKDF2-SHA256` | Baixa | Alta | Descartado (vulnerável a aceleração GPU/ASIC) |
| `bcrypt` | Moderada (limite de 72 bytes) | Alta | Descartado (truncamento silencioso > 72 bytes e menor custo de memória) |
| `scrypt` | Alta | Moderada | Alternativa válida, porém superada pelo padrão PHC |
| **`argon2id`** | **Muito Alta** | **Alta** | **Adotado** — padrão moderno recomendado pela OWASP para hashing de senhas |

### 25.2 Vetores de Teste Negativos Validados Continuamente no Vitest

A suíte de segurança em `packages/domain` e `apps/api` comprova não apenas que a criptografia funciona no caso feliz, mas que **falha de forma fechada (*fail-closed*)** diante de qualquer anomalia:

| # | Vetor de Teste Negativo | Resultado Exigido e Comprovado |
| :-: | :--- | :--- |
| 1 | Alteração de 1 bit no `ciphertext` AES-256-GCM | Exceção imediata por falha de verificação da `AuthTag` |
| 2 | Alteração de 1 bit na `AuthTag` (128 bits) | Exceção imediata; zero bytes de plaintext retornados |
| 3 | Alteração de 1 bit no `IV` (96 bits) | Exceção imediata por falha de autenticidade |
| 4 | Tentativa de decifrar com chave mestra diferente | Falha determinística sem vazamento de informação parcial |
| 5 | Cifragem repetida do mesmo plaintext duas vezes | Gera dois envelopes completamente distintos (IVs únicos via CSPRNG) |
| 6 | Envelope com prefixo de versão desconhecido (ex.: `v99:...`) | Rejeição imediata por versão não suportada |
| 7 | `ENCRYPTION_KEY` com tamanho incorreto (< 32 bytes) | Boot abortado em modo *fail-fast* antes de abrir rotas |
| 8 | `SETUP_TOKEN` com comprimento diferente do esperado | Comparação segura via `timingSafeEqual` sem exceção de tamanho vazando informação |
| 9 | Célula CSV iniciada por `=HYPERLINK(...)`, `+cmd`, `-2+3`, `@SUM` | Neutralizada com segurança na importação e na exportação |
| 10 | Log Pino contendo `req.headers.cookie` e `body.imapPassword` | Substituídos integralmente por `[REDACTED]` na saída JSON |

---

## 26. Hardening de Infraestrutura Docker & Regras dos Port Guards

### 26.1 Regras Verificadas pelos Port Guards (PowerShell & Shell)

Antes da inicialização do ambiente, os scripts **Port Guards** aplicam verificações determinísticas para prevenir falhas humanas comuns em ambientes Docker:

1. **Proibição de Exposição Externa de Serviços de Dados**:
   - Garante que **PostgreSQL (`5432`)** e **Redis (`6379`)** não possuam mapeamento de porta publicado no host (`0.0.0.0`) no manifesto de produção.
2. **Isolamento do Profile `tools`**:
   - Verifica que **`Bull Board`** e **`Mailpit`** não estejam ativos em subidas de produção padrão.
3. **Detecção Precoce de Conflito de Portas**:
   - Verifica disponibilidade da porta controlada do proxy reverso (`web` / Nginx) antes de invocar o Docker Compose, evitando subidas parcialmente quebradas.
4. **Verificação de Variáveis Críticas Presentes**:
   - Confirma presença das chaves obrigatórias no ambiente sem imprimir seus valores em `stdout`.

### 26.2 Checklist Periódico de Auditoria de Segurança Operacional

Recomendado para execução mensal durante o ciclo de manutenção evolutiva ativa:

- [ ] Auditar lista de sessões ativas e confirmar que o job de expurgo no `apps/worker` está removendo registros expirados regularmente.
- [ ] Auditar lista de dispositivos pareados no `device-bridge` e revogar tokens de aparelhos desativados ou fora de operação.
- [ ] Executar validação real de **`pg_restore`** sobre o dump mais recente gerado pelo container `backup` (`pg_dump -Fc`).
- [ ] Confirmar nos logs Pino dos últimos 30 dias que não houve incidência de campos sensíveis sem redação nem picos anômalos de `auth.login.failed` ou `device.auth_failed`.
- [ ] Revisar relatórios de auditoria de integridade do volume de mídia (`sharp`) garantindo 0 arquivos corrompidos ou órfãos.
- [ ] Executar a suíte completa **Vitest (88+)** + **Playwright E2E (18 cenários)** após atualizações de imagens base ou dependências.

---

## 27. Arquitetura de Segurança do Companion Android (`mobile-proxy-app`) & ADB

A integração entre servidores web e dispositivos físicos Android introduz uma superfície de ameaça específica que exige controles dedicados tanto no **`apps/device-bridge`** quanto no aplicativo companion **`mobile-proxy-app` (Kotlin)**.

### 27.1 Modelo de Confiança do Dispositivo

| Componente | Nível de Confiança | Controles Aplicados |
| :--- | :--- | :--- |
| **Aplicativo Companion (`mobile-proxy-app`)** | Parcial (dispositivo físico pode ser perdido ou desconectado) | Autenticação individual por token exclusivo revogável; zero credenciais administrativas armazenadas no aparelho |
| **Canal WebSocket (`/ws/devices`)** | Cifrado em trânsito (WSS via Nginx TLS em produção) | Handshake `AUTH` obrigatório antes de registrar `deviceId`; validação Zod de todos os frames; limite de tamanho de mensagem |
| **Sessão ADB Local** | Restrita ao host/dispositivo autorizado | Despacho estritamente serializado por `deviceId` (1 comando `IN_FLIGHT` por vez), evitando corrupção de estado por concorrência |
| **Fencing Token de Sessão** | Emitido exclusivamente pelo servidor (`device-bridge`) | Monotonicamente crescente a cada reconexão; rejeita respostas ou eventos de sockets antigos ou sequestrados |

### 27.2 Fluxo de Revogação Emergencial de Dispositivo

```mermaid
sequenceDiagram
    autonumber
    participant Admin as Operador (apps/web)
    participant API as apps/api
    participant PG as PostgreSQL 16
    participant Bridge as apps/device-bridge
    participant Android as Android (mobile-proxy-app)

    Admin->>API: POST /api/devices/:id/revoke (Cookie HttpOnly)
    API->>PG: Atualiza device.status = 'REVOKED' e invalida tokenHash
    API->>Bridge: Notifica revogação imediata de deviceId
    Bridge->>Android: Envia frame REVOKE { reason: "TOKEN_REVOKED" }
    Bridge->>Bridge: Encerra socket WebSocket e descarta fila pendente do deviceId
    API-->>Admin: 200 OK (Dispositivo desconectado e bloqueado)

    Note over Android,Bridge: Tentativa posterior de reconexão
    Android->>Bridge: WS Connect + AUTH (token revogado)
    Bridge->>Bridge: Valida tokenHash -> REJEITADO + Log Pino (device.auth_failed)
    Bridge--xAndroid: Fecha conexão imediatamente (1008 Policy Violation)
```

---

## 28. Governança de Privacidade, Mascaramento & Minimização de Dados

Mesmo operando como plataforma interna corporativa sob NDA, o **Insta Vortex** incorpora princípios modernos de *Privacy by Design* e minimização de dados:

1. **Mascaramento por Padrão na UI (`apps/web`)**:
   - Senhas geradas pelo módulo de **Geradores Sintéticos em Massa** nunca são renderizadas em texto claro nas listagens.
   - A revelação ocorre sob demanda explícita por registro individual, com registro de evento de auditoria e re-mascaramento automático.
2. **Remoção Automática de Metadados de Mídia (`sharp`)**:
   - Ao gerar miniaturas `300×300 WebP`, o pipeline descarta integralmente metadados **EXIF, IPTC, XMP e coordenadas GPS**, impedindo vazamento acidental de localização ou modelo de câmera do operador.
3. **Higiene de Colunas na Importação CSV/JSON**:
   - Colunas sensíveis proibidas presentes em arquivos externos (ex.: cookies ou tokens brutos) são descartadas automaticamente na camada de parsing em `packages/domain`, jamais alcançando o PostgreSQL 16.
4. **Expurgo Programado de Dados Efêmeros**:
   - Jobs de retenção no `apps/worker` eliminam automaticamente sessões expiradas/revogadas, eventos de outbox já processados, eventos SSE fora da janela configurada e arquivos temporários órfãos.

---

## 29. Matriz Consolidada de Evidências de Segurança para Auditoria Técnica

Para avaliação rápida por líderes de engenharia, arquitetos de segurança ou recrutadores técnicos, a tabela abaixo resume **onde cada controle de segurança vive no monorepo** e **como sua eficácia é comprovada**:

| Controle de Segurança | Workspace Responsável | Prova de Funcionamento |
| :--- | :--- | :--- |
| **`argon2id` Password Hashing** | `apps/api` | Suíte Vitest (`apps/api`) + fluxo de login nos 18 cenários Playwright |
| **`timingSafeEqual` no Setup Token** | `apps/api` | Suíte Vitest validando aceitação, rejeição e proteção pós-bootstrap |
| **Cookie `HttpOnly` + `SameSite=Lax` + SHA-256 + TTL 8h** | `apps/api` + `apps/web` | Vitest + Playwright E2E verificando cookie opaco e revogação instantânea |
| **Criptografia `AES-256-GCM` em Repouso** | `packages/domain` | Vitest validando IV único, envelope `v1` e rejeição de adulteração de `AuthTag` |
| **Redação Automática Pino** | `apps/api`, `apps/worker`, `apps/device-bridge` | Vitest validando substituição por `[REDACTED]` em headers e payloads |
| **CSV RFC 4180 + Anti-Formula Injection + Strip Colunas** | `packages/domain` + `apps/api` | Vitest + Playwright E2E cobrindo preview, descarte de colunas e commit revalidado |
| **Upload 20MB + *Magic Bytes* + `limitInputPixels` + Strip EXIF** | `apps/web` (Nginx) + `apps/api` + `apps/worker` | Validação em camadas Nginx/Fastify/`sharp` + auditoria periódica de volumes |
| **Fencing Tokens & Despacho Serializado** | `apps/api` + `apps/worker` + `apps/device-bridge` | Vitest validando rejeição `STALE_FENCING_TOKEN` + fila exclusiva por `deviceId` |
| **Isolamento de Portas & Profile `tools`** | `infra/docker` + `infra/scripts` | Scripts Port Guards (PowerShell/Shell) + Docker Compose sem portas proibidas |
| **Backup `pg_dump -Fc` & Restauração `pg_restore`** | `infra/docker` (`backup`) | Execução agendada com rotação + procedimento validado de restauração real |

---

## 30. Especificação Detalhada de Hardening por Camada da Stack

Para consolidar a postura *Defense-in-Depth* do **Insta Vortex**, esta seção resume os controles específicos aplicados em cada uma das seis camadas técnicas que compõem o sistema em produção.

### 30.1 Camada 1 — Navegador & Frontend (`apps/web`)

| Controle | Implementação Concreta | Risco Mitigado |
| :--- | :--- | :--- |
| **Zero Segredos em Web Storage** | Nenhum token, senha ou chave em `localStorage` ou `sessionStorage` | Roubo de credenciais via XSS ou extensões maliciosas |
| **Escape Nativo de DOM** | Renderização React 18 sem `dangerouslySetInnerHTML` em dados de perfis/biografias | Cross-Site Scripting (XSS) armazenado ou refletido |
| **Mascaramento de Senhas Sintéticas** | Exibição padrão `••••••••••••` com revelação explícita individual | Exposição visual acidental (*shoulder surfing* / compartilhamento de tela) |
| **Encerramento Imediato em `401`** | Interceptor global limpa cache React Query e fecha `EventSource` SSE | Permanência de dados residuais em memória após revogação de sessão |
| **Validação Antecipada Zod** | Mesmos schemas de `packages/contracts` aplicados via React Hook Form | Feedback imediato ao operador e redução de requisições malformadas |

### 30.2 Camada 2 — Borda HTTP & Proxy Reverso (`Nginx`)

| Controle | Implementação Concreta | Risco Mitigado |
| :--- | :--- | :--- |
| **Ocultação de Assinatura** | `server_tokens off` | Reconhecimento de versão exata por scanners automatizados |
| **Teto de Upload** | `client_max_body_size 20m` | Ataques de exaustão de banda/disco por payloads gigantes |
| **Proteção de Framing & MIME** | `X-Frame-Options: DENY` + `X-Content-Type-Options: nosniff` | Clickjacking e interpretação indevida de arquivos enviados |
| **Same-Origin Cookie Boundary** | Proxy unificado para SPA + `/api/*` + `/events` | Dispensa CORS permissivo e reforça `SameSite=Lax` |
| **DNS Interno Restrito** | `resolver 127.0.0.11 valid=10s ipv6=off` | Evita falhas `502` pós-restart sem depender de DNS externo |

### 30.3 Camada 3 — API & Gateway (`apps/api` + `apps/device-bridge`)

| Controle | Implementação Concreta | Risco Mitigado |
| :--- | :--- | :--- |
| **Hashing de Senhas** | `argon2id` com salt CSPRNG único | Cracking acelerado por GPU/ASIC e *rainbow tables* |
| **Setup em Tempo Constante** | `crypto.timingSafeEqual` no token de bootstrap | *Timing side-channel attacks* durante provisionamento inicial |
| **Sessões Stateful SHA-256** | Cookie `HttpOnly` + `SameSite=Lax` + hash SHA-256 no banco + TTL 8h | Sequestro de sessão, reutilização pós-logout e forja via dump |
| **Redação Estrutural de Logs** | Pino redaction para headers, cookies, senhas, segredos IMAP e tokens | Vazamento acidental de credenciais em logs de produção |
| **Fencing Tokens & Serialização** | Token monotônico em leases + fila serializada por `deviceId` no WS | *Split-brain*, replay de frames antigos e corrupção concorrente |

### 30.4 Camada 4 — Processamento Assíncrono (`apps/worker`)

| Controle | Implementação Concreta | Risco Mitigado |
| :--- | :--- | :--- |
| **Decifragem Efêmera em Memória** | Credenciais IMAP decifradas via `AES-256-GCM` apenas durante o handshake `ImapFlow` | Persistência indevida de segredos em texto claro no Redis/BullMQ |
| **Proteção contra Image Bombs** | `limitInputPixels` + validação de *magic bytes* + strip EXIF no `sharp` | Exaustão de RAM (DoS) e vazamento de metadados GPS/câmera |
| **Retenção & Expurgo Automático** | Jobs cron removendo sessões expiradas/revogadas, eventos antigos e órfãos | Acúmulo desnecessário de dados sensíveis/efêmeros |
| **Reconciliação Segura no Boot** | Incremento de `fencing_token` antes de reenfileirar lotes interrompidos | Duplicação de execução por workers zumbis |

### 30.5 Camada 5 — Persistência & Backups (`PostgreSQL 16` + `backup`)

| Controle | Implementação Concreta | Risco Mitigado |
| :--- | :--- | :--- |
| **Isolamento Total de Rede** | PostgreSQL e Redis sem portas expostas no host (validado por Port Guards) | Acesso direto não autorizado a partir da rede externa ou host |
| **Criptografia Autenticada em Repouso** | `AES-256-GCM` (`packages/domain`) com chave mestra fora do banco | Exposição de credenciais externas em caso de comprometimento de dump |
| **Backups Validados** | `pg_dump -Fc` com rotação automática + teste periódico de `pg_restore` | Perda irreversível de dados ou backups silenciosamente corrompidos |

### 30.6 Camada 6 — Governança NDA & Portfólio Documental

| Controle | Implementação Concreta | Risco Mitigado |
| :--- | :--- | :--- |
| **Zero Código Proprietário** | Repositório estritamente documental (`README.md`, `docs/*`, `LICENSE-NDA.md`) | Violação de propriedade intelectual e cláusulas de sigilo freelance |
| **Sanitização Integral** | Nenhum domínio real, IP, conta, cookie, hash ou chave presente | Enumeração de infraestrutura produtiva do contratante |
| **Transparência Técnica Ética** | Exposição fiel de padrões distribuídos, ADRs e métricas reais de qualidade | Avaliação técnica rigorosa por recrutadores sem comprometer o cliente |

---

## 31. Contatos & Procedimento de Reporte de Segurança

Por se tratar de uma plataforma privada sob **Contrato de Sigilo (NDA)**:

- Vulnerabilidades ou alertas operacionais relacionados à instância produtiva são tratados diretamente pelos canais privados previstos no contrato de manutenção evolutiva com o contratante, seguindo o Playbook da [Seção 10](#10-playbook-de-resposta-a-incidentes--checklist-de-hardening).
- Questões conceituais sobre a arquitetura de segurança, modelo STRIDE ou implementação dos padrões aqui documentados podem ser discutidas com o autor durante entrevistas técnicas ou consultas profissionais pelos canais listados no [README.md](../README.md).

---

## 32. Blueprint Conceitual dos Controles de Criptografia, Sessão & Importação Segura

Para facilitar auditorias técnicas e revisões de código por arquitetos de segurança, esta seção consolida em formato de especificação direta os três fluxos mais críticos da postura de segurança do **Insta Vortex**.

### 32.1 Especificação do Envelope Criptográfico (`AES-256-GCM`)

```text
Formato Persistido no PostgreSQL 16 (coluna encrypted_secret):
  v1:<iv_base64_12_bytes>:<auth_tag_base64_16_bytes>:<ciphertext_base64>

Regras Invariantes em packages/domain:
  1. Algoritmo fixo: aes-256-gcm (nunca CBC sem MAC, nunca ECB).
  2. Chave mestra: exatamente 32 bytes (256 bits) injetada via variável de ambiente.
  3. IV / Nonce: 12 bytes (96 bits) gerados via crypto.randomBytes(12) em TODA cifragem.
  4. AuthTag: 16 bytes (128 bits) verificados obrigatoriamente antes de retornar plaintext.
  5. Fail-Closed: qualquer divergência de versão, comprimento ou AuthTag lança erro imediato.
  6. Rotação: introdução de v2 permite decifragem dual (v1/v2) e recifragem em lote zero-downtime.
```

### 32.2 Especificação do Ciclo de Vida de Sessão Segura

```text
1. Login:
   - Validação de credenciais contra hash argon2id (salt CSPRNG único).
   - Geração de sessionToken opaco de 256 bits via crypto.randomBytes(32).
   - Persistência exclusiva de tokenHash = SHA-256(sessionToken) no PostgreSQL 16.
   - Emissão de cookie: HttpOnly; SameSite=Lax; Path=/; Max-Age=28800 (8 horas).

2. Validação por Requisição (REST & SSE):
   - Extração do cookie -> cálculo de SHA-256 -> lookup em UNIQUE(token_hash).
   - Exigência simultânea: registro existente AND revoked_at IS NULL AND expires_at > NOW().

3. Revogação Instantânea:
   - UPDATE sessions SET revoked_at = NOW() WHERE id = $targetSessionId.
   - Desconexão imediata de streams SSE vinculados à sessão revogada.
   - Limpeza periódica pelo job de retenção do apps/worker.
```

### 32.3 Especificação do Fluxo Seguro de Importação CSV/JSON

```text
Estágio 1 — Preview (Sem Escrita no Banco):
  - Parsing RFC 4180 (aspas, escapes "", multiline, remoção de BOM UTF-8).
  - Descarte automático de colunas sensíveis (cookie, session_token, access_token, etc.).
  - Neutralização anti CSV Formula Injection (=, +, -, @, \t, \r).
  - Validação linha a linha com Zod (packages/contracts) + checagem de duplicatas.

Estágio 2 — Commit (Zero Trust no Cliente):
  - Reexecução integral do parsing, descarte de colunas, sanitização e validação Zod no servidor.
  - Escrita transacional no PostgreSQL 16 com auditoria estruturada no Pino.
```

---

## 33. Glossário de Segurança & Controles Criptográficos Aplicados

| Termo de Segurança | Definição & Papel no Insta Vortex |
| :--- | :--- |
| **AEAD (`AES-256-GCM`)** | *Authenticated Encryption with Associated Data*; protege credenciais IMAP e de rede em repouso garantindo confidencialidade e integridade via `AuthTag`. |
| **`argon2id`** | Função moderna *memory-hard* de derivação/hash de senhas utilizada para proteger todas as credenciais de operadores. |
| **CSPRNG** | *Cryptographically Secure Pseudo-Random Number Generator* (`crypto.randomBytes`), usado para salts, tokens de sessão de 256 bits, IVs de 96 bits e senhas sintéticas. |
| **CSV Formula Injection** | Vetor de ataque em planilhas eletrônicas neutralizado no parser/exportador RFC 4180 de `packages/domain`. |
| **CSWSH** | *Cross-Site WebSocket Hijacking*; mitigado no `apps/device-bridge` exigindo token explícito por dispositivo no handshake `AUTH` (independente de cookies). |
| **Defense-in-Depth** | Estratégia de múltiplas camadas defensivas independentes (Nginx, Fastify, Zod, Domain, Worker, PostgreSQL, Port Guards). |
| **Fail-Closed** | Comportamento padrão adotado no cofre criptográfico, na autenticação e nos Port Guards: diante de erro ou anomalia, o acesso é bloqueado imediatamente. |
| **Fencing Token** | Marcador numérico monotonicamente crescente que impede workers zumbis ou sockets antigos de corromper estado mais recente. |
| **`HttpOnly` & `SameSite=Lax`** | Diretivas de cookie que protegem o token de sessão contra leitura via JavaScript (XSS) e envio indevido cross-site (CSRF). |
| **Pino Redaction** | Mecanismo nativo de substituição de campos sensíveis por `[REDACTED]` durante a serialização JSON dos logs. |
| **Port Guards** | Scripts de verificação pré-deploy (PowerShell/Shell) que impedem exposição de portas proibidas (PostgreSQL/Redis) no host. |
| **`timingSafeEqual`** | Comparação de buffers em tempo constante usada na validação do token de setup inicial para neutralizar ataques de temporização. |
| **TOCTOU (Preview → Commit)** | *Time-of-Check to Time-of-Use*; mitigado na importação CSV/JSON através da revalidação completa server-side no commit. |

---

## 34. Resumo Executivo de Conformidade de Segurança (Quick Reference)

Para rápida verificação em revisões técnicas, auditorias de segurança ou processos de avaliação de portfólio, o quadro abaixo resume os pilares de segurança comprovadamente entregues e mantidos em produção no **Insta Vortex**:

| Pilar de Segurança | Mecanismo Implementado | Status |
| :--- | :--- | :---: |
| **Autenticação de Operadores** | Hashing **`argon2id`** com salt CSPRNG único | Em Produção |
| **Bootstrap / Setup Inicial** | Validação via **`crypto.timingSafeEqual`** + bloqueio pós-setup | Em Produção |
| **Gestão de Sessões Web** | Cookie **`HttpOnly` + `SameSite=Lax`** + hash **SHA-256** no PostgreSQL + **TTL 8h** + **revogação instantânea** | Em Produção |
| **Criptografia em Repouso** | Cofre centralizado **AES-256-GCM** em `packages/domain` (IV 96 bits único, AuthTag 128 bits, envelope `v1`) | Em Produção |
| **Higiene de Logs** | **Pino Logger** com redação automática (`[REDACTED]`) para cookies, headers, senhas e segredos IMAP | Em Produção |
| **Segurança de Import/Export** | Parser **RFC 4180** com neutralização de ***CSV Formula Injection***, descarte de colunas sensíveis e **revalidação no commit** | Em Produção |
| **Segurança de Mídia** | Limite **20MB** (Nginx + Fastify), *magic bytes*, `limitInputPixels`, remoção EXIF e auditoria de volumes (`sharp`) | Em Produção |
| **Segurança de Concorrência & WS** | **Fencing Tokens** monotônicos, autenticação por token no `device-bridge` e despacho serializado por `deviceId` | Em Produção |
| **Isolamento de Rede & Portas** | PostgreSQL e Redis sem portas no host (validados por **Port Guards**); `Bull Board` e `Mailpit` isolados no profile `tools` | Em Produção |
| **Higiene & Continuidade** | Expurgo automático de sessões/eventos no `apps/worker` + backup **`pg_dump -Fc`** validado via **`pg_restore`** | Em Produção |
| **Confidencialidade Freelance** | **100% em conformidade com NDA** — zero código-fonte proprietário, segredos ou dados reais expostos | Verificado |

---

## 35. Documentos Relacionados & Referência de Portfólio

Este documento de segurança e governança NDA integra o conjunto completo de documentação técnica sanitizada do **Insta Vortex**:

- **[README.md](../README.md)** — Visão executiva completa, arquitetura distribuída em monorepo (7 workspaces), deep-dive nos 9 módulos, protocolos SSE/WebSocket/Outbox, QA (88+ Vitest + 18 Playwright E2E), desafios reais e histórico de evolução (`v1.0.0` até `v3.2.0`).
- **[docs/ARCHITECTURE.md](./ARCHITECTURE.md)** — Blueprint arquitetural, 10 ADRs, máquinas de estado formais, reconciliação de falhas no boot, estratégia de backup/restore (`pg_dump -Fc` / `pg_restore`) e plano de escala horizontal.
- **[LICENSE-NDA.md](../LICENSE-NDA.md)** — Termos formais de propriedade intelectual, declaração de sigilo freelance (NDA) e limites de uso deste repositório documental.

---

*Documento mantido sob revisão contínua acompanhando o ciclo de manutenção evolutiva ativa do Insta Vortex em produção.*
