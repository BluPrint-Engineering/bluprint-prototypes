# Handoff - Convite v1

Built from BluPrint design-system primitives already in use: Button, Badge, Avatar, Alert, Field, Input, Checkbox, SearchInput, SegmentedControl, Sheet, AlertDialog, DropdownMenu, Toast. No new primitive or variant. The `mail`, `users`, `log-out`, `refresh-cw` and `sliders-horizontal` glyphs are already in the design system.

| Screen | Route | Who |
| --- | --- | --- |
| Pessoas | `/organization/people` | Admin |
| Equipe da obra | `/projects/:id/configuration` (team section) | Admin, manager (invite), assistant (read) |
| Cadastro pelo convite | `/signup?invite=<token>` | Anyone with a link |
| Convites pendentes | top of `/projects` | Any signed-in person |

Prototype shortcuts, not product: the email domain (`bluprint.app`) and the link text in E1 and E2 are stand-ins; the names, obras and counts are sample data.

## Slices, in order

| # | Ticket | Areas | States | Needs |
| --- | --- | --- | --- | --- |
| 1 | Convite no servidor: tabela, token de 7 dias e rotas | api, banco, shared | none (API only; error codes map to A5 to A9) | |
| 2 | E-mail do convite pelo Resend | api | E1, E2 | 1; Resend account, verified sending domain and API key (captain step) |
| 3 | Painel Pessoas e convite em lote | web, api | P1 to P5, V1 to V1d | 1, 2 |
| 4 | Equipe da obra: adicionar e convidar | web, api | O1 to O9 | 1, 2 |
| 5 | Cadastro pelo convite (#87): end of self-signup | web, api | A1, A1b, A2, A5 to A9 | 1; #86 for the terms link |
| 6 | Convite pendente de quem já tem conta | web, api | A3, A3b, A4 | 1 |
| #86 | Termos de uso | web, api, banco | A1c | LGPD answer; sits behind A1's checkbox |

Slice 1 is the invitation table (`invitation`: organization, optional project, email, role, token hash, status, expiry, inviter), the 7-day single-use token (ADR 0042), the inviter hierarchy checks (ADR 0023, 0070), the one-organization check (ADR 0054) and the routes: create (single and batch), list, resend, cancel, look up by token, accept and decline. Slice 5 also retires `ALLOW_SELF_SIGNUP` and `VITE_ALLOW_SELF_SIGNUP` and replaces the account-creating hook (ADR 0011, 0012).
