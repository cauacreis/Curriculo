# CAUÃ FELYPE CAETANO REIS
**Desenvolvedor Full-Stack · Engenheiro de Software & IA · Python / TypeScript / Node.js / Kotlin / Java 21**  
Itaguaru / Anápolis, GO — Brasil · (62) 9 9452-1953 · [caua.reis.dev@gmail.com](mailto:caua.reis.dev@gmail.com)  
[linkedin.com/in/cauafelypereis](https://linkedin.com/in/cauafelypereis) · [github.com/cauacreis](https://github.com/cauacreis) · [Portfólio / Vercel](https://gymflow-weld.vercel.app)

---

## RESUMO PROFISSIONAL

Engenheiro de Software e Desenvolvedor Full-Stack (4º período na UniEVANGÉLICA, aulas noturnas — disponibilidade integral) com histórico comprovado de concepção, arquitetura e entrega ponta a ponta de sistemas em produção. Arquiteto da plataforma **Bot Trade CS / SKZ Trading**, sistema multi-usuário de trading algorítmico com 12 workers Python assíncronos em produção via PM2, painel React 19 + PHP/MySQL 8, conformidade **LGPD** e suíte de **1.046 testes em `pytest`**. Criador do **PersonalAgro ("Zé Agro")** (contexto **NASA Space Apps Challenge**), assistente agronômico e financeiro multimodal no WhatsApp (áudio com FFmpeg/Whisper/edge-tts, foto e texto) e mapa web interativo, com arquitetura híbrida determinística (17 ferramentas, failover em 8 APIs de LLM e dados ao vivo da NASA/IBGE/Open-Meteo). Autor do **PersonSchool**, plataforma web em produção na Vercel (Next.js 16, 34 rotas de API, 12 tabelas PostgreSQL com RLS e 45 testes Vitest), e do **Bodega do Vidigal**, app POS/KDS/Dashboard offline-first com módulo nativo Android em **Kotlin** (servidor WebSocket embutido), APK EAS em produção e 46 testes Jest. Coautor de artigo científico submetido à **IEEE Transactions on Software Engineering** (**OrenAI**), com sólida base em Java 21 (Spring Boot 3), C (microkernel x86), Scrum (SFC™) e inglês avançado.

---

## HABILIDADES TÉCNICAS

- **Linguagens:** TypeScript, JavaScript (ESNext), Python 3.11+, Java 21, Kotlin (Módulos Nativos Android), C#, C, Assembly (x86 GAS), PHP, SQL
- **Frontend & Mobile:** React 19/18, Next.js 16/14 (App Router), React Native 0.88 (Expo SDK 58), Vue.js, Tailwind CSS v4, Vite 8, Leaflet, Three.js (WebGL 3D), Capacitor (Android), KaTeX, Recharts, HTML5/CSS3
- **Backend & Arquitetura:** Python (`asyncio`, `aiohttp`, `aiomysql`, FastAPI), Node.js (ESM, Express 5), Java 21 (Virtual Threads, Spring Boot 3.3, Spring Security, JPA, AOP), C# / .NET, PHP 8, Microsserviços, Workers PM2, Multi-Tenant SaaS (`TenantContext`), WebSockets (`Java-WebSocket` / P2P), Webhooks & REST APIs
- **IA, Agentes & Multimídia:** Vercel AI SDK v7, Zod (`Output.object`), Sistemas Multi-Agentes (MAS / MoE), XAI (SHAP), XGBoost/LightGBM, Function Calling & RAG Fatiado, Failover em 8 Provedores LLM (Groq, Gemini, Cerebras, OpenRouter, Mistral, GitHub Models, SambaNova, NVIDIA), Whisper, `edge-tts` / Tradução Fonética, FFmpeg, Visão Computacional, Meta Business API & Baileys (WhatsApp), Telegram Bots API
- **Bancos de Dados & APIs Científicas:** PostgreSQL, Supabase (Auth SSR, Row-Level Security, PostGIS), MySQL 8 (Migrations / Cache L2), SQL Server (T-SQL), SQLite (`expo-sqlite` / Outbox Pattern), Redis, H2 In-Memory, APIs NASA POWER / GIBS WMTS, Open-Meteo (FAO ET0), IBGE SIDRA PAM, CEASA-PR & Mercado Pago
- **Testes, DevOps & Infraestrutura:** Testes Automatizados (`pytest` — 1.046 casos; `Vitest` — 45 testes; `Jest` — 46 testes; 5 suítes Node.js no PersonalAgro; JUnit), EAS Build / EAS Update (APK/OTA), Docker, Docker Compose, Linux/VPS, Nginx, PM2, Vercel, Git/GitHub Actions CI/CD, Redes TCP/IP & Manutenção de Hardware
- **Segurança & Conformidade:** Fluxos LGPD (termo, consentimento, exportação/exclusão), Hardening OWASP Top 10, Ed25519 (PyNaCl), AES-128-CBC + HMAC-SHA256 (MAC-then-Decrypt), Tokens SHA-256 (`timingSafeEqual`), 2FA/TOTP, CSRF timing-safe, CSP/HSTS, Rate Limiting & Scanner de Segredos

---

## EXPERIÊNCIA PROFISSIONAL

### **Full-Stack Developer & Arquiteto de Software** | Bot Trade CS / SKZ Trading (*skztrading.com*)
*Jul 2026 – Presente | Produção 24/7*  
*Plataforma SaaS multi-usuário em produção para arbitragem algorítmica e market making de ativos digitais (CS2 / DMarket API v2).*
- **Arquitetura Assíncrona de Workers:** Desenvolvi 12 serviços concorrentes em Python (`asyncio`, `aiohttp`, `aiomysql`) orquestrados via PM2 em VPS Linux (`ecosystem.config.js`), com rate limiting por chave de API, assinatura criptográfica Ed25519 (PyNaCl), watchdog de saúde e reconciliação transacional por AssetID.
- **Motor de Precificação, Oráculos & Gestão de Risco:** Implementei execução híbrida (sniping à vista + ordens passivas Buy Targets) com cache L1/L2 (RAM + MySQL), validação fail-closed anti-manipulação (>10% de divergência), score de liquidez de 7 dias, particionamento de saldo contra gasto duplo, otimização dinâmica de taxa (2% vs 10%) e trava anti-prejuízo (breakeven).
- **Aplicação Web, Segurança & LGPD:** Construí SPA em React 19 + Vite 8 integrada a API REST em PHP e MySQL 8 com migrations versionadas, criptografia AES-128-CBC + HMAC-SHA256 (MAC-then-Decrypt), 2FA/TOTP, proteção CSRF timing-safe e fluxos completos de conformidade LGPD (termo, consentimento, exportação e remoção de dados).
- **Qualidade & Testes:** Estruturei suíte automatizada em `pytest` com **1.046 casos coletados** cobrindo regras de precificação, concorrência, isolamento multi-usuário e cenários adversariais.

### **Técnico Autônomo em Infraestrutura & Suporte de TI**
*2023 – Presente | Atuação Prática*
- Realizei diagnóstico, montagem, manutenção preventiva/corretiva de desktops e notebooks, upgrades para SSD/NVMe com migração segura, instalação/otimização Windows/Linux, redes TCP/IP/RJ45 e suporte técnico presencial/remoto (AnyDesk, RDP).

---

## PROJETOS DE ENGENHARIA & PESQUISA EM DESTAQUE

### **PersonalAgro ("Zé Agro") — Assistente Agronômico Multimodal (WhatsApp, LLMs & NASA)**
*Criador & Backend / AI Engineer | NASA Space Apps Challenge | [github.com/cauacreis/PersonalAgro](https://github.com/cauacreis/PersonalAgro) | 2026*
- **Acessibilidade Zero-UI & Voz Rural:** Eliminei barreiras de app e login para pequenos produtores ao arquitetar gateway conversacional via WhatsApp (Node.js/Baileys, áudio com `FFmpeg`/Whisper/`edge-tts` com tradutor fonético + fallback Google TTS, foto e texto) combinado a mapa web interativo (`Express 5` + `Leaflet`).
- **Arquitetura Híbrida (Determinística + 8 APIs de LLM):** Reduzi alucinações numéricas e falhas de cota ao implementar 17 ferramentas determinísticas (`function calling`), fatiamento dinâmico de 11 dossiês curados a partir de referências Embrapa, 2 micro-agentes por pergunta composta e failover em 8 APIs de LLM (Groq, Gemini, Cerebras, GitHub Models, Mistral, OpenRouter, SambaNova e NVIDIA), cruzando dados reais da **NASA POWER** (`GWETROOT`/`GWETTOP`), **NASA GIBS WMTS** (MODIS NDVI/SMAP), Open-Meteo (FAO ET0 14d), IBGE (5.570 municípios / SIDRA PAM 5457), diesel UF e cotações (Notícias Agrícolas, CEASA-PR, AwesomeAPI).
- **Motor de Viabilidade, Gestão Rural & Testes:** Desenvolvi calculadora de ROI/viabilidade de insumos com trava matemática anti-contradição, rotação com trava regional anti-efeito manada, caderno/contas/lembretes, persistência híbrida Supabase + disco offline e validação por **5 suítes de testes automatizados**.

### **PersonSchool — Diagnóstico Pedagógico e Planejamento Adaptativo com IA**
*Arquiteto & Engenheiro Full-Stack | MVP em Produção na Vercel | 2026*
- **Arquitetura Full-Stack & RLS:** Arquitetei e publiquei aplicação em **Next.js 16 (App Router), React 19, TypeScript e Tailwind CSS v4** (16 páginas, 34 rotas REST e 12 tabelas PostgreSQL isoladas por Row-Level Security no Supabase).
- **IA Estruturada Anti-Alucinação:** Implementei pipeline `Output.object + Zod` via **Vercel AI SDK v7** com fallback em cascata (Gemini → Groq → OpenRouter) sob orçamento serverless (52s/60s), validado pelo auditor determinístico `question-validator` contra alternativas matematicamente equivalentes.
- **Portal do Aluno, KaTeX & Segurança:** Construí avaliação sem cadastro via código/QR (token SHA-256 `timingSafeEqual`, diagnóstico adaptativo em 2 etapas, 3 tentativas, sinais anti-cola e correção híbrida com sobrescrita docente), extração de ementas (`.pdf`/`.docx`/`.txt`/`.md` com magic bytes), renderização KaTeX, exportação `.docx`/A4, CSP/HSTS, scanner anti-segredos e **45 testes unitários em 11 suítes Vitest**.

### **Bodega do Vidigal — Sistema POS, KDS e Dashboard Financeiro Offline-First**
*Arquiteto de Software & Engenheiro Mobile | React Native 0.88 / Expo SDK 58 / Kotlin | 2026*
- **Servidor WebSocket Nativo em Kotlin (100% Sem Internet):** Desenvolvi app multiplataforma unindo POS, KDS e Dashboard financeiro offline em SQLite (`expo-sqlite`), implementando módulo nativo Android em **Kotlin** (`LocalHubModule` + `LocalHubWebSocketServer` via `Java-WebSocket` na porta 8080 + Config Plugin) embutido no APK com descoberta paralela de IP, pareamento QR (`expo-camera`) e reconexão exponencial entre Android (APK) e iOS (Expo Go).
- **Outbox Supabase, Operação & EAS Build:** Modelei persistência local transacional com fila Outbox para Supabase, contador consolidado de chapa, fila FIFO com alertas, rolagem automática sem perda de histórico e expurgo configurável; validei com **46 testes em 8 suítes Jest** e entreguei APK de produção Android via EAS Build + OTA via EAS Update.

### **OrenAI — SaaS B2B de Prospectividade Mineral & Artigo Científico (IEEE TSE)**
*Líder Técnico & Arquiteto MAS | [github.com/cauacreis/OrenAI](https://github.com/cauacreis/OrenAI) | 2025 – Presente*
- Arquitetei sistema Multi-Agentes (MAS/MoE) em contêineres Docker com ensemble **XGBoost/LightGBM + CNN** e interpretabilidade matemática via **SHAP** (100% dos alvos explicados), visualizador 3D em **Three.js/WebGL** e fluxo Human-in-the-Loop; coautor de artigo submetido à *IEEE Transactions on Software Engineering* (diagramas, modelagem e especificação formal).

### **GymFlow, LeadProspector, CoreSync CRM & MicroOS — Ecossistema Complementar**
*Engenharia Web, Agentes Autônomos, Java 21 & Sistemas Operacionais | 2025 – 2026*
- **GymFlow (*gymflow-weld.vercel.app*):** SaaS mobile-first em Next.js 14 / TypeScript / Capacitor com catraca QR rotativa (30s), Split A/B/C, GymBot AI (Gemini) e checkout Mercado Pago.
- **LeadProspector & LinkedinTalk:** Agentes autônomos em Python (Docker, Redis, PostgreSQL) integrando 9 fontes de dados e suporte dual a **Meta Business API** e Baileys; copiloto FastAPI/TS com CI/CD via GitHub Actions.
- **CoreSync CRM & NexoTrade-OS:** SaaS Multi-Tenant em **Java 21 / Spring Boot 3** (`TenantContext` via `ThreadLocal` JWT + Spring AOP + Telegram/Groq/Whisper) e engine Binance WebSockets com Virtual Threads.
- **MicroOS (*github.com/cauacreis/MicroOS*):** Microkernel x86 32-bit em C e Assembly (GAS) no QEMU via Multiboot, com paginação de 2 níveis, Ring 3, round-robin preemptivo (PIT 100Hz) e IPC por portas/mensagens.

---

## FORMAÇÃO ACADÊMICA, CERTIFICAÇÕES & IDIOMAS

- **Bacharelado em Engenharia de Software** — UniEVANGÉLICA (Anápolis, GO) · *Fev 2025 – Dez 2028 (Previsão) · 4º Período · Aulas noturnas (disponibilidade integral)*
  - **Liderança & Reconhecimentos:** Vice-Presidente do Diretório Acadêmico CodeUp; Diretor de Artes & Cultura (E-games / Robocode); Participação no **NASA Space Apps Challenge**; Finalista do **Start Agro Innovation 2025**; PuzzleWeek 2025; Coautor submetido à **IEEE TSE**.
- **Programador Desktop (SQL, C#, Java, POO, UML)** — Instituto Mix *(Out 2022 – Jun 2024 — Concluído)*
- **Certificações & Idiomas:** Scrum Fundamentals Certified (SFC™ — 03/2026) · Storytelling e Comunicação Técnica (2025) · Português (Nativo) · Inglês (Avançado — escrita científica, documentação e conversação profissional) · Espanhol (Básico).
