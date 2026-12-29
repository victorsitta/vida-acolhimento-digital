# Banco de dados

PostgreSQL no Supabase, com Row Level Security. Os scripts ficam em [`supabase/`](../../supabase).

## Ordem dos scripts

| Ordem | Arquivo | Função |
| --- | --- | --- |
| 1 | `schema_completo.sql` | Cria a base |
| 2 | `RODAR_TUDO.sql` | Aplica as correções e funções reunidas dos arquivos `fix_*.sql` |
| Opcional | `seed_dados_exemplo.sql` | Inclui dados de exemplo; use só em testes |
| Opcional | `limpar_filas_antigas.sql` | Limpa esperas antigas |

Os arquivos `promover_*.sql` definem papéis de contas específicas. Leia e adapte antes de usar.

## Relações principais

```mermaid
erDiagram
  users ||--|| user_profiles : possui
  users ||--o{ conversations : participa
  conversations ||--o{ messages : contem
  conversations ||--o{ care_records : gera
  conversations ||--o{ supervisor_requests : recebe
  users ||--o{ appointments : agenda
  communities ||--o{ community_members : reune
  communities ||--o{ community_messages : contem
  reports ||--o{ moderation_cases : origina
```

## Tabelas

| Tema | Tabela | Guarda |
| --- | --- | --- |
| Pessoas | `users` | Conta, papel e situação |
| | `user_profiles` | Apelido e perfil |
| | `consents` | Consentimentos |
| | `volunteer_applications` | Candidaturas |
| | `volunteer_profiles` | Situação do voluntário |
| Atendimento | `conversations` | Fila, conversa e avaliação |
| | `messages` | Mensagens |
| | `risk_flags` | Sinais de risco |
| | `care_records` | Prontuário |
| | `supervisor_requests` | Pedidos de apoio |
| Agenda | `volunteer_availability` | Disponibilidade semanal |
| | `appointments` | Agendamentos |
| Grupos | `communities` | Grupos |
| | `community_members` | Participantes |
| | `community_messages` | Mensagens dos grupos |
| Moderação | `reports` | Denúncias |
| | `moderation_cases` | Medidas e decisões |
| | `volunteer_reports` | Reportes à administração |
| Bem-estar | `mood_checkins` | Humor |
| | `track_progress` | Progresso nas trilhas |
| | `safety_plans` | Plano de segurança |
| Sistema | `notifications` | Avisos |
| | `audit_logs` | Auditoria |

## Funções

| Função | O que faz |
| --- | --- |
| `join_support_queue` | Coloca a pessoa na fila |
| `accept_support_conversation` | Entrega a conversa ao voluntário |
| `close_support_conversation` | Encerra o atendimento |
| `get_patient_care_history` | Lê o histórico de cuidado |
| `get_chat_themes` | Lê as cores escolhidas no chat |
| `request_supervisor` | Cria um pedido de apoio |
| `review_application` | Aprova ou recusa candidaturas |
| `moderation_action` | Aplica uma medida |
| `rate_report` | Avalia a moderação |
| `available_slots` | Lista horários livres |
| `free_volunteers_at` | Encontra voluntários livres |
| `release_appointment` | Libera e redistribui um agendamento |
| `send_appointment_reminders` | Envia lembretes |
| `public_stats` | Calcula os números da página inicial |
| `community_member_counts` | Conta participantes |
| `current_user_role` | Informa o papel atual |
| `delete_my_account` | Anonimiza a própria conta |
| `purge_old_data` | Apaga dados vencidos |

## Rotinas automáticas

Com o `pg_cron` ativo:

- **Limpeza:** todo dia, às 3 h no fuso do agendador (UTC, salvo outra configuração).
- **Lembretes:** a cada 5 minutos, para agendamentos dos próximos 30 minutos.

Os anexos usam o bucket privado `prontuarios`.
