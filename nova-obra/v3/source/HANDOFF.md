# Handoff - Montar estrutura v3

Built only from BluPrint design-system primitives already used in v2 (Button, Checkbox, DropdownMenu, Field, Input, the type select). No new primitive or variant. The help icon is a local stand-in for the shared help icon (HelpTip and the circle-help glyph) that the help-text review adds.

| Screen | Route | What changes |
| --- | --- | --- |
| Montar estrutura, step 1 | `/projects/:id/structure/new` | "Subsolos" stepper per tower; help text behind the help icon |
| Montar estrutura, step 2 | same | "Nas torres" with a towers menu per area; "Num andar só" picks the floor from a list with the Térreo and the subsolos; help text behind the help icon |
| Montar estrutura, preview | same | Subsolo rows below the Térreo; floor areas on a line below the units; "Da torre" per tower |
| Adicionar andares | `?tower=` | Help text of step 1 behind the help icon |

Slices, in order:

1. Tower areas in chosen towers: W18, W18b, W18e.
2. The floor of an area picked from a list, with the Térreo: W18c, W18d, W18e. Independent of slice 1.
3. Subsolos: W17, W18c, W19, W19b, W19c. Builds on slice 2 and on the readable-façade change.
4. Help text of steps 1 and 2 and of Adicionar andares behind the help icon: W17b, W18f, W20. Builds on slices 1 to 3 and on the help icon of the help-text review.
