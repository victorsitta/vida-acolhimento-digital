# Área do voluntário

Área de quem acolhe. Começa em `/vol`, e também abre para moderadores e administradores.

**Nesta página:** [Painel](#painel-vol) · [Fila](#fila-volfila) · [Atendimento](#atendimento-volchatid) · [Prontuário](#prontuário) · [Apoio](#pedir-apoio) · [Histórico](#histórico-volhistorico) · [Agenda](#agenda-volagenda) · [Avaliações](#avaliações-volavaliacoes) · [Meu impacto](#meu-impacto-volimpacto) · [Denúncias](#denúncias-voldenuncias) · [Candidatura](#candidatura-volcandidatura)

## Painel (`/vol`)

![Painel do voluntário](imagens/vol-painel.webp)

- **Situação:** online, ocupado ou offline.
- **Números:** atendimentos de hoje, total e nota média.
- **Atendimentos em andamento**, com botão para voltar.
- **Fila de espera**, com botão para aceitar.
- **Reportes à administração**, com a resposta recebida.

## Fila (`/vol/fila`)

![Fila de atendimento](imagens/vol-fila.webp)

A ordem é: **crise**, depois **prioritária**, depois **normal**. Em cada grupo, vem primeiro quem espera há mais tempo. O cronômetro mostra a espera, e é possível ligar aviso sonoro e do navegador.

Ao tocar em **Aceitar**, a conversa passa a ser sua e sai da fila dos demais.

## Atendimento (`/vol/chat/:id`)

![Atendimento](imagens/vol-chat.webp)

Tem tudo o que existe no [chat do usuário](Area-do-usuario.md#chat-appchatid) e mais:

| Função | Para que serve |
| --- | --- |
| Respostas rápidas | Frases prontas, que você pode editar |
| Prontuário | Consultar e registrar o cuidado |
| Apoio | Chamar a moderação durante a conversa |
| Risco | Marcar como baixo, médio, alto ou imediato |
| Alerta automático | Faixa exibida quando a mensagem indica risco |
| Encerrar | Terminar e registrar a nota do atendimento |

### Prontuário

![Prontuário](imagens/vol-prontuario.webp)

Reúne os registros anteriores da pessoa. Cada registro tem título, nível de risco, relato, conduta e até **8 anexos de 10 MB**. Voluntários, moderadores e administradores podem ver; os acessos ficam registrados nos logs.

### Pedir apoio

![Pedir apoio](imagens/vol-apoio.webp)

Envia um pedido à moderação, com observação e opção de urgência, sem interromper a conversa.

## Histórico (`/vol/historico`)

![Histórico do voluntário](imagens/vol-historico.webp)

Mostra seus atendimentos, com busca, conversa, prontuário e exportação em CSV.

## Agenda (`/vol/agenda`)

![Agenda](imagens/vol-agenda.webp)

- Marque na grade semanal quando pode atender, das 8 h às 22 h (horário de Brasília).
- Veja e conclua os agendamentos.
- Assuma pedidos que ainda não têm voluntário.
- Se não puder comparecer, **libere** o horário. O sistema procura outro voluntário livre; se não houver, cancela e avisa a pessoa.

## Avaliações (`/vol/avaliacoes`)

![Avaliações do voluntário](imagens/vol-avaliacoes.webp)

Mostra as notas e os comentários recebidos.

## Meu impacto (`/vol/impacto`)

![Meu impacto](imagens/vol-impacto.webp)

Mostra pessoas acolhidas, horas de escuta, nota média e dias seguidos. O **certificado** pode ser impresso.

| Selo | Como conquistar |
| --- | --- |
| Primeira escuta | Concluir o primeiro atendimento |
| 10 atendimentos | Concluir 10 |
| 50 atendimentos | Concluir 50 |
| Nota máxima | Receber 5 estrelas |
| Excelência | Média de pelo menos 4,5 em 10 avaliações |
| 10 horas | Somar 10 horas de escuta |
| Constância | Atender por 3 dias seguidos |

## Denúncias (`/vol/denuncias`)

![Denúncias do voluntário](imagens/vol-denuncias.webp)

Permite relatar um problema e acompanhar a resposta.

## Candidatura (`/vol/candidatura`)

![Candidatura do voluntário](imagens/vol-candidatura.webp)

Mostra sua jornada e permite se candidatar à moderação. O endereço antigo `/vol/moderador` leva a esta tela.
