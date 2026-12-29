# Área do administrador

Acesso à gestão da plataforma, a partir de `/admin`. O administrador também abre as áreas do voluntário e do moderador.

## Dashboard (`/admin`)

![Dashboard](imagens/admin-dashboard.webp)

- Usuários, voluntários online, conversas do dia e satisfação.
- Horários de pico, situação dos atendimentos e conversas da semana.
- Conversas ativas e espera média.
- Abas de reportes de voluntários (com resposta), denúncias e histórico de cuidado.

## Candidaturas (`/admin/candidaturas`)

![Candidaturas](imagens/admin-candidaturas.webp)

Pesquise, filtre, aprove várias de uma vez e exporte em CSV.

### Detalhe (`/admin/candidaturas/:id`)

![Detalhe da candidatura](imagens/admin-candidatura.webp)

Mostra as respostas e permite aprovar ou recusar. Ao aprovar, o papel da pessoa muda e ela é avisada.

> [!WARNING]
> Por enquanto, não use **Marcar em análise** nesta tela: o botão registra a candidatura como recusada. Veja as [limitações conhecidas](Perguntas-frequentes.md#limitações-conhecidas).

## Candidaturas à moderação (`/admin/moderadores`)

Usa a mesma lista e o mesmo detalhe (`/admin/moderadores/:id`) para voluntários que querem ser moderadores.

## Usuários (`/admin/usuarios`)

![Usuários](imagens/admin-usuarios.webp)

Pesquise e filtre pessoas, veja detalhes, mude o papel, marque a conta como banida ou a reative, e exporte em CSV. Ninguém pode mudar o próprio papel.

## Grupos (`/admin/comunidades`)

![Grupos](imagens/admin-grupos.webp)

Crie, edite, pause ou arquive grupos.

### Detalhe (`/admin/comunidades/:id`)

![Detalhe do grupo](imagens/admin-grupo.webp)

Reúne dados, combinados, participantes e mensagens.

## Conversas (`/admin/historico`)

![Conversas](imagens/admin-conversas.webp)

Funciona como o [histórico da moderação](Area-do-moderador.md#conversas-modhistorico).

## Avaliações (`/admin/avaliacoes`)

![Avaliações](imagens/admin-avaliacoes.webp)

Mostra a satisfação e os comentários de toda a plataforma.

## Relatório mensal (`/admin/relatorios`)

![Relatório mensal](imagens/admin-relatorios.webp)

Compara o mês escolhido com o anterior. Pode ser exportado em CSV, impresso ou salvo em PDF.

## Logs (`/admin/logs`)

![Logs de auditoria](imagens/admin-logs.webp)

Mostra os últimos 1.000 eventos, atualizados a cada 15 segundos. Há busca, cinco categorias, filtro por período, detalhe e CSV.

## Privacidade e retenção (`/admin/retencao`)

![Retenção de dados](imagens/admin-retencao.webp)

Mostra quantos registros passaram do prazo e permite executar a limpeza na hora. O que for apagado não pode ser recuperado. Conheça os [prazos](Seguranca-e-privacidade.md#por-quanto-tempo-os-dados-ficam).
