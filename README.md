<div align="center">

<img src="public/icons/icon-192.png" alt="Logo do VIDA+" width="96">

# VIDA+

**Acolhimento e escuta emocional, com cuidado, anonimato e segurança.**

[![React](https://img.shields.io/badge/React-19-20232A?logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)](https://vite.dev)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?logo=tailwindcss&logoColor=white)](https://tailwindcss.com)
[![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?logo=supabase&logoColor=white)](https://supabase.com)

[**Abrir o site**](https://vidamais-digital.netlify.app) · [**Ler a wiki**](docs/wiki/Home.md) · [**Instalar**](#como-rodar)

</div>

![Página inicial do VIDA+](docs/wiki/imagens/publico-inicio.webp)

> [!IMPORTANT]
> O VIDA+ oferece escuta, não diagnóstico nem tratamento. Em emergência, ligue **188** (CVV, 24 h) ou **192** (SAMU).

## Sobre

O VIDA+ aproxima quem precisa conversar de pessoas voluntárias. O atendimento acontece por chat em tempo real, e a plataforma também reúne grupos de apoio, exercícios de bem-estar, agendamento e contatos de ajuda. Uma equipe de moderação e administração acompanha a segurança.

## Funcionalidades

| Para quem busca apoio | Para quem acolhe | Para quem cuida da plataforma |
| --- | --- | --- |
| Conversa com voluntário | Fila por prioridade | Denúncias e medidas |
| Grupos por apelido | Chat com respostas rápidas | Pedidos de apoio urgentes |
| Humor, respiração e trilhas | Prontuário com anexos | Candidaturas e papéis |
| Agendamento | Agenda semanal | Relatórios e CSV |
| Plano de segurança | Impacto, selos e certificado | Logs e retenção de dados |

Também há botão SOS, busca com `Ctrl + K`, notificações, menu de acessibilidade, tema escuro e instalação como aplicativo.

## Telas

| Conversa | Bem-estar |
| --- | --- |
| ![Chat](docs/wiki/imagens/app-chat.webp) | ![Bem-estar](docs/wiki/imagens/app-bem-estar.webp) |
| **Fila do voluntário** | **Dashboard** |
| ![Fila](docs/wiki/imagens/vol-fila.webp) | ![Dashboard](docs/wiki/imagens/admin-dashboard.webp) |

*As pessoas e os números das imagens são fictícios.*

## Documentação

A [**wiki**](docs/wiki/Home.md) explica todas as telas e funções, com imagens.

- **Uso:** [usuário](docs/wiki/Area-do-usuario.md) · [voluntário](docs/wiki/Area-do-voluntario.md) · [moderador](docs/wiki/Area-do-moderador.md) · [administrador](docs/wiki/Area-do-administrador.md)
- **Sistema:** [arquitetura](docs/wiki/Arquitetura.md) · [banco de dados](docs/wiki/Banco-de-dados.md) · [segurança e privacidade](docs/wiki/Seguranca-e-privacidade.md)
- **Ajuda:** [mapa de telas](docs/wiki/Mapa-de-telas.md) · [perguntas frequentes](docs/wiki/Perguntas-frequentes.md)

## Como funciona por dentro

```mermaid
flowchart LR
  W[React no navegador] --> A[Supabase Auth]
  W --> D[(PostgreSQL + RLS)]
  W --> S[Storage privado]
  R[Realtime] --> W
  D --> R
```

O site é uma SPA publicada no Netlify que fala direto com o Supabase. As permissões de cada papel são aplicadas no banco.

## Como rodar

Você precisa de Node.js 22.12 ou mais novo e de um projeto no Supabase.

```bash
git clone https://github.com/victorsitta/vida-acolhimento-digital.git
cd vida-acolhimento-digital
npm install
```

Crie um arquivo `.env.local`:

```env
VITE_SUPABASE_URL=https://seu-projeto.supabase.co
VITE_SUPABASE_ANON_KEY=sua-chave-anon-publica
VITE_APP_URL=http://localhost:5173
```

No **SQL Editor** do Supabase, execute [`schema_completo.sql`](supabase/schema_completo.sql) e depois [`RODAR_TUDO.sql`](supabase/RODAR_TUDO.sql). Então:

```bash
npm run dev
```

O [guia de instalação](docs/wiki/Instalacao-e-deploy.md) explica o primeiro administrador, as rotinas automáticas e a publicação.

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia o desenvolvimento |
| `npm run build` | Gera a versão final em `dist/` |
| `npm run preview` | Abre a versão gerada |
| `npm run lint` | Verifica o código |

## Créditos

Projeto desenvolvido voluntariamente pela turma 841 do curso em enfermagem da EEEM Cônego João Batista Sorg, de Carazinho/RS, e demais voluntários, em 2026.
