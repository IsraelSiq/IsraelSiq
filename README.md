# Israel Siqueira — Full-Stack Developer

> **Full-Stack Developer** | Backend especializado | Arquitetura de APIs | Integração de IA

Desenvolvedor baseado em Maricá, RJ. Construo sistemas de ponta a ponta: APIs escaláveis, pipelines assíncronos, integrações com IA e plataformas completas de produto.

---

## Stack

**Backend:** Python (FastAPI), TypeScript (Node.js, Fastify, Next.js)
**Frontend:** React, Next.js App Router
**Dados:** PostgreSQL, Drizzle ORM, Supabase
**Infra:** Docker, AWS, Vercel, workers assíncronos, filas com outbox/retry/dead-letter
**IA:** Google Gemini, FinBERT/PyTorch, visão computacional

---

## Projetos em Destaque

### SupplyHub — Plataforma B2B de Suprimentos *(privado)*
Marketplace B2B multi-segmento de catálogo e cotações entre compradores e fornecedores. O foco do projeto é a complexidade de engenharia por trás de uma operação de procurement real:

- **Next.js App Router + TypeScript** com Drizzle ORM sobre PostgreSQL
- **Multi-tenancy com isolamento por Row-Level Security** e RBAC granular (compradores, fornecedores, admin de plataforma)
- **Storage privado S3-compatível** com validação binária de arquivos
- **Outbox pattern** com worker dedicado, retry e dead-letter queue para integrações assíncronas
- **Ingestão de catálogos XLSX** em massa e **conciliação 3-way** (pedido × recebimento × XML de NF-e)
- **Compliance documental** de fornecedores, **auditoria versionada** de entidades e ciclo de dados **LGPD**

### [Munck Safety System](https://github.com/IsraelSiq/munck-safety-system)
Sistema de detecção de intrusão e conformidade de EPI para operações com guindastes (munck) usando **visão computacional** — segurança operacional em tempo real.

### [easylicita](https://github.com/IsraelSiq/easylicita)
Ferramenta de acompanhamento de licitações públicas.

### [Autocomplefy](https://github.com/IsraelSiq/Autocomplefy)
Extensão Chrome (Manifest V3) em TypeScript para preenchimento conservador de formulários, com cofre criptografado local (PBKDF2-SHA-256 + AES-GCM).

### [Bastião](https://github.com/IsraelSiq/bastiao) — Agente de IA Autodidata
Servidor pessoal de IA local: infraestrutura, documentação e agentes autônomos que aprendem sozinhos. Ver também [bastiao-autodidata](https://github.com/IsraelSiq/bastiao-autodidata).

### [NexPost](https://github.com/IsraelSiq/nexpost)
Social media manager para WhatsApp, Instagram e TikTok — Fastify + TypeScript + Supabase + Vercel.

---

## Outros Projetos

| Projeto | Descrição | Stack |
|---------|-----------|-------|
| [convexity-lab](https://github.com/IsraelSiq/convexity-lab) | Analytics Black-Scholes-Merton: Greeks completos, Monte Carlo, IV solver | Python, NumPy |
| [roboto](https://github.com/IsraelSiq/roboto) | Robô de trading com análise técnica (RSI/MACD/EMA) + sentiment analysis (FinBERT), backtest e paper trading | Python, FastAPI, Binance |
| [barber-booking-api](https://github.com/IsraelSiq/barber-booking-api) | API REST de agendamento com autenticação | Python, FastAPI |
| [Inventory Dashboard](https://github.com/IsraelSiq/Inventory-Management-Dashboard-using-Streamlit) | Dashboard profissional de controle de estoque | Streamlit, Pandas |

---

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/israel-siqueira-aa663454/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/IsraelSiq)
