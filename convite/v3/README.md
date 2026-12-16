# Convite v3: people, teams and invites

> Prototype for review. It covers the Convite epic: the construtora's people, the team of each obra, the one "Adicionar pessoas" form, the invite e-mail, signing up or signing in from the invite, and "Esqueci minha senha". Phone first (390 px), then computer (1280 px), light and dark. The QA page holds 63 frozen states.

> v3 shows the same screens and states as v2. It adds `tickets/`, one gallery per implementation ticket, with only the states that ticket builds.

## Decisions it shows

1. **One form, Adicionar pessoas.** One field takes a name or an e-mail, and several people fit in one batch. People already in the construtora appear while typing and join the marked obras directly, with no e-mail. An e-mail from outside becomes an invite. The search only lists the person's own construtora.
2. **Roles.** Each person in a batch has a role, pre-filled with their default role; a tap changes it. The admin picks Gerente or Assistente, or Admin for an invite. A gerente always adds Assistente, so the role is fixed. An admin invite shows "Todas as obras" and needs no obra.
3. **Obras.** The admin marks any obra, or none for an invite. The gerente sees only the obras they manage. Someone already in the construtora needs at least one obra.
4. **Invites go by e-mail only.** One e-mail per person, with every obra of the batch. The e-mail reaches people outside the app, so it carries the logo, who invited, and the construtora, role and obras as rows; it goes as HTML with a plain-text copy. The link works once and lasts 7 days. Reenviar gives 7 more days; Cancelar removes it.
5. **Creating the account accepts the invite.** On the pages opened from the invite link (sign-up, sign in, accept), the blue band shows who invited, the construtora, the role and the obras; the form keeps only its fields (C2, chosen). On a computer the band keeps the login art of today's sign-in page, in the same place; the invite sits at the top of the band, where the art fades out, with a soft text shadow and darker chips so the letters stay readable over the lines. C2b, the invite on one line above the form, was declined because it suits the computer but not the phone. The links in "Aceito os termos de uso e a política de privacidade" open each text in a sheet without losing the form (C2c); the text, the record of the acceptance and its versions belong to issue #86. The e-mail is filled and locked; Senha and Confirmar senha must match, and a green line confirms it; the button is "Criar conta e entrar". No e-mail confirmation step: opening the link proves the e-mail.
6. **Someone with an account** signs in and then accepts or declines (RF-131). Without the link, an account with no construtora sees the invite as a compact card on the obras page, who invited first, with Recusar and Aceitar inside (C8). The in-app card has no logo: the person is already in the app. While the invite waits it is the whole page, with no "Nenhuma obra ainda" under it; after Recusar the empty list returns (C8b). Someone who already has obras never gets an in-app invite: inside the construtora they are added directly, and an account of another construtora cannot accept.
7. **Another construtora.** The inviter only ever sees "Pendente". Only the person who opens the link learns that their account belongs to another construtora; the page offers only "Ir para minhas obras", because declining there would tell nobody.
8. **Management.** Reenviar and Cancelar an invite; Remover da obra; Remover da construtora; the role in one obra; the default role; Tornar admin. Removing from an obra and cancelling an invite show Desfazer in the toast. Removing from the construtora and making someone admin ask first, because they are hard to undo. Nobody leaves an obra by themselves.
9. **A new obra for someone added directly** comes first in their obras list with a solid "Nova" badge under "Em andamento", until they open it (A15). The badge takes no room: the card keeps its size and its footer, where the obra's pendências will go, and a long obra name wraps beside it (A15b, three new obras). One notice above the list covers every new obra at once and says who added the person: "Rafael Souza adicionou você à Residencial Aurora" for one, "Você entrou em 3 obras novas" with the names of who added for several (A15c). It counts only the new obras not opened yet and is gone once they are all opened. Its close button collapses it before it leaves, so the list slides up instead of jumping; with reduced motion it closes at once. Chosen over a notification bell and nothing, and over a strip inside the card, which took the room the pendências need.
10. **Esqueci minha senha** sends a link by e-mail and answers the same for any address. Entrar (S1) stays as the sign-in page built today; only the "Esqueci minha senha" link under the password is new. Nova senha also asks to confirm the password.

## Entries decided

| Question | Chosen | Declined |
| --- | --- | --- |
| Where the admin opens Pessoas | O1: a "Pessoas" button in the title row of the obras list, next to units (one tap, always in view) | O2: an item in the account menu (one more tap) |
| Where the team of an obra opens | E1: the team's faces and "Equipe" beside the status in the obra header, 3 faces and then "+N" | E1c: 5 faces. E1b: a section of Configuração da obra |
| Where the invite sits on sign-up | C2: in the blue band | C2b: on one line above the form |

The declined states (O2, E1b, E1c, C2b) stay in `source/` for the record and are left out of every gallery.

## The team of an obra

- The obra header shows the team's faces in order (gerente, assistants, admin) up to a limit, then a "+N" circle. One tap on the row opens Equipe.
- Faces show initials. Profile photos come later, in the same circle.
- Equipe has a name search and a role filter (Todos, Gerente, Assistente, each with its count) above the list, always in view. Both apply to the pending invites too.
- The admin is listed last, as "Admin · todas as obras", and counts in Todos.

## How the search tells people apart

- A member: avatar with initials, the name, and the default role at the right. Someone already on the obra is dimmed with "Já na obra".
- An outside e-mail: a dashed circle with an envelope and "Convidar nome@…". In the chosen list the row keeps the envelope and a "Convite" marker.
- A partial e-mail: "Termine o e-mail para convidar, como nome@empresa.com.br."

## Text rule

The screens follow the help-text rule of the structure wizard: one short line in view, details behind the help icon, and information shown by icon, color and marker wherever possible. A role shows only by name, as "Assistente". An invite's state is a marker: "Vence em 5 dias", "Vencido".

## States

| Id | State |
| --- | --- |
| O1 (O2 declined) | Where Pessoas opens: title row (account menu declined) |
| E1 (E1b, E1c declined) | Where the team opens: obra header with 3 faces (Configuração da obra and 5 faces declined) |
| P1 to P6 | Pessoas: list, search, invite actions, resent, cancelled with Desfazer, only the admin |
| D1 to D6 | One person: default role, role in an obra, Tornar admin, Remover da construtora, removed |
| E2 to E6 | Equipe: as gerente with search and role filter, search by name (E2b), Gerente filter (E2c), actions as admin, removed with Desfazer, read-only for an assistant, invite actions |
| A1 to A15 | Adicionar pessoas: empty, name, already on the obra, e-mail, no match, gerente batch, admin batch, change role, admin invite, bad e-mail, no obra, sending, failed, done, the new obra in the list of the person added, three new obras, and the one notice for all of them |
| C1 to C13 | The invitee: e-mail, sign-up with the invite in the band (C2) or on one line (C2b, declined), terms open (C2c), filled, errors, creating, sign in, accept, invite on the obras page, declined (C8b), another construtora, expired, used, cancelled, inside |
| S1 to S6 | Password: Entrar, Esqueci minha senha, link sent, e-mail, Nova senha, expired link |

## Prototype limits

- E-mails are drawn as a mail app would show them. Only their content is decided here (who invited, construtora, role, obras, button, deadline); the look of the HTML template, with its plain-text copy, is decided later.
- The reset link's 1 hour is an assumption for the technical refinement.
- Sending, failure and undo are simulated in memory; a reload starts again.
