# Handoff - Planta e pins v1

Built from BluPrint design-system primitives (Button, Badge, SegmentedControl, DropdownMenu, Sheet, Input, Checkbox, Toast, Avatar, Logo, Icon) and tokens (`--discipline-*`, `--pin-outline`, `--field-surface`, `--overlay`, `--ring-hairline`). Local stand-ins to add to the design system with the slice that first needs them:

- Lucide glyphs `minus`, `upload`, `camera`, `file-text`, `image`, `send`, `maximize` and `crop`.
- The pin marker as a component: number, finished and selected states.
- A multi-line text field for the pin description, and a character counter for the pin title.
- The `?` help follows the app's existing `HelpTip` (`apps/web/src/components/HelpTip.tsx`).

| Screen | Reached from | Notes |
| --- | --- | --- |
| Unit page, Planta | A unit on the façade | Plan chips, plan viewer, pin cards, form, detail, revisão anterior, Mover |
| Unit page, Local | Same page, Local tab | Pending pins per discipline, rooms |
| Subir planta | Unit page menu, plan menu or a dashed chip | Página, Prévia (whole page, Recortar as an extra), Detalhes |
| Empresas da obra | Configuração da obra | List, edit, deactivate, reactivate |

Not in this version: opening, editing and deleting a saved photo. It gets its own design round.

Routes, storage and API shapes are decided in the technical refinement that follows this prototype.
