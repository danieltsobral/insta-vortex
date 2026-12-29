# Aviso de Propriedade Intelectual & Contrato de Sigilo (NDA) — Insta Vortex

**Copyright © 2024–2026 — Projeto desenvolvido sob contrato Freelance (Senior Full-Stack & Distributed Systems Engineering). Todos os direitos reservados.**

---

## 1. Natureza deste Repositório

Este repositório contém **exclusivamente documentação técnica, arquitetural, de segurança e operacional** elaborada para fins de **portfólio profissional** do engenheiro responsável pelo projeto **Insta Vortex**.

O software **Insta Vortex** — abrangendo todos os **7 workspaces** do monorepo (`apps/web`, `apps/api`, `apps/worker`, `apps/device-bridge`, `packages/domain`, `packages/database`, `packages/contracts`), o aplicativo companion Android em Kotlin (`mobile-proxy-app`), os schemas Prisma proprietários, os scripts de automação interna e os ativos de produção — é protegido por **Contrato de Sigilo e Não Divulgação (NDA — Non-Disclosure Agreement)** e por direitos exclusivos de **Propriedade Intelectual** pertencentes ao contratante.

## 2. Declaração Estrita de Sanitização & Ausência de Segredos

Em conformidade integral com o NDA vigente, declara-se formalmente que este repositório:

- **NÃO contém** código-fonte proprietário da aplicação em nenhuma linguagem (`TypeScript`, `SQL`, `Kotlin`, `Nginx Conf` ou scripts internos de produção).
- **NÃO contém** credenciais, senhas, chaves criptográficas (`AES-256-GCM`), segredos de sessão, tokens de setup, tokens de dispositivos Android, cookies ou certificados.
- **NÃO contém** dados reais de clientes, contas, perfis, caixas IMAP, endereços IP, domínios de produção ou informações pessoalmente identificáveis (PII).
- **Apresenta exclusivamente** especificações arquiteturais de alto nível, decisões técnicas (ADRs), diagramas conceituais Mermaid, protocolos de engenharia, políticas de segurança e métricas agregadas reais de qualidade.

## 3. Escopo de Permissão de Uso desta Documentação

É concedida permissão **estritamente para leitura e avaliação técnica** por recrutadores, líderes de engenharia, arquitetos de software, CTOs e potenciais contratantes interessados em avaliar a experiência prática do autor em:

- Engenharia Full-Stack Sênior (TypeScript, React 18, Node.js 22, Fastify 4, PostgreSQL 16).
- Sistemas Distribuídos e Processamento Assíncrono Confiável (Transactional Outbox, BullMQ 5, Fencing Tokens, SSE Replay).
- Segurança de Aplicações (Argon2id, AES-256-GCM, sessões `HttpOnly` + SHA-256, defesa contra CSV Formula Injection).
- Infraestrutura Containerizada, Observabilidade e Garantia de Qualidade (Docker Compose, Nginx, Vitest, Playwright E2E).

## 4. Restrições de Uso

Sem autorização prévia e expressa por escrito do autor e, quando aplicável, do detentor dos direitos originais, **é expressamente proibido**:

1. Copiar, redistribuir, republicar, traduzir ou comercializar esta documentação, no todo ou em parte, como obra própria ou de terceiros.
2. Utilizar os diagramas, especificações de protocolo ou textos deste repositório para fins comerciais ou competitivos.
3. Remover, ocultar ou alterar quaisquer avisos de confidencialidade, NDA, autoria ou propriedade intelectual presentes nos documentos.
4. Tentar engenharia reversa, enumeração ou inferência de ativos privados do contratante a partir desta documentação conceitual.

## 5. Marcas de Terceiros

Todos os nomes de tecnologias, frameworks e ferramentas mencionados neste repositório (como TypeScript, React, Vite, Fastify, Prisma, PostgreSQL, Redis, BullMQ, Playwright, Vitest, Docker, Nginx e Kotlin) pertencem exclusivamente aos seus respectivos detentores de marcas registradas e são citados apenas de forma descritiva.

## 6. Isenção de Garantias

Esta documentação é disponibilizada *"no estado em que se encontra"* (*AS IS*), sem garantias expressas ou implícitas de qualquer natureza, destinando-se unicamente à demonstração de competência técnica em portfólio profissional.

## 7. Contato para Avaliações Técnicas

Para entrevistas técnicas, *deep-dives* arquiteturais sob limites de NDA ou propostas de projetos freelance e consultoria em engenharia de software sênior, utilize os canais listados no [README.md](./README.md#20-documenta%C3%A7%C3%A3o-complementar--contato).

## 8. Vigência, Atualizações & Atribuição

- **Vigência**: Os termos de confidencialidade e restrições de propriedade intelectual aqui descritos permanecem válidos por prazo indeterminado, acompanhando o ciclo de vida produtivo e evolutivo do **Insta Vortex**.
- **Atualizações Documentais**: À medida que novas versões evolutivas são entregues em produção, este repositório documental pode ser atualizado com novas decisões arquiteturais e métricas agregadas, sempre mantendo o mesmo padrão rigoroso de sanitização NDA.
- **Autoria Técnica**: Documentação elaborada pelo Engenheiro Freelance Sênior (Full-Stack & Distributed Systems) responsável pela concepção arquitetural, implementação, testes e entrega em produção da plataforma **Insta Vortex**.

## 9. Documentação Complementar do Portfólio

Para explorar todos os detalhes técnicos sanitizados do projeto, consulte os demais documentos deste repositório:

- [README.md](./README.md) — Visão executiva, arquitetura completa, deep-dive nos 9 módulos, protocolos, QA, desafios reais e roadmap evolutivo.
- [docs/ARCHITECTURE.md](./docs/ARCHITECTURE.md) — Blueprint arquitetural, 10 ADRs, máquinas de estado formais, recuperação de falhas e estratégia de escala.
- [docs/SECURITY_AND_NDA.md](./docs/SECURITY_AND_NDA.md) — Modelo de ameaças STRIDE, criptografia `AES-256-GCM`, `argon2id`, OWASP Top 10 e playbooks de segurança.
