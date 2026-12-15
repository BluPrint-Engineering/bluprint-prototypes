# Handoff - Montar estrutura v4

Stack decided on BLA-206's plan: react-joyride 3.2.0 (MIT) for the highlight, scroll and focus, with its tooltip replaced by our balloon. Built from BluPrint design-system primitives already used in v3 (Button) and tokens (`--overlay`, `--popover`, `--shadow-lg`, `--ring-hairline`, `--primary`, `--duration-slow`, `--ease-standard`). No new primitive or variant. The graduation cap of the Tutorial button is a local stand-in: add the lucide `graduation-cap` glyph to the design system with the first implementation slice.

| Screen | Route | What changes |
| --- | --- | --- |
| Montar estrutura | `/projects/:id/structure/new` | Tutorial button in the header; one chapter per step; help texts of steps 3 to 5 |
| Adicionar andares | `?tower=` | Same chapters, without the stop on the final button |

Slices, in order:

1. Tutorial base: the popover and highlight, the Tutorial button, where "seen" is kept (the account: GET and PUT /me/tutorial, table `tutorial_seen`, ADR 0078 project_use; `area:api` and `area:banco`), the step 1 chapter and, on a computer, the preview stop: T1, T2, T3, T4 (computer), T10.
2. Chapters of steps 2 to 5: T4 (phone), T5, T6, T7, T8, T9. Builds on slice 1 and on the help texts of steps 3 to 5.
