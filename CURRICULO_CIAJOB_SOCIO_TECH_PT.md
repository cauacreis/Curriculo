# CAUÃ FELYPE CAETANO REIS
**Sócio de Tecnologia (CTO / Tech Lead) · Arquitetura Escalável, Mobile (Lojas), Segurança/LGPD & Produto**  
Itaguaru / Anápolis — GO (Disponibilidade para Goiânia · Híbrido/Presencial/Remoto) · (62) 9 9452-1953 · [caua.reis.dev@gmail.com](mailto:caua.reis.dev@gmail.com)  
[linkedin.com/in/cauafelypereis](https://linkedin.com/in/cauafelypereis) · [github.com/cauacreis](https://github.com/cauacreis) · [Portfólio / Vercel](https://gymflow-weld.vercel.app)

---

## RESUMO EXECUTIVO & PROPOSTA DE VALOR

Engenheiro de Software e Arquiteto Full-Stack & Mobile (4º período na UniEVANGÉLICA, aulas noturnas — disponibilidade integral) com histórico comprovado de **levar produtos do zero à produção real assumindo responsabilidade ponta a ponta** (arquitetura, banco de dados, segurança/LGPD, custo de nuvem e operação 24/7). Arquiteto de sistema financeiro em produção com **12 workers assíncronos, cache multicamada L1/L2, conformidade LGPD completa e 1.046 testes automatizados** (**Bot Trade CS / SKZ Trading**); criador de app mobile publicado em APK de produção (**Bodega do Vidigal** — React Native / Expo EAS + módulo nativo Kotlin + OTA); autor de plataforma web em produção com **Supabase PostgreSQL + RLS estrito** (**PersonSchool**); e criador de produto conversacional pensado para **público simples sem jargões técnicos** (**PersonalAgro** — áudio, mapas Leaflet e controle rígido de custo de APIs). Líder técnico no **OrenAI** (artigo submetido à **IEEE TSE**), certificado em **Scrum (SFC™)** e **Storytelling & Comunicação Técnica**, preparado para ser o dono da operação no lançamento em Goiânia, estruturar padrões de engenharia e escalar o time técnico conforme a tração do negócio.

---

## PILARES TÉCNICOS E DE GESTÃO PARA A OPERAÇÃO

- **Alta Escala, Cache & Controle de Custos:** Arquitetura orientada a redução de custos de servidor e APIs — cache L1 (RAM) + L2 (SQL), queries indexadas em PostgreSQL/MySQL, workers assíncronos com rate limiting, fallback/failover entre provedores externos e proxies de mapas/dados geoespaciais.
- **Mobile, Web/PWA para Lojas & Recursos Nativos:** React Native (Expo SDK 58 / **EAS Build & EAS Update OTA**), Capacitor Android (ponte Web/PWA → app nativo), módulos nativos em Kotlin, câmera (`expo-camera`), permissões de dispositivo, geolocalização/mapas (`Leaflet` / IBGE 5.570 municípios) e preparação de pipelines para publicação Google Play & App Store.
- **Segurança, Dados Sensíveis, LGPD & Antifraude:** **Fluxos completos de LGPD em produção** (termo, consentimento, exportação/exclusão), **Row-Level Security (RLS)** no Supabase PostgreSQL por perfil de usuário (ex.: contratante vs. prestador), criptografia AES-128-CBC + HMAC-SHA256 / Ed25519, Tokens SHA-256 (`timingSafeEqual`), 2FA/TOTP, CSP/HSTS e travas antifraude/antimá-fé em regras financeiras.
- **UX Simples (Nível WhatsApp) & Regras de Negócio:** Experiência comprovada desenhando fluxos sem jargões técnicos para usuários de baixa familiaridade digital (PersonalAgro), além de alternância de perfis, upload validado por **magic bytes** e máquinas de estado multi-módulo.
- **Ownership, Monitoramento & Liderança Técnica:** Operação 24/7 em VPS Linux (`PM2` watchdog, logs, saúde, CI/CD GitHub Actions, backups), liderança de time técnico (Code Review, GitFlow, documentação formal IEEE TSE), **Scrum (SFC™)** e tradução direta de trade-offs técnicos em custo de nuvem e impacto de faturamento para sócios comerciais/marketing.

---

## EXPERIÊNCIA EM PRODUÇÃO & PROJETOS COMPROVADOS

### **Bot Trade CS / SKZ Trading — Operação 24/7 & Cache L1/L2**
*Arquiteto de Software & Dono Técnico da Operação | [skztrading.com](https://skztrading.com) | Jul 2026 – Presente*
- **Arquitetura Resiliente & Baixo Custo em VPS:** Operei 12 serviços concorrentes em Python (`asyncio`, `aiohttp`, `aiomysql`) gerenciados por PM2 (`ecosystem.config.js`) com watchdog de saúde, rate limiting por chave e **cache em duas camadas (RAM L1 + MySQL L2)** para evitar estouro de requisições e custos em APIs externas.
- **LGPD, Segurança & Travas Antifraude:** Implementei **fluxos completos de conformidade LGPD** (termo, consentimento, exportação e remoção de dados), criptografia AES-128-CBC + HMAC-SHA256, assinatura Ed25519, 2FA/TOTP, proteção CSRF e travas financeiras anti-burla/breakeven — cobertos por **1.046 testes automatizados (`pytest`)**.

### **Bodega do Vidigal & GymFlow — Web/PWA → Mobile Nativo (EAS Build / Capacitor)**
*Arquiteto Mobile & Full-Stack | React Native 0.88 / Expo SDK 58 / Kotlin / Next.js | 2026*
- **Engenharia Mobile & Entrega em Produção (Bodega do Vidigal):** Desenvolvi app multiplataforma (React Native + TypeScript + módulo nativo Android em **Kotlin** + `expo-camera`) com **build de produção gerado via EAS Build**, atualizações instantâneas via **EAS Update (OTA)**, 46 testes automatizados (8 suítes Jest) e UX direta para operação sob pressão.
- **Conversão Web/PWA para App & Antifraude (GymFlow — [gymflow-weld.vercel.app](https://gymflow-weld.vercel.app)):** Construí plataforma mobile-first em Next.js/TypeScript integrada a **Capacitor** para empacotamento em loja Android, incluindo trava antifraude em tempo real (QR rotativo criptografado em memória a cada 30s) e checkout Mercado Pago.

### **PersonSchool — PostgreSQL RLS, Troca de Perfis, Upload Seguro & Auditoria**
*Arquiteto & Engenheiro Full-Stack | MVP em Produção na Vercel (Next.js 16 / Supabase) | 2026*
- **Controle de Acesso Rigoroso & Perfis:** Publiquei aplicação web (16 páginas, 34 rotas REST e **12 tabelas PostgreSQL com Row-Level Security no Supabase**) separando permissões por perfil, com validação estrita de uploads por **magic bytes**, tokens SHA-256 (`timingSafeEqual`), CSP/HSTS, scanner anti-vazamento de segredos e **45 testes unitários (Vitest)**.

### **PersonalAgro ("Zé Agro") — UX Simples (Sem Jargão), Mapas & Controle de Custos de API**
*Criador & Arquiteto | [github.com/cauacreis/PersonalAgro](https://github.com/cauacreis/PersonalAgro) · NASA Space Apps Challenge | 2026*
- **UX Intuitiva Nível WhatsApp & Mapas em Tempo Real:** Projetei experiência zero-fricção voltada a trabalhadores rurais (com tradução de termos técnicos para linguagem popular), combinada a **mapa web geoespacial interativo (`Express 5 + Leaflet`)**, base de 5.570 municípios IBGE e proxy de camadas sem estourar cotas de APIs externas.
- **Economia & Failover em Produção:** Estruturei fatiamento dinâmico de contexto e failover entre **8 provedores de API** com 5 suítes de testes automatizados para manter previsibilidade operacional e zero indisponibilidade.

### **OrenAI — Liderança Técnica, Documentação & Pesquisa Científica (IEEE TSE)**
*Líder Técnico & Arquiteto de Software | [github.com/cauacreis/OrenAI](https://github.com/cauacreis/OrenAI) | 2025 – Presente*
- Liderei arquitetura multi-agente Dockerizada e coautorizei artigo submetido à *IEEE Transactions on Software Engineering*, atuando diretamente na definição de padrões arquiteturais, modelagem de dados e comunicação técnica clara para tomada de decisão.

---

## FORMAÇÃO, LIDERANÇA & COMUNICAÇÃO DE NEGÓCIOS

- **Bacharelado em Engenharia de Software** — UniEVANGÉLICA (Anápolis, GO) · *4º Período (2025–2028) · Aulas noturnas (disponibilidade integral para Goiânia e remoto)*
  - **Liderança:** Vice-Presidente do Diretório Acadêmico CodeUp; Diretor de Artes & Cultura (gestão de equipes e eventos).
- **Trilha Programador Desktop (SQL, C#, Java, POO, UML)** — Instituto Mix *(2022–2024)*
- **Certificações & Idiomas:** **Storytelling e Comunicação Técnica** (UniEVANGÉLICA, 2025) · **Scrum Fundamentals Certified (SFC™)** (03/2026) · Português (Nativo) · Inglês (Avançado).
