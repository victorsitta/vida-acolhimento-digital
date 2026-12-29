# Perguntas frequentes

## Uso

**O VIDA+ substitui um psicólogo ou médico?**
Não. É um espaço de escuta. Em emergência, ligue 188 ou 192.

**Minha conversa é anônima?**
Os outros participantes não veem seu nome completo nem seu e-mail. A moderação e a administração podem ver, por segurança. Veja [quem vê o quê](Seguranca-e-privacidade.md#quem-vê-o-quê).

**Por que ainda estou na fila?**
É preciso que um voluntário aceite. Pedidos de crise e prioritários vêm primeiro. Você também pode [agendar](Area-do-usuario.md#agendar-appagendar).

**Por que minha conversa antiga está sem mensagens?**
As mensagens são apagadas 90 dias após o encerramento.

**Por que minha mensagem no grupo foi bloqueada?**
Ela pode conter telefone, e-mail, link ou ofensa grave, ou você passou de 15 mensagens por minuto.

**Como viro voluntário?**
Envie o formulário em [Ser voluntário](Area-do-usuario.md#ser-voluntário-appcandidatura) e aguarde a análise.

## Problemas técnicos

| Sintoma | O que conferir |
| --- | --- |
| Tela sem dados ou erro de tabela | Se os dois scripts SQL foram executados, na ordem |
| Link de senha abre o site errado | `VITE_APP_URL` e as URLs permitidas no Supabase |
| Mensagens demoram | Conexão e Realtime no Supabase |
| Avisos do navegador não chegam | Permissão do site no navegador |
| Não há horários para agendar | Se algum voluntário marcou disponibilidade |
| Limpeza ou lembretes não rodam | Se o `pg_cron` está ativo |
| Rota abre 404 após publicar | Se o redirecionamento para `index.html` está ativo |

## Limitações conhecidas

- **Marcar em análise**, no detalhe da candidatura, registra uma recusa.
- Em **Preferências**, as chaves de notificações e de redução de animações ainda não são salvas. Use o sino e o menu de acessibilidade.
- Em **Privacidade**, o botão **Solicitar exclusão de dados** só mostra um aviso. Use **Excluir minha conta**.
- A detecção de risco usa palavras e pode não reconhecer uma situação grave.
- Ainda não há testes automatizados.
