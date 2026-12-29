# Área do usuário

Área de quem procura acolhimento. Começa em `/app`, e qualquer pessoa com conta pode abri-la.

**Nesta página:** [Início](#início-app) · [Conversar](#conversar-appconversar) · [Chat](#chat-appchatid) · [Grupos](#grupos-de-apoio-appcomunidades) · [Bem-estar](#bem-estar-appbem-estar) · [Agendar](#agendar-appagendar) · [Meu plano](#meu-plano-appplano-seguranca) · [Onde buscar ajuda](#onde-buscar-ajuda-appajuda) · [Histórico](#histórico-apphistorico) · [Denúncias](#denúncias-appdenuncias-e-appdenuncia) · [Ser voluntário](#ser-voluntário-appcandidatura) · [Perfil](#perfil-appperfil) · [Preferências](#preferências-apppreferencias) · [Privacidade](#privacidade-appprivacidade)

## Início (`/app`)

![Início do usuário](imagens/app-inicio.webp)

- **Conversa em andamento:** faixa verde para voltar ao chat ou à fila.
- **Primeiros passos:** check-in, grupo, conversa e apelido.
- **Atalhos:** Conversar agora, Grupos de apoio e Bem-estar.
- **Atividade recente:** as últimas conversas e a situação de cada uma.
- **Dica de hoje**, telefones **188** e **192** e convite para ser voluntário.

## Conversar (`/app/conversar`)

![Antes de entrar na fila](imagens/app-conversar.webp)

1. Toque em **Entrar na fila**.
2. Acompanhe sua posição e os voluntários online.
3. Quando alguém aceitar, a conversa é aberta.

![Aguardando um voluntário](imagens/app-fila-espera.webp)

É possível **cancelar a espera** a qualquer momento. Depois de 3 horas sem atendimento, o pedido é tratado como desistência e sai da fila.

## Chat (`/app/chat/:id`)

![Chat do usuário](imagens/app-chat.webp)

| Função | Como funciona |
| --- | --- |
| Mensagens | Chegam em tempo real, com até 2.000 caracteres cada |
| Digitando | Mostra quando a outra pessoa está escrevendo |
| Responder | Cita uma mensagem específica |
| Emojis e figurinhas | Ficam no botão ao lado do texto |
| Cores | Dourado, Oceano, Floresta, Rosa ou Lavanda; a outra pessoa também vê |
| Reenviar | Aparece quando uma mensagem falha |
| Denunciar | Leva o relato à moderação |
| Encerrar | Termina a conversa e abre a avaliação de 1 a 5 estrelas, com comentário opcional |

Se o texto indicar risco, a tela mostra os telefones 188 e 192. Veja [como o risco é tratado](Seguranca-e-privacidade.md#sinais-de-risco).

## Grupos de apoio (`/app/comunidades`)

![Lista de grupos](imagens/app-grupos.webp)

Lista os grupos disponíveis, com tema e número de participantes. Entre em um para conversar.

### Dentro do grupo (`/app/comunidades/:id`)

![Conversa em grupo](imagens/app-grupo.webp)

- Os participantes veem somente o **apelido** uns dos outros.
- A lateral mostra quem está online e os combinados do grupo.
- Toda mensagem pode ser **denunciada**.
- Telefones, e-mails, links e ofensas graves são bloqueados.
- O limite é de 15 mensagens por minuto.

A moderação pode denunciar um participante ou encaminhá-lo para atendimento. O encaminhamento entra na fila como prioritário. Voluntários não têm acesso aos grupos.

## Bem-estar (`/app/bem-estar`)

A tela tem três abas.

### Hoje

![Check-in de humor](imagens/app-bem-estar.webp)

- **Check-in:** cinco níveis de humor, com nota particular opcional.
- **Últimos 7 dias:** gráfico do humor.
- **Sequência:** dias seguidos, com celebração em 3, 7, 14 e 30 dias.
- **Respiração guiada:** 4-4-6, quadrada e 4-7-8.

### Trilhas de 7 dias

![Trilhas de 7 dias](imagens/app-trilhas.webp)

Há trilhas de **sono, ansiedade, gratidão e autocuidado**. Cada dia é liberado após concluir o anterior, e é possível desfazer uma conclusão. O endereço antigo `/app/trilhas` leva a esta tela.

### Técnicas rápidas

![Técnicas rápidas](imagens/app-tecnicas.webp)

Reúne cinco exercícios curtos para momentos difíceis.

## Agendar (`/app/agendar`)

![Agendamento](imagens/app-agendar.webp)

1. Escolha um horário livre dos próximos 10 dias.
2. Se quiser, conte o assunto em até 300 caracteres.
3. Confirme.

O sistema escolhe o voluntário disponível com menos compromissos; em caso de empate, sorteia. São permitidos até **3 agendamentos abertos**, e todos podem ser cancelados. Um lembrete é enviado perto do horário.

## Meu plano (`/app/plano-seguranca`)

![Plano de segurança](imagens/app-plano-seguranca.webp)

Plano particular para dias difíceis: sinais de alerta, o que ajuda, lugar seguro, motivos para seguir e até cinco contatos de confiança.

## Onde buscar ajuda (`/app/ajuda`)

![Onde buscar ajuda](imagens/app-ajuda.webp)

| Telefone | Serviço |
| --- | --- |
| **188** | CVV, apoio emocional |
| **192** | SAMU |
| **190** | Polícia Militar |
| **193** | Bombeiros |
| **180** | Central de Atendimento à Mulher |
| **100** | Direitos Humanos |
| **136** | Disque Saúde |

A tela também explica quando procurar CAPS, UPA, UBS e CRAS.

## Histórico (`/app/historico`)

![Histórico](imagens/app-historico.webp)

Permite reler conversas, voltar a uma que está em andamento e avaliar as encerradas. As mensagens seguem os [prazos de retenção](Seguranca-e-privacidade.md#por-quanto-tempo-os-dados-ficam).

## Denúncias (`/app/denuncias` e `/app/denuncia`)

![Nova denúncia](imagens/app-denuncia-nova.webp)

Escolha um dos sete motivos e descreva o ocorrido em 10 a 1.000 caracteres.

![Minhas denúncias](imagens/app-denuncias.webp)

O andamento passa por **Recebida → Em análise → Concluída**. A resposta da moderação aparece no próprio relato e pode ser avaliada.

## Ser voluntário (`/app/candidatura`)

![Candidatura](imagens/app-candidatura.webp)

Preencha o formulário e acompanhe a situação na mesma tela. A administração analisa o pedido, e o resultado chega pelo sino de avisos. Se for aprovado, a área do voluntário é liberada.

## Perfil (`/app/perfil`)

![Perfil](imagens/app-perfil.webp)

Mostra os dados e números da conta e permite trocar o apelido.

## Preferências (`/app/preferencias`)

![Preferências](imagens/app-preferencias.webp)

Alterna entre tema claro e escuro. Para texto, contraste e movimento, use o [menu de acessibilidade](Recursos-comuns.md#acessibilidade), que guarda as escolhas.

## Privacidade (`/app/privacidade`)

![Privacidade da conta](imagens/app-privacidade.webp)

- Veja por quanto tempo cada dado é guardado.
- Baixe seus dados em JSON.
- Consulte os consentimentos.
- Use **Excluir minha conta** para anonimizar o cadastro e encerrar o acesso.
