# Handoff - Meu perfil v1

Built from BluPrint design-system primitives: Alert, Avatar, Badge, Button, Card, DropdownMenu, Field, Icon, Input, Logo, SegmentedControl, Sheet, Toast. The prototype draws the computer dialog of Ajustar foto and the three confirmations with the AlertDialog classes, because the AlertDialog primitive always says "Cancelar" and has no field; the app uses its Dialog, Drawer and AlertDialog.

What the design system lacks, which the first screen ticket adds to it:

- Avatar at 144 px on a phone and 160 px on a computer (today `sm`, `default` and `lg` stop at 48 px).
- The badge button on the circle: camera without a photo, three dots with one, and the darkened circle with the action on hover, focus and touch.
- The Ajustar foto area: the photo under a round hole, drag to move, a zoom slider.
- The glyphs `camera`, `key-round`, `image`, `folder` and `minus`, drawn inline in the prototype.
- The grey circle of a deleted account: `--secondary` fill, `--muted-foreground` person icon, `--input` ring.

| Screen | Route | Who |
| --- | --- | --- |
| Meu perfil | `/profile`, opened from "Meu perfil" in the account menu | Every signed-in person, only for their own account |
| Trocar senha | `/profile/password` | The same |
| Foto de perfil | Drawer on a phone, DropdownMenu on a computer, over Meu perfil | The same |
| Ajustar foto | Drawer on a phone, Dialog on a computer, over Meu perfil | The same |
| Sair sem salvar? | AlertDialog over Meu perfil, on Voltar, the logo or the account menu with unsaved changes | The same |
| Excluir sua conta? | AlertDialog with the password field | Anyone who is not the only admin of the construtora |
| Você é o único admin | AlertDialog leading to Pessoas (`/people`) | The only admin |

Galleries: `qa-meu-perfil.html` holds every state. One gallery per proposed slice holds only its states, for the tickets to link once the technical refinement writes them.

Proposed slices, in order. They are a starting point for the technical refinement, which writes the tickets:

1. Meu perfil and the name (`qa-perfil-e-nome.html`): the route, the "Meu perfil" item in the account menu, the name with the invite sign-up rule, the locked e-mail, one Salvar with saving, failure and success, and Sair sem salvar. The name in the header updates right after saving. States M2, P1, P6, P7, P8, P10.
2. The profile photo (`qa-foto.html`): the person's own file outside any obra, the device picker, Ajustar foto, the reduced square uploaded with Salvar, Trocar foto and Remover foto, and the photo in the account menu. It brings the design-system pieces listed above. States P2, P3, P4, P4b, P5, P9, F1 to F4, M1. Builds on slice 1.
3. The photo in every person circle (`qa-onde-a-foto-aparece.html`): the team faces of an obra, Pessoas and Adicionar pessoas, the pin history and the band of the invite link. State L1. Builds on slice 2.
4. Trocar senha (`qa-trocar-senha.html`): the current password, the new-password fields of sign-up, and every other device signed out. States S1 to S6. Builds on slice 1.
5. Excluir minha conta (`qa-excluir-conta.html`): the password in the dialog, the only-admin block, immediate deletion, the sign-out to Entrar, and "Conta excluída" with the grey circle wherever the person was the author. States X1 to X4, L1. Builds on slice 1.

Notes for the technical refinement:

- The photo is the person's own file, outside any obra: a new file purpose and a storage key per person. The upload with a signed link exists today only inside an obra (ADR 0100).
- The size of the square reduced on the device, such as 512 px JPEG, and whether a smaller copy is needed for the many small circles.
- How many screens read the photo: a signed link per hour like the other files, or another way.
- The auth library already has routes to change the name, the photo and the password. Today the photo accepts any address; it must come only from a confirmed file of the person.
- The name and photo in the header come from the cached session, which must refresh right after Salvar.
- The profile form and the deletion dialog enter the session-restore table (ADR 0089).
- Deleting the account removes the name, e-mail, photo and sessions; pins, comments and reports stay linked to an anonymous author. RF-505 links a pin to its creator, so a new requirement states the anonymous author in the pull request of the code. RNF-14 asks for deletion on request; this delivers it for the person's own account.
- The invites the person sent that still wait: they keep working or fall.
- Removing the person from the obras and the construtora on deletion, and how the only-admin check reads "only admin" when the construtora has invites to admins still waiting.
- The same e-mail can be invited again after a deletion and creates a new, empty account.
