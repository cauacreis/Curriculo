# CAUÃ FELYPE CAETANO REIS
**Desenvolvedor de IA & Integração WhatsApp · Voz/Áudio Acessível, RAG, APIs & LGPD**  
Goiás — Brasil (100% Remoto · PJ) · (62) 9 9452-1953 · [caua.reis.dev@gmail.com](mailto:caua.reis.dev@gmail.com)  
[linkedin.com/in/cauafelypereis](https://linkedin.com/in/cauafelypereis) · [github.com/cauacreis](https://github.com/cauacreis) · [Portfólio / Vercel](https://gymflow-weld.vercel.app)

---

## RESUMO PROFISSIONAL

Engenheiro de Software e Desenvolvedor Full-Stack & IA com experiência prática comprovada construindo **assistentes multimodais no WhatsApp voltados a produtores rurais e público com baixa familiaridade de leitura**. Criador do **PersonalAgro ("Zé Agro")** (contexto **NASA Space Apps Challenge**), gateway WhatsApp zero-app/zero-login com fluxo completo de **áudio acessível (FFmpeg, Whisper STT e TTS com tradução fonética)**, visão de imagens, arquitetura híbrida determinística (17 ferramentas, fatiamento de base de conhecimento e failover entre 8 APIs de LLM) e gestão financeira/crédito no campo. Experiência direta com **Meta Business API (Cloud API)**, webhooks e máquinas de estado com transbordo humano no **LeadProspector**; isolamento estrito de dados por perfil de usuário (**PostgreSQL RLS**) e confirmação/sobrescrita humana no **PersonSchool** (Next.js 16 em produção); e conformidade **LGPD em produção** (termos, consentimento, exportação/remoção de dados e criptografia AES-128-CBC + HMAC-SHA256) com **1.046 testes automatizados** no **Bot Trade CS / SKZ Trading**. Disponibilidade integral para atuação PJ remota e entrega em 90 dias para homologação.

---

## COMPETÊNCIAS-CHAVE PARA O PROJETO (OSCIP AMAZÔNIA)

- **WhatsApp, API Oficial & Transbordo:** Meta Business API (Cloud API), Webhooks transacionais, Templates de Notificação/Alertas (vencimentos e pendências), Baileys, Máquinas de Estado Conversacionais e Handoff Humano com preservação integral de histórico.
- **IA Generativa, RAG & Acessibilidade por Voz:** LLMs (OpenAI, Claude, Gemini, Groq, Cerebras, OpenRouter), Function Calling (Tool Use), RAG com fatiamento dinâmico de contexto, Guardrails Anti-Alucinação e Confirmação Explícita antes de mutações; Pipeline de Voz Rural (`FFmpeg` + Whisper STT + `edge-tts` `.ogg` / Google TTS com tradução fonética) e Visão Computacional.
- **Plataforma Web, APIs & Persistência:** Node.js (ESM, Express 5), TypeScript, Next.js 16 / React 19, Python (FastAPI, `asyncio`), PostgreSQL / Supabase (Auth SSR, Row-Level Security por perfil de usuário), MySQL 8, Redis, SQLite (Offline-First / Outbox).
- **LGPD, Segurança & Confiabilidade:** Fluxos completos de conformidade LGPD (termo, consentimento, exportação e remoção de dados), Criptografia AES-128-CBC + HMAC-SHA256 / Ed25519, Tokens SHA-256 (`timingSafeEqual`), 2FA/TOTP, CSRF, Rate Limiting e Testes Automatizados (`pytest`, `Vitest`, `Jest` — 1.137+ testes somados).

---

## PORTFÓLIO DE CHATBOTS, IA & SISTEMAS EM PRODUÇÃO

### **PersonalAgro ("Zé Agro") — Assistente Agronômico & Financeiro Multimodal no WhatsApp**
*Criador & Engenheiro Full-Stack / IA | [github.com/cauacreis/PersonalAgro](https://github.com/cauacreis/PersonalAgro) · NASA Space Apps Challenge | 2026*
- **Atendimento por Áudio, Foto e Texto para Público Rural:** Construí gateway conversacional no WhatsApp sem necessidade de aplicativo ou login (Node.js/Baileys + mapa web Express 5/Leaflet), processando áudio recebido com limpeza via `FFmpeg`, transcrição **Whisper**, análise visual de fotos e resposta automática em áudio `.ogg` (`edge-tts` com tradutor fonético para termos técnicos + fallback Google TTS).
- **Arquitetura Híbrida (RAG Fatiado + 17 Ferramentas + Failover Multi-LLM):** Eliminei chutes numéricos da IA implementando 17 ferramentas determinísticas (`function calling`), fatiamento dinâmico por tópico sobre 11 dossiês agronômicos curados (referências Embrapa), 2 micro-agentes para perguntas compostas e failover automático em 8 APIs de LLM (Groq, Gemini, Cerebras, GitHub Models, Mistral, OpenRouter, SambaNova e NVIDIA), cruzando dados reais da NASA POWER/GIBS, Open-Meteo, IBGE (5.570 municípios / SIDRA PAM), diesel UF e cotações.
- **Gestão Financeira Rural, Alertas & Testes:** Implementei calculadora de viabilidade/ROI para crédito e insumos com trava anti-contradição matemática, caderno de campo, contas, lembretes automatizados, persistência híbrida Supabase + disco local offline e validação por **5 suítes de testes automatizados**.

### **LeadProspector — Agente WhatsApp com Meta Business API, Webhooks & Transbordo**
*Arquiteto de Software & Engenheiro de IA | [github.com/cauacreis/LeadProspector](https://github.com/cauacreis/LeadProspector) · Open Source | 2025 – 2026*
- **Meta Cloud API & Histórico Estruturado:** Desenvolvi agente autônomo em Python 3.11, Docker Compose, PostgreSQL e Redis com suporte dual à **Meta Business API (Cloud API oficial)** e Baileys via webhooks, mantendo histórico completo das conversas e contexto por usuário em banco relacional.
- **Máquina de Estados & Passagem para Humano:** Modelei máquina de estados de 8 estágios com qualificação híbrida (regras determinísticas 40% + LLM 60%), detecção de objeções e roteamento seguro para atendimento humano preservando toda a trilha da conversa.

### **PersonSchool — Plataforma Web com IA Estruturada, RLS por Perfil & Anti-Alucinação**
*Arquiteto & Engenheiro Full-Stack | MVP em Produção na Vercel | 2026*
- **Controle por Perfil (RLS) & Fallback Multi-LLM:** Publiquei aplicação web (Next.js 16, React 19, TypeScript, 34 rotas REST e 12 tabelas PostgreSQL isoladas por **Row-Level Security**) com geração estruturada via Vercel AI SDK v7 (`Output.object + Zod`) e fallback em cascata (Gemini → Groq → OpenRouter).
- **Auditoria Determinística & Revisão Humana:** Implementei auditor determinístico anti-alucinação (`question-validator`), acesso por token SHA-256 (`timingSafeEqual`), sobrescrita humana sobre saídas de IA, CSP/HSTS, magic bytes e **45 testes em 11 suítes Vitest**.

### **Bot Trade CS / SKZ Trading — Operação 24/7, Conformidade LGPD & 1.046 Testes**
*Desenvolvedor Full-Stack & Arquiteto | [skztrading.com](https://skztrading.com) | Jul 2026 – Presente*
- **Fluxos LGPD & Segurança Financeira em Produção:** Construí SPA React 19 + API REST PHP/MySQL 8 com **endpoints completos de LGPD** (termo, consentimento, exportação e remoção de dados), criptografia AES-128-CBC + HMAC-SHA256 (MAC-then-Decrypt), 2FA/TOTP, CSRF timing-safe e alertas/bloqueios financeiros automatizados via webhooks PIX.
- **Confiabilidade & 1.046 Testes Automatizados:** Mantive cluster de 12 workers Python assíncronos via PM2 com rate limiting e watchdog de saúde, coberto por **1.046 casos em `pytest`** (unitários, concorrência e adversariais).

### **Bodega do Vidigal & OrenAI (IEEE TSE) — Offline-First & Human-in-the-Loop**
*Engenharia Mobile & Pesquisa Científica | 2025 – 2026*
- **Resiliência em Baixa Conectividade (Bodega do Vidigal):** App React Native + servidor WebSocket nativo Android em **Kotlin** com fila Outbox em SQLite para sincronização eventual com Supabase e **46 testes Jest** (útil para contextos rurais/amazônicos com internet instável).
- **OrenAI (IEEE TSE):** Coautor de artigo científico submetido à revista *IEEE Transactions on Software Engineering* sobre arquitetura multi-agente Dockerizada, IA Explicável (SHAP) e fluxos Human-in-the-Loop.

---

## FORMAÇÃO, RECONHECIMENTO AGRO & CERTIFICAÇÕES

- **Bacharelado em Engenharia de Software** — UniEVANGÉLICA (Anápolis, GO) · *4º Período (2025–2028) · Aulas noturnas (disponibilidade integral PJ)*
  - **Reconhecimentos Agro & Tech:** Finalista do **Start Agro Innovation 2025** · **NASA Space Apps Challenge** (PersonalAgro) · Vice-Presidente do Diretório Acadêmico CodeUp.
- **Trilha Programador Desktop (SQL, C#, Java, POO, UML)** — Instituto Mix *(2022–2024)*
- **Certificações & Idiomas:** Scrum Fundamentals Certified (SFC™ — 03/2026) · Storytelling e Comunicação Técnica (2025) · **Português (Nativo)** · **Inglês (Avançado)**.
