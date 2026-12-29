# Arquitetura

O VIDA+ é um aplicativo de página única (SPA) que fala direto com o Supabase. Não há servidor próprio no caminho principal.

```mermaid
flowchart TB
  subgraph Navegador
    T[Telas em src/routes] --> S[Serviços em src/services]
    S --> C[client.ts]
    C --> A[supabaseAdapter.ts e featuresAdapter.ts]
  end
  A --> DB[(PostgreSQL + RLS)]
  A --> AU[Supabase Auth]
  A --> ST[Storage privado]
  RT[Supabase Realtime] --> T
  DB --> RT
```

## Tecnologias

| Camada | Escolha |
| --- | --- |
| Interface | React 19 e TypeScript |
| Build | Vite 8 |
| Rotas e dados | TanStack Router e TanStack Query |
| Visual | Tailwind CSS 4, shadcn/ui e Radix UI |
| Formulários | React Hook Form e Zod |
| Movimento e gráficos | Framer Motion e Recharts |
| Dados | Supabase: PostgreSQL, Auth, Realtime e Storage |
| Hospedagem | Netlify |

## Pastas

```text
src/
  routes/        uma tela por arquivo
  layouts/       estrutura pública e interna
  components/    chat, bem-estar, PWA, itens comuns e base visual
  contexts/      perfil e tema
  hooks/         acesso, tempo real, fila e conexão
  services/      funções usadas pelas telas
  services/api/  cliente e adaptadores do Supabase
  lib/           risco, retenção, trilhas, acessibilidade e CSV
  types/         tipos compartilhados
supabase/        esquema, correções e dados de exemplo
public/          ícones, manifesto, service worker e tela offline
docs/wiki/       esta documentação
```

## Como uma chamada funciona

1. A tela chama uma função de `src/services`.
2. A função usa um caminho no estilo REST, como `/conversations`.
3. O adaptador transforma esse caminho em consulta ou função do Supabase.
4. O banco confere as permissões e responde.

Se o Supabase não estiver configurado, ou se o adaptador não atender ao caminho, o cliente tenta a API antiga em `VITE_API_BASE_URL`. É um caminho legado.

## Tempo real

Chat, grupos, fila, presença e notificações usam o Supabase Realtime. Chat e fila também consultam o servidor de tempos em tempos, para se recuperar de quedas de conexão.

## Acesso às telas

`src/hooks/useAuthGuard.ts` direciona cada papel para sua área. É uma conveniência da interface; quem protege os dados são as políticas do banco.

## Como criar uma tela

1. Crie o arquivo em `src/routes`; o ponto vira barra (`app.perfil.tsx` → `/app/perfil`).
2. Chame `useAuthGuard()` se ela exigir login.
3. Use `AppShell` e os componentes de `src/components`.
4. Coloque o acesso a dados em `src/services`.
5. Inclua a tela no menu e no [mapa de telas](Mapa-de-telas.md).

`src/routeTree.gen.ts` é gerado automaticamente e não deve ser editado.

## Documentos antigos

Os outros arquivos de `docs/` registram fases anteriores, com servidor no Render ou hospedagem no Cloudflare. Se algo for diferente do que está aqui, siga esta wiki.
