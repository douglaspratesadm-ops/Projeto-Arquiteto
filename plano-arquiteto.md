# Roadmap: Arquiteto de Sistemas
> Do SQL básico ao design de sistemas em escala

| Fases | Duração Total | Dedicação | Potencial |
|-------|--------------|-----------|-----------|
| 7     | ~2 anos      | 30h/mês   | ∞         |

---

## Fase 01 — Fundamentos de Programação e Lógica
**Duração:** 2–3 meses

Você já tem SQL — agora precisa de uma linguagem de programação sólida. Python é o melhor ponto de partida pela simplicidade e versatilidade.

### Tópicos
- **Python do zero** — variáveis, loops, funções, OOP
- **Estruturas de dados** — listas, dicts, sets, pilhas, filas
- **Git e controle de versão** — commits, branches, pull requests
- **Linha de comando (Linux)** — bash, navegação, scripts básicos
- **SQL avançado** — joins complexos, views, procedures
- **Algoritmos básicos** — busca, ordenação, recursão

### Recursos
- CS50P (Harvard, grátis)
- Python.org tutorial
- LeetCode Easy
- Pro Git Book

### ✓ Projeto Prático
Construa um script Python que consulta um banco de dados e gera relatórios em CSV.

---

## Fase 02 — Desenvolvimento Web e APIs
**Duração:** 3–4 meses

Todo sistema moderno expõe APIs. Entender como construir e consumir serviços web é essencial para qualquer arquiteto.

### Tópicos
- **HTTP / REST** — verbos, status codes, headers
- **FastAPI ou Flask** — criando APIs em Python
- **JSON e serialização** — formatos de dados, schemas
- **Autenticação** — JWT, OAuth2, sessions
- **Testes de software** — unit tests, pytest, TDD básico
- **Banco relacional + ORM** — PostgreSQL, SQLAlchemy

### Recursos
- FastAPI Docs
- Full Stack Open (grátis)
- Curso.dev
- Postman Academy

### ✓ Projeto Prático
API REST completa com autenticação, CRUD e testes automatizados.

---

## Fase 03 — Infraestrutura e DevOps
**Duração:** 2–3 meses

Arquitetos precisam entender onde o código roda, não só como ele é escrito. Cloud e containers são o padrão da indústria.

### Tópicos
- **Docker** — containers, imagens, compose
- **Cloud (AWS ou GCP)** — EC2, S3, RDS, funções
- **CI/CD** — GitHub Actions, pipelines
- **Redes básicas** — DNS, TCP/IP, Load Balancers
- **Infraestrutura como código** — Terraform básico
- **Monitoramento** — logs, métricas, alertas

### Recursos
- Docker Docs
- AWS Free Tier
- The DevOps Handbook
- Cloud Guru

### ✓ Projeto Prático
Faça deploy da sua API com Docker na AWS com CI/CD automatizado.

---

## Fase 04 — Bancos de Dados Avançados
**Duração:** 2 meses

Você já sabe SQL — agora é hora de entender quando NÃO usar SQL, e como tirar o máximo de bancos relacionais e não-relacionais.

### Tópicos
- **NoSQL (MongoDB, Redis)** — documentos, chave-valor, cache
- **Modelagem de dados** — normalização, desnormalização
- **Índices e performance** — query plans, otimização
- **Replicação e sharding** — escalabilidade horizontal
- **Transações e ACID** — consistência, isolamento
- **Message queues** — RabbitMQ, Kafka básico

### Recursos
- Designing Data-Intensive Applications
- MongoDB University
- Use The Index, Luke

### ✓ Projeto Prático
Compare a mesma solução com SQL vs NoSQL; documente os trade-offs.

---

## Fase 05 — Arquitetura de Software
**Duração:** 3 meses

Aqui você começa a pensar como arquiteto de verdade — padrões, trade-offs e como estruturar sistemas que crescem sem virar caos.

### Tópicos
- **Design Patterns** — GoF patterns, quando usar cada um
- **Clean Architecture** — SOLID, DDD básico, hexagonal
- **Microsserviços** — decomposição, comunicação, saga
- **Event-Driven Architecture** — eventos, CQRS, event sourcing
- **API Gateway e BFF** — padrões de integração
- **Documentação técnica** — ADRs, C4 model, diagramas

### Recursos
- Clean Architecture (Uncle Bob)
- Building Microservices
- System Design Primer (GitHub)
- Martin Fowler Blog

### ✓ Projeto Prático
Redesenhe um sistema monolítico que você conhece em microsserviços com ADR documentado.

---

## Fase 06 — Sistemas Distribuídos e Escala
**Duração:** 3 meses

O coração do trabalho de um arquiteto: como fazer sistemas que não caem, não perdem dados e aguentam milhões de usuários.

### Tópicos
- **CAP Theorem** — consistência vs disponibilidade
- **Kubernetes** — orquestração de containers
- **Alta disponibilidade** — failover, redundância, SLAs
- **Observabilidade** — tracing distribuído, Datadog/Grafana
- **Segurança de sistemas** — zero trust, secret management
- **Performance e otimização** — profiling, caching strategies

### Recursos
- Designing Distributed Systems
- Kubernetes Docs
- ByteByteGo Newsletter
- High Scalability Blog

### ✓ Projeto Prático
Implante um sistema com Kubernetes, auto-scaling e dashboards de monitoramento.

---

## Fase 07 — Soft Skills e Posicionamento
**Duração:** Contínuo

Arquitetos não só desenham sistemas — eles convencem times, tomam decisões sob pressão e comunicam complexidade com clareza.

### Tópicos
- **Comunicação técnica** — apresentar para devs e C-level
- **Tomada de decisão** — trade-off analysis, RFC process
- **Code Review e Mentoria** — liderar sem gerenciar
- **Estimativas e planejamento** — roadmaps técnicos, débito técnico
- **Open source e portfólio** — contribuições, GitHub, blog técnico
- **Certificações** — AWS Solutions Architect, CKAD

### Recursos
- Staff Engineer (Will Larson)
- Architecture Patterns (O'Reilly)
- Tech Lead Journal Podcast

### ✓ Meta Final
Liderar o design de um sistema do zero, do requisito ao deploy, documentado e apresentado.

---

*Roadmap gerado por Jarvis — atualizado continuamente*
