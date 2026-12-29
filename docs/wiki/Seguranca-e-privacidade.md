# Segurança e privacidade

## Quem vê o quê

| Informação | Usuário | Voluntário | Moderador | Administrador |
| --- | :---: | :---: | :---: | :---: |
| Próprias conversas | Sim | Sim | Sim | Sim |
| Conversas de atendimento de outros | Não | Não | Sim | Sim |
| Apelido nos grupos | Sim | Não acessa | Sim | Sim |
| Nome e e-mail das pessoas atendidas | Não | Não | Sim | Sim |
| Prontuário | Não | Sim | Sim | Sim |
| Logs e retenção | Não | Não | Não | Sim |

O nome do voluntário aparece para a pessoa atendida. Nas conversas, o voluntário vê o apelido da pessoa; quando não há apelido, vê o nome de exibição.

**Anonimato** aqui significa que outros participantes não veem sua identidade. A equipe autorizada pode acessá-la para cuidar da segurança.

## Proteções no servidor

- As permissões são aplicadas no banco, com Row Level Security, e não só na tela.
- Ninguém muda o próprio papel.
- Conversas encerradas não aceitam mensagens.
- Os atendimentos aceitam até 30 mensagens por minuto, e os grupos, 15.
- Os grupos bloqueiam telefone, e-mail, links e ofensas graves.
- Anexos do prontuário ficam em armazenamento privado.
- Ações sensíveis são registradas nos logs.

## Sinais de risco

Quando uma mensagem de atendimento contém termos de risco:

1. a conversa é sinalizada e recebe prioridade de **crise**;
2. voluntário, moderadores e administradores são avisados;
3. a pessoa vê os telefones 188 e 192.

Avisos repetidos da mesma conversa são limitados a um a cada 10 minutos.

> [!CAUTION]
> A detecção usa palavras e pode falhar. Ela não substitui a atenção da equipe nem um serviço de emergência.

## Por quanto tempo os dados ficam

| Dado | Prazo |
| --- | --- |
| Mensagens de atendimento | 90 dias após o encerramento |
| Mensagens de grupos | 180 dias |
| Logs | 365 dias |
| Notificações | 90 dias |

Uma rotina diária faz a limpeza quando o `pg_cron` está ativo. O administrador também pode executá-la em `/admin/retencao`.

## Direitos da pessoa

Em `/app/privacidade`, é possível baixar os dados, consultar consentimentos e excluir a conta. A exclusão anonimiza o cadastro e impede um novo login.

## Encontrou uma falha?

Não publique dados pessoais nem detalhes que permitam explorar o problema em uma issue aberta. Avise os responsáveis pelo projeto de forma privada.
