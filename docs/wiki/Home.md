# Wiki do VIDA+

O **VIDA+** é uma plataforma de acolhimento e escuta emocional. Quem precisa conversar entra numa fila, é atendido por uma pessoa voluntária e encontra grupos de apoio, exercícios de bem-estar e contatos de ajuda. Esta wiki explica cada tela, cada função e como o sistema funciona por dentro.

> [!IMPORTANT]
> O VIDA+ oferece escuta, não diagnóstico nem tratamento. Em emergência, ligue **188** (CVV, 24 h) ou **192** (SAMU).

![Página inicial do VIDA+](imagens/publico-inicio.webp)

## Por onde começar

| Você quer… | Leia |
| --- | --- |
| Conhecer o site e criar uma conta | [Páginas públicas e conta](Paginas-publicas.md) |
| Conversar, participar de grupos e cuidar de si | [Área do usuário](Area-do-usuario.md) |
| Atender pessoas | [Área do voluntário](Area-do-voluntario.md) |
| Cuidar de denúncias e apoiar voluntários | [Área do moderador](Area-do-moderador.md) |
| Administrar a plataforma | [Área do administrador](Area-do-administrador.md) |
| Usar busca, avisos, SOS e acessibilidade | [Recursos comuns](Recursos-comuns.md) |
| Entender privacidade, risco e retenção | [Segurança e privacidade](Seguranca-e-privacidade.md) |
| Entender o código | [Arquitetura](Arquitetura.md) |
| Conhecer tabelas e funções | [Banco de dados](Banco-de-dados.md) |
| Rodar no computador ou publicar | [Instalação e deploy](Instalacao-e-deploy.md) |
| Achar uma tela pelo endereço | [Mapa de telas](Mapa-de-telas.md) |
| Resolver uma dúvida ou problema | [Perguntas frequentes](Perguntas-frequentes.md) |

## Os papéis

| Papel | O que faz | Começa em |
| --- | --- | --- |
| **Visitante** | Lê as páginas públicas e cria a conta | `/` |
| **Usuário** | Conversa, participa de grupos, agenda e usa o bem-estar | `/app` |
| **Voluntário** | Atende a fila, registra prontuário e cuida da agenda | `/vol` |
| **Moderador** | Analisa denúncias, acompanha conversas e responde pedidos de apoio | `/mod` |
| **Administrador** | Gerencia pessoas, candidaturas, grupos, relatórios e retenção | `/admin` |

## O caminho de um atendimento

```mermaid
flowchart LR
  A[Pessoa pede para conversar] --> B[Entra na fila]
  B --> C[Voluntário aceita]
  C --> D[Conversa em tempo real]
  D --> E[Atendimento encerrado]
  E --> F[Pessoa avalia de 1 a 5 estrelas]
  E --> G[Voluntário registra o prontuário]
  D -. sinal de risco .-> H[Voluntário e equipe são avisados]
```

*Todas as pessoas, conversas e números das imagens desta wiki são fictícios.*
