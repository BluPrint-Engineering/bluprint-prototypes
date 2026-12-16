# Handoff - Convite v3

Built only from BluPrint design-system primitives: Alert, Avatar, Badge, Button, Checkbox, DropdownMenu, Field, Icon, Input, Logo, SearchInput, SegmentedControl, Sheet, Toast. No new primitive, variant or glyph. The prototype draws the phone bottom sheet and the computer dialog of Adicionar pessoas with the AlertDialog classes; the app uses Sheet on a phone and Dialog on a computer.

| Screen | Route | Who |
| --- | --- | --- |
| Pessoas | `/people` | Admin |
| Pessoa | `/people/:personId` | Admin |
| Equipe da obra | `/projects/:id/team`, opened from the faces in the obra header | Everyone on the obra sees it; admin and gerente change it |
| Adicionar pessoas | Sheet or dialog over Pessoas and Equipe | Admin and gerente |
| Convite | `/invite/:token`: sign-up, sign in, accept, and the expired, used, cancelled and other-construtora pages | The invitee |
| Esqueci minha senha | `/forgot-password` and `/reset-password/:token` | Anyone signed out |
| Obras | `/projects`: the pending invite on top for someone with no construtora | The invitee |

Galleries: `qa-convite.html` holds every state except the declined O2, E1b, E1c and C2b. One gallery per part of the flow holds only its states, for the tickets to link once the technical refinement writes them.

`tickets/` holds one gallery per implementation ticket, with only the states that ticket builds:

| Gallery | States |
| --- | --- |
| `tickets/equipe-da-obra.html` | E1, E2, E2b, E2c, E3, E4, E5 |
| `tickets/adicionar-pessoas.html` | A1, A2, A3, A5, A7, A8, A11, A12, A13, A14 |
| `tickets/selo-nova.html` | A15, A15b, A15c |
| `tickets/email-do-convite.html` | C1 |
| `tickets/convite-no-formulario-e-na-equipe.html` | A4, A6, A9, A10, E6 |
| `tickets/entrar-pelo-convite.html` | C2, C2c, C3, C4, C5, C6, C7, C9, C10, C11, C12, C13 |
| `tickets/convite-na-lista-de-obras.html` | C8, C8b |
| `tickets/pessoas-da-construtora.html` | O1, P1, P2, P6, D1, D2, D3, D4, D5, D6 |
| `tickets/convites-em-pessoas.html` | P1, P3, P4, P5, P6 |
| `tickets/email-da-nova-senha.html` | S4 |
| `tickets/esqueci-minha-senha.html` | S1, S2, S3, S5, S6 |

Proposed slices, in order. They are a starting point for the technical refinement, which writes the tickets:

1. Equipe da obra (`qa-equipe.html`), with no e-mail: the faces in the obra header with the "+N", the team list with name search and role filter, the role in an obra and Remover da obra with Desfazer, read-only for an assistant. States E1, E2, E2b, E2c, E3, E4, E5.
2. Adicionar pessoas for people already in the construtora (`qa-adicionar.html`): name search limited to the own construtora, a batch with one role per person, obras, no e-mail, and the "Nova" badge and the one notice for the person added. States A1, A2, A3, A5, A7, A8, A11, A12, A13, A14, A15, A15b, A15c. Builds on slice 1.
3. Invites by e-mail (`qa-convite-por-email.html`): the invite table, the e-mail, the 7-day single-use link, admin invites, Reenviar and Cancelar in Equipe. States A4, A6, A9, A10, C1, E6. Builds on slice 2.
4. Entering from the invite (`qa-entrar-pelo-convite.html`), which issue #87 covers today with an older spec: sign-up from the invite, sign in and accept (RF-131), the invite in the obras list, and the link pages. States C2, C2c, C3 to C8, C8b, C9 to C13. The terms text and the record of its acceptance come from issue #86. Builds on slice 3 and #86.
5. Pessoas da construtora (`qa-pessoas.html`): the list with invites, Reenviar and Cancelar, the person page with default role, Tornar admin and Remover da construtora. States O1, P1 to P6, D1 to D6. Builds on slice 3.
6. Esqueci minha senha (`qa-esqueci-minha-senha.html`). States S1 to S6; S1 is the sign-in page built today, plus the new link. Builds on the e-mail sending of slice 3.

Notes for the technical refinement: the sending tool and its verified domain; one invite per obra or an invite with many obras (ADR 0042 keeps one); the name-search route; the account created already confirmed; no new construtora and license for an invited account (ADR 0012); the free sign-up flag removed with #87 (ADR 0011); the same answer for an e-mail from another construtora and for Esqueci minha senha; the reset link's lifetime; the HTML invite e-mail with its plain-text copy, whose look is decided later; storing whether a person has opened a new obra, for the "Nova" badge, and whether they closed the notice about their new obras; end-to-end tests of the e-mail and the link.
