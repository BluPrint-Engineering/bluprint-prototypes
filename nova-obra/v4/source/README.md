# Montar estrutura v4: the first-time tutorial

> Prototype for review. It adds a guided tutorial to the Montar estrutura wizard and to Adicionar andares, on top of `nova-obra/v3`. It also carries the approved help texts of steps 3, 4 and 5. Everything else behaves as in v3. The QA pages hold only the tutorial states (T1 to T10).

The wizard takes a while the first time, and it saves work later. The tutorial explains it once, where each thing is, in short sentences.

## How it works

1. **One short chapter per step.** Each wizard step has a chapter of one to four stops. A chapter starts by itself the first time the person reaches its step: on a phone when the step opens; on a computer, the step 1 chapter when the wizard opens and each other chapter when its section reaches the upper half of the window.
2. **A stop** highlights one part of the screen with a 2 px ring, dims the rest and explains it in one sentence. The popover shows "Tutorial · N de M", the sentence, and the buttons Pular, Voltar (from the second stop) and Próximo, or Entendi on the last stop of the chapter. An arrow points at the highlighted part.
3. **Seen.** Entendi marks that chapter as seen. Pular, and Esc, mark the whole tutorial as seen. A seen chapter does not start by itself again.
4. **Tutorial button.** A ghost button with a graduation cap and the word "Tutorial" sits in the wizard header, at the right of the back link on a phone and at the right of the title on a computer. It plays the chapter of the step in view again, seen or not.
5. **Never on top of something else.** A chapter waits while a dialog, the check panel or a menu is open, and does not start on a delivered project. While a stop is open, taps behind it do nothing.
6. **Adicionar andares** uses the same chapters without the stop on the final button, because that mode keeps no draft.

In the app, "seen" is kept on the person's account, so a chapter does not repeat on another device (GET and PUT /me/tutorial). The prototype keeps it only in the page's memory, so a reload starts again.

## Stops and texts

| Chapter | Stop | Highlights | Sentence |
| --- | --- | --- | --- |
| 1 Torres e andares | 1 | First floor range of the first tower | Cada faixa cria vários andares de uma vez, com os mesmos finais. |
| | 2 | The Finais field | Cada final vira uma unidade por andar: 01 e 02 no 2º andar são 201 e 202. |
| | 3 | The help icon of the step title | Dúvida num passo? O ícone ao lado do título explica mais. |
| | 4 (computer only) | The preview panel | A prévia mostra o resultado enquanto você preenche. |
| 2 Áreas comuns | 1 | The three groups: Da obra, Nas torres, Num andar só | Cada área comum fica na obra, nas torres escolhidas ou num andar só. With one tower: Cada área comum fica na obra ou num andar só. |
| 3 Tipologias | 1 | The unit types catalog | Tipologia é a lista de cômodos de um tipo de unidade. |
| | 2 | Onde se aplica, with its rules | As regras dizem qual tipologia cada unidade recebe, por final e andar. |
| 4 Disciplinas | 1 | Ajustes por local and its button | Um local com outras disciplinas, como a garagem, se ajusta aqui. |
| | 2 (computer only) | The Criar estrutura button of the preview | O rascunho fica guardado até você criar a estrutura. |
| 5 Prévia (phone only) | 1 | The façade | Toque num local da prévia para conferir o que ele vai receber. |
| | 2 | The Criar estrutura button of the bottom bar | O rascunho fica guardado até você criar a estrutura. |

Nine stops on a phone and nine on a computer, never more than four in a row. No sentence repeats a help text: the stops point at things, and the help icons keep the details.

## Accessibility

- The popover is a modal dialog named by its counter and described by its sentence. Focus moves to Próximo on each stop, Tab stays inside the popover, and focus returns to the Tutorial button when the tutorial ends.
- Esc is Pular. The arrow keys move between stops.
- The highlight is never color alone: a ring, the dimmed rest, the arrow and the sentence all point at the same part.
- With reduced motion, the page jumps to each stop and the highlight moves without animation.
- Every button is 44 px tall. On a phone, the popover stays above the bottom bar and inside the visible area when the on-screen keyboard is open; opening a stop takes focus off the field, which closes the keyboard.

## Help texts of steps 3, 4 and 5

v4 carries the texts approved in the help-text review for these steps, so the stops sit on the screens that will ship:

| Where | In view | Behind the help icon |
| --- | --- | --- |
| Step 3, Tipologias | Nothing | |
| Áreas comuns catalog | Só valem para áreas comuns. | Escolhidas no Hall em cada andar, no hall de entrada e em cada área comum. |
| Onde se aplica | Cada regra dá uma tipologia a finais e andares. | Final que a torre não tem fica de fora, sem erro. Unidade sem regra fica sem tipologia, e os cômodos dela se cadastram nela. |
| Step 4, Disciplinas | Andares e torres começam só com Hidráulica e Elétrica. | Geral vale em todo local e não entra na lista. Depois de criar, ligue ou desligue disciplinas em cada local ou em lote. A escolha de onde uma disciplina vale fica definida na criação. Cor e planta própria se ajustam na configuração. |
| Ajustes por local | Marque locais na prévia ou escolha um andar ou torre. Empty: Nenhum ajuste. | |
| A discipline row | Em todas as unidades e áreas comuns | |
| Step 5, Prévia | Depois de criar, tudo se ajusta na fachada. | A estrutura também se ajusta na configuração da obra. Até criar, o rascunho fica guardado, mesmo se a página for atualizada. |

## States

| Id | State |
| --- | --- |
| T1 | First time in the wizard: stop 1, the floor range |
| T2 | Stop 2, the Finais field |
| T3 | Stop 3, the help icon; on a phone the last stop of the chapter, with Entendi |
| T4 | The preview: on a computer stop 4 of chapter 1, the panel at the side; on a phone stop 1 of chapter 5, the façade |
| T5 | Chapter 2, Áreas comuns |
| T6 | Chapter 3, the unit types catalog |
| T7 | Chapter 3, the rules |
| T8 | Chapter 4, Ajustes por local |
| T9 | The final button: on a phone in the bottom bar of step 5; on a computer in the preview, at the end of chapter 4 |
| T10 | After Pular: nothing dimmed, the Tutorial button in the header |

## Prototype limits

- The Tutorial button icon is an inline stand-in for the lucide `graduation-cap` glyph, which the design system does not have yet.
- The popover is drawn by the prototype. The app uses react-joyride 3.2.0 with its tooltip replaced by this balloon (`tooltipComponent`), in these tokens.
- The prototype does not simulate the on-screen keyboard.
