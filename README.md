<div align="center">

# Move Alive

**Plataforma de gestão e acompanhamento para uma personal trainer e doula**
**Management and client-care platform for a personal trainer and doula**

[Português](#português) · [English](#english)

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%7C%20Auth%20%7C%20RLS-3ECF8E?logo=supabase&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20produ%C3%A7%C3%A3o%20%7C%20in%20production-success)

</div>

---

# Português

> Painel da profissional, aplicativo para as alunas (gestantes e puérperas) e cobrança integrada, em um só ecossistema. **Em produção, usado por clientes reais.**

Criado por **Thiago Valério Salustiano** com desenvolvimento assistido por IA, a partir da rotina real de uma profissional autônoma.

## Veja funcionando, sem cadastro

| Parte | Demonstração | Como entrar |
|---|---|---|
| Painel da profissional | [sistema.movealive.com.br/?demo=true](https://sistema.movealive.com.br/?demo=true) | Na tela de login, clique em **"Acessar Painel Demonstrativo"** |
| App da aluna (PWA) | [app.movealive.com.br/?demo=true](https://app.movealive.com.br/?demo=true) | Na tela de login, use o cartão **"Modo Demonstração"** |

**Como a demonstração funciona**

- Usa **dados 100% fictícios**. Nenhum dado de cliente real é exibido nem gravado.
- O banco de dados é **simulado em memória no seu navegador**. Ao recarregar, tudo volta ao estado inicial.
- A geração de treino por IA, as respostas de acolhimento e a cobrança são **simuladas**: nenhuma chamada real é feita a serviços externos.
- Sem `?demo=true`, o sistema funciona normalmente, com login real.

**Roteiro de 3 minutos**

1. **Painel → Início / Agenda:** veja o alerta de plantão de uma gestante na 38ª semana, o feed do app e as vagas de consulta.
2. **Painel → Gestão de Personal:** escolha uma aluna e use **Gerar Treino** (IA simulada).
3. **Painel → Tesouraria:** faturas pagas, pendentes e atrasadas.
4. **App → treino do dia:** ajuste a carga, conclua o treino e registre o esforço (RPE).
5. **App → diário emocional:** registre um sentimento e receba o acolhimento.

## Telas

> Capturas do modo demonstração, com dados fictícios.

| | |
|---|---|
| ![Início e agenda](docs/img/inicio.png)<br>**Início e agenda:** alertas de plantão 24h, aniversários, feed do app | ![Gestão de clientes](docs/img/clientes.png)<br>**Gestão de clientes:** ativas, inativas e histórico |
| ![Gestão de Personal](docs/img/personal.png)<br>**Gestão de Personal:** treinos montados com apoio de IA a partir da anamnese | ![Painel da Doula](docs/img/doula.png)<br>**Painel da Doula:** idade gestacional, jornada e plantão |
| ![Tesouraria](docs/img/tesouraria.png)<br>**Tesouraria:** contratos, cobranças e recebimentos | |

## O problema

A rotina de uma profissional autônoma estava espalhada em várias ferramentas: ficha de anamnese em uma plataforma, agenda em outra, treinos em arquivos, cobranças feitas à mão. Isso consome tempo e dificulta acompanhar cada aluna, principalmente gestantes e puérperas, que mudam de fase ao longo dos meses.

## A solução

Um ecossistema com três pontas, desenhado a partir dos contratos, dos planos de atendimento e da rotina real da profissional:

- **Painel da profissional:** cadastro de alunas, ciclos de treino, biblioteca de exercícios e vídeos, agenda de consultas, feed de treinos realizados, cobranças, estatísticas e controle de acesso.
- **App da aluna (PWA):** treino do dia com registro de esforço e feedback, diário emocional com apoio de IA, marcação de consultas, faturas com Pix e instalação guiada no Android e no iPhone.
- **Site institucional:** apresentação dos serviços (em desenvolvimento).

## Funcionalidades em destaque

- **Cobrança integrada ao Asaas:** Pix, cartão, parcelamento e cancelamento de cobranças pendentes, com modo simulação para testar sem emitir cobrança real.
- **Baixa automática e segura:** o webhook reconsulta o pagamento direto na API do Asaas antes de atualizar a fatura, para que um aviso forjado não marque nada como pago.
- **Régua de cobrança:** e-mails automáticos (Resend) para faturas pendentes ou atrasadas.
- **Acesso por situação financeira:** período de teste de 7 dias, bloqueio por inadimplência e desbloqueio quando o pagamento é confirmado *(o bloqueio está implementado e em fase de validação)*.
- **Treinos por ciclos:** ajuste de carga por série e registro de percepção de esforço (RPE).
- **Painel da Doula:** acompanhamento da idade gestacional, jornada da gestante (pré-natal, parto e pós-parto) e alerta de plantão 24h.
- **IA com cuidado:** as chamadas ao Gemini passam por uma Edge Function com fila de modelos e nova tentativa em outro modelo se um falhar. A chave de API nunca fica no navegador.

## Arquitetura

```mermaid
flowchart LR
  A["App da aluna - PWA (React + TypeScript)"] --> S
  B["Painel da profissional (JavaScript)"] --> S
  S["Supabase: Auth, Postgres com RLS, Edge Functions"] --> P["Asaas (Pix e cartão)"]
  P -- "webhook" --> S
  S --> E["Resend (e-mails)"]
  S --> G["Gemini API"]
```

## Decisões técnicas

| Decisão | Motivo |
|---|---|
| Segredos só em Edge Functions e Secrets do Supabase | Chaves de pagamento, e-mail e IA nunca vão para o navegador |
| Papéis (admin e aluna) e RLS em todas as tabelas | Cada aluna só acessa os próprios dados |
| Webhook que reconsulta o Asaas | O banco só muda com o que o provedor confirma |
| Reversão de cobranças criadas pela metade | Evita cobrança órfã se o registro no banco falhar |
| PWA em vez de app nas lojas | Publicação rápida, sem depender de aprovação; instalação guiada para o usuário |
| Modo demonstração com banco simulado no cliente | Recrutadores e interessados exploram o produto sem tocar em dados reais |

## Segurança e privacidade

O sistema lida com **dados de saúde de gestantes e puérperas**, então tratei a proteção como requisito, não como detalhe.

- **Controle de acesso:** autenticação com papéis (administradora e aluna) e RLS ligado em todas as tabelas, conferido com o Security Advisor do Supabase.
- **Auditoria de acessos do banco:** funções que estavam expostas a visitantes sem login foram fechadas, as tabelas ficaram sem nenhuma permissão para o papel anônimo, e regras de acesso redundantes ou frágeis foram removidas.
- **Formulário público enxuto:** o formulário de anamnese passou a apenas enviar e-mail, sem gravar nada no banco, o que eliminou a possibilidade de sobrescrever dados de alunas ou criar cadastros falsos por ele.
- **Dados sensíveis fora do front-end:** registros históricos ficam somente no banco, protegidos por RLS, e nunca no código que vai para o navegador.
- **Segredos fora do código:** chaves de pagamento, e-mail e IA ficam nos Secrets do Supabase.
- **Demonstração isolada:** o modo demo não faz chamadas ao banco real e usa apenas dados inventados. Todas as capturas de tela deste repositório vêm dele.

> O código-fonte está em repositórios privados, porque o sistema trata dados de saúde. Posso apresentar a arquitetura e o código em uma conversa técnica.

## Como foi construído

Desenvolvimento assistido por IA (Claude, Gemini, ChatGPT, Google AI Studio e Antigravity).

**Minhas responsabilidades:** entender a rotina da profissional, definir requisitos e regras de negócio, escolher a arquitetura, revisar o que a IA gerou, auditar a segurança do banco e validar os fluxos de uso, de pagamento e de acesso antes de cada publicação.

## Stack

| Camada | Tecnologias |
|---|---|
| App da aluna | React, TypeScript, Vite, PWA |
| Painel | HTML, CSS, JavaScript |
| Backend | Supabase (Postgres, Auth, RLS, Edge Functions em Deno/TypeScript) |
| Integrações | Asaas (pagamentos), Resend (e-mail), Google Gemini API |
| Publicação | Vercel, GitHub |

## Estado atual e próximos passos

- [x] Painel, app da aluna e cobrança em produção
- [x] Autenticação por papéis e RLS em todas as tabelas
- [x] Auditoria de segurança do banco
- [x] Modo demonstração com dados fictícios
- [ ] Validação ponta a ponta do bloqueio por inadimplência em produção
- [ ] Migração da anamnese para dentro do sistema
- [ ] Site institucional
- [ ] Testes automatizados (hoje a validação é manual, por fluxos de uso e de pagamento)
- [ ] Evolução para modelo SaaS, atendendo outras profissionais

---

# English

> An admin dashboard, a client app (for pregnant and postpartum clients) and integrated billing, in one ecosystem. **In production, used by real clients.**

Created by **Thiago Valério Salustiano** with AI-assisted development, based on the real routine of an independent professional.

## Try it with no sign-up

| Part | Demo | How to enter |
|---|---|---|
| Professional's dashboard | [sistema.movealive.com.br/?demo=true](https://sistema.movealive.com.br/?demo=true) | On the login screen, click **"Acessar Painel Demonstrativo"** |
| Client app (PWA) | [app.movealive.com.br/?demo=true](https://app.movealive.com.br/?demo=true) | On the login screen, use the **"Modo Demonstração"** card |

The interface is in Brazilian Portuguese, since the product serves Brazilian clients.

**How the demo works**

- It uses **100% fictional data**. No real client data is displayed or written.
- The database is **simulated in memory in your browser**. Reloading resets everything.
- AI workout generation, emotional-support replies and billing are **simulated**: no real calls are made to external services.
- Without `?demo=true`, the system runs normally with real login.

**3-minute tour**

1. **Dashboard → Início / Agenda:** see the on-call alert for a client at week 38, the app activity feed and open appointment slots.
2. **Dashboard → Gestão de Personal:** pick a client and click **Gerar Treino** (simulated AI).
3. **Dashboard → Tesouraria:** paid, pending and overdue invoices.
4. **App → today's workout:** adjust the load, finish the workout and log effort (RPE).
5. **App → emotional journal:** log a feeling and get a supportive reply.

## Screenshots

> Captured from the demo mode, with fictional data.

| | |
|---|---|
| ![Home and schedule](docs/img/inicio.png)<br>**Home and schedule:** 24h on-call alerts, birthdays, app feed | ![Client management](docs/img/clientes.png)<br>**Client management:** active, inactive and history |
| ![Personal training](docs/img/personal.png)<br>**Personal training:** workouts built with AI support from the intake form | ![Doula panel](docs/img/doula.png)<br>**Doula panel:** gestational age, journey and on-call status |
| ![Treasury](docs/img/tesouraria.png)<br>**Treasury:** contracts, charges and payments | |

## The problem

An independent professional's routine was scattered across tools: the intake form on one platform, the schedule on another, workouts in files, billing done by hand. That takes time and makes it hard to follow each client, especially pregnant and postpartum clients, who change phases over the months.

## The solution

A three-part ecosystem, designed from the professional's contracts, service plans and real routine:

- **Professional's dashboard:** client records, workout cycles, an exercise and video library, appointment scheduling, a feed of completed workouts, billing, statistics and access control.
- **Client app (PWA):** daily workout with effort and feedback logging, an AI-assisted emotional journal, appointment booking, invoices with Pix, and guided installation on Android and iPhone.
- **Institutional website:** presentation of the services (in development).

## Highlights

- **Asaas billing integration:** Pix, card, installments and cancellation of pending charges, with a simulation mode to test without issuing real charges.
- **Safe automatic settlement:** the webhook re-queries the payment directly from the Asaas API before updating the invoice, so a forged notification cannot mark anything as paid.
- **Dunning sequence:** automatic emails (Resend) for pending or overdue invoices.
- **Access by payment status:** a 7-day trial, blocking for overdue accounts and unblocking once payment is confirmed *(blocking is implemented and being validated)*.
- **Workout cycles:** per-set load adjustment and perceived-exertion logging (RPE).
- **Doula panel:** tracking of gestational age, the client's journey (prenatal, birth and postpartum) and a 24h on-call alert.
- **AI with care:** Gemini calls go through an Edge Function with a model queue and automatic retry on another model if one fails. The API key never reaches the browser.

## Architecture

```mermaid
flowchart LR
  A["Client app - PWA (React + TypeScript)"] --> S
  B["Professional's dashboard (JavaScript)"] --> S
  S["Supabase: Auth, Postgres with RLS, Edge Functions"] --> P["Asaas (Pix and card)"]
  P -- "webhook" --> S
  S --> E["Resend (emails)"]
  S --> G["Gemini API"]
```

## Technical decisions

| Decision | Reason |
|---|---|
| Secrets only in Edge Functions and Supabase Secrets | Payment, email and AI keys never reach the browser |
| Roles (admin and client) and RLS on every table | Each client can only access her own data |
| Webhook that re-queries Asaas | The database only changes with what the provider confirms |
| Rollback of half-created charges | Avoids orphan charges if the database write fails |
| PWA instead of store apps | Fast releases with no store approval; guided installation for users |
| Demo mode with a client-side simulated database | Recruiters and prospects can explore the product without touching real data |

## Security and privacy

The system handles **health data of pregnant and postpartum women**, so I treated protection as a requirement, not a detail.

- **Access control:** role-based authentication (admin and client) and RLS enabled on every table, checked with the Supabase Security Advisor.
- **Database access audit:** functions that were exposed to anonymous visitors were closed, tables were left with no permissions for the anonymous role, and redundant or fragile access rules were removed.
- **Lean public form:** the intake form now only sends an email and writes nothing to the database, which removed any chance of overwriting client data or creating fake records through it.
- **Sensitive data kept out of the front end:** historical records live only in the database, protected by RLS, and never in the code shipped to the browser.
- **Secrets out of the code:** payment, email and AI keys live in Supabase Secrets.
- **Isolated demo:** demo mode makes no calls to the real database and uses invented data only. Every screenshot in this repository comes from it.

> The source code is in private repositories because the system handles health data. I'm happy to walk through the architecture and code in a technical conversation.

## How it was built

AI-assisted development (Claude, Gemini, ChatGPT, Google AI Studio and Antigravity).

**My responsibilities:** understanding the professional's routine, defining requirements and business rules, choosing the architecture, reviewing what the AI generated, auditing the database security, and validating usage, payment and access flows before every release.

## Stack

| Layer | Technologies |
|---|---|
| Client app | React, TypeScript, Vite, PWA |
| Dashboard | HTML, CSS, JavaScript |
| Backend | Supabase (Postgres, Auth, RLS, Edge Functions in Deno/TypeScript) |
| Integrations | Asaas (payments), Resend (email), Google Gemini API |
| Deployment | Vercel, GitHub |

## Current status and next steps

- [x] Dashboard, client app and billing in production
- [x] Role-based authentication and RLS on every table
- [x] Database security audit
- [x] Demo mode with fictional data
- [ ] End-to-end validation of overdue-account blocking in production
- [ ] Moving the intake form into the system
- [ ] Institutional website
- [ ] Automated tests (validation is currently manual, through usage and payment flows)
- [ ] Evolution into a SaaS model serving other professionals

---

## Contato · Contact

**Thiago Valério Salustiano** · [LinkedIn](https://www.linkedin.com/in/thiagosalustiano) · [GitHub](https://github.com/thiago-salustiano) · thiagosalustiano@gmail.com
