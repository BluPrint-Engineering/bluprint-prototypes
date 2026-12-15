# Planta e pins v1

> Approved prototype. It covers the unit page with its plans and pins, the Subir planta flow and the Empresas da obra list, built from the BluPrint design-system primitives. Props: `screen` (`planta`, `subir`, `empresas`), `viewport` (`auto`, `mobile`, `desktop`), `theme` and `role` (`manager`, `assistant`).

## Unit page (901)

1. **Planta and Local tabs.** The page opens on Planta. Local shows one number per discipline: its pending pins on its own plan, on Geral and on the earlier revision. A `?` help icon beside Pendentes explains the sum; the numbers stand alone.
2. **One chip per plan.** Geral and each discipline with a plan show a chip with the pending count. A discipline without a plan shows a dashed chip that starts Subir planta with that discipline.
3. **The plan is the main element.** On a phone it bleeds to the screen edges and takes most of the first screen; it shrinks to its natural height while a pin is open or being created. A pill on the plan shows its name and a menu: Subir revisão, Renomear planta, Revisão anterior, Apagar planta. Zoom buttons sit in the lower corner; a drag pans when zoomed. On a computer the plan sits left, with the pin column (440 px) on the right.
4. **Pins** are the lucide `map-pin` glyph filled with the discipline color, a dark outline and the pin number; a finished pin is white with a check. 24 px with the whole plan in view, up to 32 px zoomed. Pins may overlap; a tap goes to the pin whose head is nearest, within 44 px.
5. **The list follows the plan and the filter.** It lists only the pins of the chosen plan, Pendentes (default) or Todos. Each pin is a card: the title on one line (ellipsis when longer), then room, discipline and company, then a footer with the photo count and Concluir (or the Concluído badge).
6. **A tap on the plan** marks a new pin and opens the form in place of the list: Fotos (up to 3, optional), Título (required, up to 60 characters, with a counter), Descrição (optional, multi-line), Cômodo (the room under the tap), Disciplina (only on Geral) and Empresa (pre-filled when one active company covers the discipline). A tap on a pin, on the plan or in the list, opens its detail in the same place, with the pin ringed: title, description, photos, room, discipline, company, plan, comments, Editar and Concluir/Reabrir.
7. **One current plan per discipline.** A new upload for a discipline that has a plan becomes the current one; the earlier one is kept as the revisão anterior with its pins. The list shows "N pendentes na revisão anterior" with Ver; the sheet lists those pins as cards, each with Mover. Mover asks for one tap on the current plan ("Toque no novo lugar do pin N"), with Cancelar, and the toast offers Desfazer.
8. **Mover de planta** in a pin's menu moves it to Geral or to its own discipline's plan, with the same one-tap placement.
9. **Excluir pin** is only for its author and the manager (RF-508); with `role=assistant` the menu shows the lock.

## Subir planta

1. The button opens the device file picker; the prototype shows a sheet in its place.
2. **Página** (PDF only): the pages with their own titles. A page without a title shows "Sem título" and takes the file name and page number as the plan name.
3. **Prévia**: the whole page or image is the default, full width with zoom. **Recortar** is an extra button on the preview: it shows a crop box with four corner handles (start 10% inside the edges) and the hint "Arraste os cantos até a unidade" until the first touch; **Página inteira** (or **Imagem inteira**) drops the crop.
4. **Detalhes**: the name (from the page title or the file name, editable), the discipline as radio rows, and the units on the façade of the tower. Choosing a discipline that already has a plan shows "Substitui <name>" and "A atual vira revisão anterior, com os pins dela." Salvar counts the units out loud.
5. **The façade follows RF-203**: every unit number whole, a floor breaks into equal rows with the same column count on every floor (2 rows of 4 here, on phone and computer), a finals row on top toggles a column, a floor number toggles a floor.
6. On a phone the three steps are filled blocks (done, current, next); on a computer everything sits on one screen.
7. After saving a PDF page, the toast offers Outra página to use the same file again.

## Empresas da obra

Active companies with their disciplines and pending pins, a menu with Editar and Desativar, and a Desativadas section with Reativar. The Desativadas title carries a `?` help: they leave the new-pin list, and their pins stay with them. The Desativar confirmation shows one fact per line, each with an icon.

## Text

Short, visual, one fact per line; explanations go behind the `?` help icon, as in the structure wizard.
