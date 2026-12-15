# Convite v1: people, invitations and acceptance

> Prototype for review, epic #11 (Time: convites e papéis). A first version, so everything here is new. The QA pages hold frozen states in mobile 390 × 844 and desktop 1280 × 800, light and dark. The screen itself (`convite.html`) opens on P1 and follows the main buttons.

A construction company's people come in by invitation only. The admin builds the team from the organization's Pessoas panel and inside each obra; the invited person lands on sign-up (no account) or on the obra list (with an account), and accepts or declines. The temporary self-signup leaves with this epic (ADR 0011, 0012).

## Who can do what

| Role | Pessoas panel | Invite from the panel | Add or invite inside an obra | Remove people |
| --- | --- | --- | --- | --- |
| Admin | Sees everyone | Managers and assistants, in batch (RF-126, ADR 0070) | Managers and assistants | From the construtora and from any obra |
| Gerente de obra | Does not see the panel | No | Assistants only; the manager choice is not offered | From the obras they manage |
| Assistente de obra | Does not see the panel | No | No button; the team is read-only | Leaves an obra by their own choice (RF-137) |

The admin has no role per obra: the people list says "Todas as obras" (RF-111, ADR 0067).

## Flows

1. **Batch from the panel (RF-127).** Convidar pessoas opens a sheet. The admin pastes emails separated by comma, space or line, picks the default role (manager or assistant), and sends. The default role is stored on the person and pre-fills the role when they are added to an obra (RF-123). Incomplete emails stay out and are named; an email that already has a pending invitation gets a new link. The result says how many went out and which were refused. An email that already belongs to another construtora is refused (RF-139, ADR 0054) with the reason in one sentence.
2. **Inside an obra (RF-128, RF-129).** Adicionar pessoa lists the people already in the construtora, grouped by default role. Under the list: "Não está na lista? Convidar por e-mail". An email invitation links the person to the construtora and to the obra in one step (ADR 0042).
3. **Role warning (RF-138).** Choosing a role different from the person's default shows an info alert asking for confirmation, and the button names the role: "Adicionar como gerente de obra".
4. **Pending invitations (RF-136).** The Convites tab lists them with the obra or "Sem obra", the time since sent, Reenviar and Cancelar convite. After 7 days the invitation reads Expirado; Reenviar issues a new token and a new 7 days.
5. **Email.** Sent through Resend. The subject names who invited and the construtora. The body names the role and the obra, one button, the 7 days and the single use, and a plain line for people who did not expect it.
6. **Without an account (RF-130).** The link opens sign-up with the construtora, the role and the obra in an info alert; the email is filled and locked ("O convite foi enviado para este e-mail."). After sign-up, a modal asks to accept (RF-130). Accepting creates the obra link with the invited role (RF-132).
7. **With an account (RF-131).** Pending invitations sit above the obra list. Aceitar or Recusar, in the platform.
8. **Closed doors (RF-133, RF-139, RF-216).** Expired, used, invalid, another construtora, and a delivered obra each get their own screen with one sentence and one way out.

## Texts that decide behavior

| Where | Text |
| --- | --- |
| Alert, sign-up | Carla Mendes, da Construtora Atlas, convidou você como assistente de obra em Casa Moinhos. Without an obra, the sentence stops at the role. |
| Locked email hint | O convite foi enviado para este e-mail. |
| Role warning | Gui Lima está cadastrado como assistente de obra. Confirmar como gerente de obra em Casa Moinhos? |
| Another construtora (panel) | joao.t@gmail.com já tem vínculo com outra construtora. Ele precisa ser removido de lá antes de aceitar um convite daqui. |
| Another construtora (signed in) | Seu e-mail já faz parte de outra construtora. Para entrar na Construtora Atlas, a construtora atual precisa remover você antes. |
| Expired | Este convite expirou. Convites valem por 7 dias. |
| Used | Este convite já foi usado. Cada link serve uma vez só. |

## States

See `HANDOFF.md` for which ticket builds which state.

| Ids | What |
| --- | --- |
| P1 to P5 | Pessoas panel: people, pending invitations, row menu, remove from the construtora, cancel an invitation, empty |
| V1 to V1d | Batch invitation: empty, pasted emails, result, send failure |
| O1 to O9 | Obra team: list, add, role warning, invite by email, another construtora, manager view, assistant view, delivered, row menu, remove, leave, invitation sent |
| E1, E2 | The email, without and with an obra |
| A1 to A1c | Sign-up from the invitation, with errors, and the terms |
| A2 | Accept modal after sign-up |
| A3 to A4 | Obra list with a pending invitation, decline, accepted |
| A5 to A9 | Expired, used, invalid, another construtora, delivered obra |

## Accessibility

- Every control is 44 px tall; the sheet buttons are 52 px on a phone and stack with the main action on top.
- A refused email is never marked by color alone: icon, text and a red outline.
- The row menu opens from a 44 px "Mais ações" button named after the person.
- Dialogs and sheets are modal, close with Esc and return focus to the button that opened them.

## Not in this prototype

- The text of the terms and of the privacy policy (ticket #86 decides it; the page holds only its place).
- Changing a person's role on an obra (the menu item exists; its sheet is a role picker like the one in O3 and is built in the same ticket as O8).
- Signing in. The login screen exists since #42.
