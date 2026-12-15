# Handoff - Planta v1

Built from design-system primitives already in the skill: Button, Badge, Alert, Sheet, AlertDialog, DropdownMenu, Input, Skeleton, Toast, Icon. Tokens: `--discipline-plumbing`, `--discipline-electrical`, `--pin-done`, `--pin-outline`, `--pin-outline-width`, `--field-surface`. Local stand-ins to add to the design system with the first slice: the lucide glyphs `camera`, `zoom-in`, `zoom-out`, `scan`, `upload`, `file-text`. The pin marker, the plan canvas and the discipline legend chip become design-system components (the readme says domain objects belong there) in slices 3.2 and 3.4.

| Screen | Route | Slice |
| --- | --- | --- |
| Planta | `/projects/:id/locations/:locationId/plan` | 3.1 to 3.5 |
| Empresas executoras | `/projects/:id/configuration/companies` | 3.6 |
| Local | existing unit page | 3.7, 3.8 |

## Technical decisions the slices rely on

- **Plans are resized in the browser.** An image above 4096 px on the long side is downscaled to 4096 px; for a PDF, pdf.js loads lazily, renders the chosen page at up to 4096 px, and the app uploads that image. Storage holds one image per plan; `plan.image_width` and `plan.image_height` are its pixels.
- **Photos are shrunk on the device.** Canvas resize to 1600 px on the long side, JPEG quality 0.8, target under 500 KB; the original never leaves the phone (RNF-09).
- **Upload goes straight to storage.** The API issues a presigned PUT for a key it generated and checks the object afterwards; the client sends the client-generated pin and photo ids (ADR 0043). This is decided in ADR 0100; the provider is the one chosen in #19.
- **Zoom and pan** use pointer events (two pointers pinch) and a CSS transform on a stage that keeps the image's aspect ratio. No library. Limits 1x to 5x.
- **Contractor default** is `location_discipline_contractor (location_id, discipline_id) -> contractor_id` (data model section 6); the pin copies it when created and stores `contractor_id` (nullable).

## Slices, in order

| # | Slice | States | Depends on |
| --- | --- | --- | --- |
| 3.1 | Subir planta da unidade: `plan` table, presigned upload, sheet and empty state | P1, P1b, P2 to P2h | #19 storage |
| 3.2 | Ver a planta: canvas, zoom, pan, filters, plan switcher, pin markers and clusters (read-only pins) | P3 to P3g, P6, P7 | 3.1 |
| 3.3 | Excluir planta (gerente) | P7b | 3.2 |
| 3.4 | Criar pin tocando na planta: `pin` and `pin_photo`, photo shrink, form without the contractor row | C1, C3, C4, C7, C8, C9 | 3.2, #19 |
| 3.5 | Abrir, concluir, editar e excluir pin | D1 to D7 | 3.4 |
| 3.6 | Empresas executoras da obra: `contractor`, the settings screen | E1 to E7 | none |
| 3.7 | Empresa padrão por disciplina e no pin: `location_discipline_contractor`, the Local card, the pin form row | L1 to L4, C2, C5, C6 | 3.4, 3.6 |
| 3.8 | Pins da unidade no Local: list and status button | L1, L5 | 3.5 |

Not in v1: offline queue (RF-511), several photos per pin (RF-509), reposition a Geral pin (RF-413), comments (RF-512).
