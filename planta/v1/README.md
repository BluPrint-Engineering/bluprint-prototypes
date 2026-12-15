# Planta v1: the plan, the pin and the contractors

> Prototype for review. It specifies the first screen of epic #7 (3 - Planta, disciplinas e pins): a person standing in a unit sees its plan on a phone, zooms and pans, taps to create a pin with photo, description, room, discipline and contractor, then opens, edits, completes or deletes pins. It also carries the contractors brought forward from #9: the registry in the project settings and the default per discipline in the unit.

The user is inside an unfinished apartment, holding a phone with one hand, often with gloves and in direct sun (RNF-06, RNF-08). The 390 px layout decides everything; the desktop layout reuses it with a side panel.

## Screens

| Screen | Route | What it is |
| --- | --- | --- |
| Planta | `/projects/:id/locations/:locationId/plan?plan=<planId>` | Plan canvas, status and discipline filters, plan switcher, pin form and pin detail |
| Empresas executoras | `/projects/:id/configuration/companies` | The project's contractors: list, add, rename, remove |
| Local (unit) | the existing unit page | New cards: Empresas por disciplina, Plantas, Pins da unidade |

## The plan canvas

1. **A plan is an image fitted into the canvas.** The stage keeps the image's aspect ratio. Zoom runs from 100% to 500%. Pan by dragging; pinch on a phone, wheel on a computer. The three buttons (aproximar, afastar, ajustar à tela) are always there, 48 px, bottom right, inside the thumb's reach.
2. **Pins keep their size at every zoom.** A pin is a teardrop, 36 px, drawn in the discipline color with a dark outline and a white disc holding the discipline's letter (H, E, P). The tap target is 44 px. Completed pins are gray with a check mark, never only gray (RNF-07, RNF-08).
3. **Overlapping pins merge.** Pins closer than 26 px on screen become one dark marker with their count. Tapping it opens the list of its pins; zooming in separates them.
4. **Filters change only the view.** Pendentes and Concluídos are toggles; on the Geral plan each discipline is a toggle too. On a plan of one discipline the discipline shows as a locked chip.
5. **Tap to create.** A tap on an empty point (not a drag, under 6 px of movement) puts a marker there and opens the pin form. While the form is open, another tap moves the marker. A tap on a pin opens its detail. A hint says "Toque na planta para criar um pin" until the first interaction.
6. **Phone vs computer.** On a phone the form and the detail dock under the canvas (up to 62% of the screen) and the canvas recenters on the marker. On a computer they sit in a 400 px side panel.

## The pin form

Order is the order of effort, top to bottom, with the primary button always visible at the bottom (52 px):

| Field | Rule |
| --- | --- |
| Foto | Required. One tap opens the camera. The photo is shrunk on the device before upload (see HANDOFF). |
| Descrição | Required, free text. |
| Cômodo | Required where the location has rooms (chips from them). Floors, towers and locations with no registered room have none, so the field is absent (ADR 0041, RF-502). |
| Disciplina | On the Geral plan the person picks one, with no default (RF-407). On a discipline plan it is inherited and locked (RF-408). Geral is never a choice (ADR 0028). |
| Empresa executora | Filled from the default of this unit and discipline as soon as the discipline is chosen. "Trocar" changes it for this pin only. No default shows "sem empresa", never blank (RF-307). |

Errors sit under their field, with an icon and words. A failed send keeps the draft and says so; the id is generated on the device, so a retry never creates the pin twice (ADR 0043).

## Pin detail

Photo, status badge, discipline chip (with the dot and the name), description, room, contractor, author and times. The primary button completes or reopens the pin. The menu has Editar (anyone linked to the project) and Excluir (the person who created the pin, and the manager; RF-508). Editing changes description, room and contractor; the discipline and the position do not move.

The admin reads and exports but never creates, edits, completes or deletes a pin (ADR 0024). A delivered project is read-only (RF-216).

## Plans

- **Upload.** PNG, JPG or PDF up to 25 MB. A PDF with several pages asks which page is the plan. The person chooses the discipline of the plan: Geral, or a discipline with its own plan.
- **A new plan does not replace the old one** (RF-412, ADR 0031): the sheet "Plantas desta unidade" lists every plan with its pin count, and the person picks the one to work on. Only the manager deletes a plan, with a dialog that counts what is lost.
- **Admin** may upload plans as the one exception to its read-only access (RF-116, RF-405); it still cannot touch pins.

## Contractors

- **Empresas executoras** (Configuração): list with where each is used, Adicionar, Renomear, Remover. The name is unique in the project, ignoring case, accents and repeated spaces. A contractor in use cannot be removed; the dialog says where it is used. Renaming propagates.
- **Local › Empresas por disciplina**: one default contractor per applicable discipline of the unit (RF-302, RF-305). Changing it affects only new pins. "Aplicar ao 2º andar" copies the defaults to every unit of the floor (RF-306, should).
- **Local › Pins da unidade**: the unit's pins with a Concluir/Reabrir button, the second way to change a pin's status (RF-507).

## States

See `qa.html`. Ids: P (plan), C (create pin), D (open and edit pin), E (contractors), L (unit page).

## Decisions made here, to be confirmed in review

| Decision | Why |
| --- | --- |
| Photo and description are required | RF-502 says the pin carries them, and the epic's last criterion is that the fields suffice for a worker to act alone. |
| No default discipline on the Geral plan | RF-407: the person chooses. A default would hide the choice behind a tap that is easy to miss with gloves. |
| Admin may upload a plan | RF-405 makes it the one exception to the admin's read-only access (RF-116); ADR 0024 blocks pins and statuses. |
| A contractor in use is not removed | Removing it would blank the pins and defaults that name it; renaming already covers the common case. |
| Cluster opens a list, not a zoom | Two pins on the same spot never separate by zoom, and the list is one tap. |
| Offline queue is out of v1 | RF-511 is a should; the form keeps the draft after a failed send. |

