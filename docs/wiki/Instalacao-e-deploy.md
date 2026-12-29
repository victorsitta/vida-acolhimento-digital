# Instalação e deploy

## Rodar no computador

Você precisa de **Node.js 22.12** ou mais novo e de um projeto no [Supabase](https://supabase.com).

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

```bash
npm run dev
```

Abra o endereço mostrado no terminal. Se a porta for outra, ajuste `VITE_APP_URL`.

> [!WARNING]
> O repositório traz um `.env` com a configuração do projeto online. Sem o seu `.env.local`, o ambiente de desenvolvimento usará esse banco.

## Variáveis

| Variável | Uso |
| --- | --- |
| `VITE_SUPABASE_URL` | Endereço do projeto |
| `VITE_SUPABASE_ANON_KEY` | Chave pública `anon` |
| `VITE_APP_URL` | Endereço usado nos links de e-mail |
| `VITE_API_BASE_URL` | Opcional; API antiga |

Tudo que começa com `VITE_` vai para o navegador. **Nunca** coloque ali a chave `service_role` nem outra senha.

## Preparar o Supabase

1. No **SQL Editor**, execute `supabase/schema_completo.sql`.
2. Depois, execute `supabase/RODAR_TUDO.sql`.
3. Em **Authentication → URL Configuration**, informe o endereço do site e permita `/nova-senha`.
4. Ative o `pg_cron` em **Database → Extensions** para as rotinas automáticas. Se ele foi ativado depois do passo 2, execute `RODAR_TUDO.sql` de novo.
5. Crie sua conta pelo site e defina o primeiro administrador:

```sql
update public.users set role = 'administrador'
where id = (select id from auth.users where email = 'voce@exemplo.com');
```

## Comandos

| Comando | O que faz |
| --- | --- |
| `npm run dev` | Inicia o desenvolvimento |
| `npm run build` | Gera a versão final em `dist/` |
| `npm run build:dev` | Gera uma versão em modo de desenvolvimento |
| `npm run preview` | Abre a versão gerada |
| `npm run lint` | Verifica o código |
| `npm run format` | Formata os arquivos |

O projeto ainda não tem testes automatizados.

## Publicar no Netlify

O [`netlify.toml`](../../netlify.toml) já define Node 22, comando `npm run build`, pasta `dist`, rotas da SPA e cache.

1. Importe o repositório no Netlify.
2. Cadastre as variáveis com os valores de produção.
3. Publique.
4. Atualize as URLs permitidas no Supabase.

Depois, confira login, recuperação de senha, fila, chat e uma rota aberta diretamente, como `/login`.
