# Meu perfil v1: photo, name, password and account deletion

> Prototype for review. It covers the Meu perfil epic: a person's own photo and name, Trocar senha and Excluir minha conta, opened from the account menu. Phone first (390 px), then computer (1280 px), light and dark. The QA page holds 28 frozen states.

## Decisions it shows

1. **One screen, opened from the account menu.** Meu perfil holds the photo, the name, Trocar senha and Excluir minha conta. A "Meu perfil" item joins the account menu, before Tema and Sair (M1). The screen has its own address and a Voltar to Obras, like Pessoas. Only the person changes their own name and photo; nobody opens another person's profile.
2. **The photo lives on the circle.** The circle is 144 px on a phone and 160 px on a computer, with no buttons under it. Without a photo it shows the initials and a camera badge (P1); with one, a three-dots badge (F1). Hover, focus or touch darkens the circle and names the action: "Adicionar foto" or "Trocar ou remover" (P2, F2). With a photo, a tap opens Trocar foto and Remover foto: a bottom sheet on a phone, a menu on a computer (F3).
3. **Choosing a photo uses the device's own picker.** On a phone: Fototeca, Tirar foto, Escolher arquivo (P3, drawn as the system shows it). On a computer, the system file window. Any photo works: the app shrinks it before sending, and the person never meets a size limit.
4. **Ajustar foto before using it.** The person drags and zooms the photo inside the circle: a bottom sheet on a phone, a dialog on a computer (P4, P4b). "Usar foto" puts the square shown into the circle, still unsaved (P5). The app uploads that square.
5. **One Salvar for photo and name.** Salvar stays off until something changes (P1). Removing the photo brings back the initials and only counts on Salvar (F4). Leaving with unsaved changes, by Voltar, the logo or the menu, asks "Sair sem salvar?" (P10). While saving, Salvar shows a spinner (P7). A failure keeps the saved photo and name and says "Não foi possível salvar. Confira sua conexão e tente de novo.", with the form kept for another try (P8). Success says "Perfil salvo." and the photo shows in the header at once (P9).
6. **The name.** 3 to 120 characters once trimmed, the rule of the invite sign-up (`PERSON_NAME_MIN_LENGTH`, `PERSON_NAME_MAX_LENGTH`): "O nome precisa de pelo menos 3 letras." (P6). Pins and comments point at the person, so the new name shows on what already exists. The e-mail shows locked, with a padlock and no extra text.
7. **Trocar senha.** The current password, then the new one with the fields of sign-up and Nova senha: 8 to 64 characters, not easy to guess, and the green "As senhas são iguais" (S1 to S5). Saving signs out every other device: "Senha trocada. Os outros aparelhos saíram da conta." (S6).
8. **Excluir minha conta asks for the password** in the dialog, so someone holding an unlocked phone cannot delete the account (question 7). "Excluir conta" stays off until a password is typed (X1, X2); a wrong one says "Senha incorreta." (X3). The deletion is immediate, with no 30-day grace (question 9). Afterwards the person lands on Entrar; the same e-mail can be invited again and gets a new, empty account.
9. **The only admin cannot delete the account** (question 8): the construtora never stays without an admin. A tap on Excluir minha conta opens "Você é o único admin", which leads to Pessoas to make someone else admin first (X4). The item is never greyed out without a reason.
10. **After a deletion,** the person leaves every list of people. Pins, comments and reports stay, with the author shown as "Conta excluída" and a grey circle with a person icon (L1).
11. **Where the photo shows.** In every person circle that shows initials today: the account menu, the team faces of an obra, Pessoas and Adicionar pessoas, the pin history and the band of the invite link. Without a photo the initials stay (L1).

## Questions decided

| Question | Chosen | Why |
| --- | --- | --- |
| 7. How deleting the account is confirmed | The password, typed in the dialog | Someone holding an unlocked phone cannot delete the account |
| 8. The only admin of a construtora deletes the account | Blocked until someone else is admin | The construtora never stays without an admin |
| 9. Deletion takes effect at once or after 30 days | At once | The password already prevents a mistake, and no paused-account state exists; a person who regrets it cannot come back |

## States

| Id | State |
| --- | --- |
| P1 to P10, P4b | Meu perfil without a photo: the circle, hover, the phone picker, Ajustar foto, the new photo before Salvar, a short name, saving, failed, saved, Sair sem salvar |
| F1 to F4 | With a photo: three dots, hover, Trocar foto and Remover foto, removed before Salvar |
| M1, M2 | The account menu with and without a photo |
| S1 to S6 | Trocar senha: empty, no current password, new password too short, different, equal, changed |
| X1 to X4 | Excluir minha conta: the dialog, password typed, wrong password, the only admin |
| L1 | Where the photo shows, and a pin after its author deleted the account |

## Prototype limits

- The phone picker is drawn as the system shows it; the app does not draw it.
- Saving, the password check and the deletion are simulated in memory; a reload starts again. "Ir para Pessoas" and "Sair" end in a toast.
- The photos are of fictitious people, made for the prototype.
- On the live page, `?role=admin` opens Meu perfil as the only admin, and `?theme=dark` in the dark theme.
