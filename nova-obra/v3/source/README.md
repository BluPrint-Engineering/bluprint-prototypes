# Montar estrutura v3: subsolos, common areas in chosen towers, the floor of an area picked from a list

> Prototype for review. It changes two wizard steps of `nova-obra/v2`, Torres e andares and Áreas comuns, the help text of step 1 of Adicionar andares and the preview façade. Everything else behaves as in v2. The QA pages hold only the new and changed states (W17 to W20).

Every common area in these examples is a place with its own floor plan, where the team pins open issues: a party room, a gym, a garage, a roof terrace.

## What changes

1. **Subsolos per tower** (step 1). A stepper "Subsolos" (0 to 9, starts at 0) sits under "Térreo sem unidades". Each subsolo is an unnumbered floor below the Térreo, created empty: no unit and no common area. The person adds what each subsolo has, such as a garage, in step 2 under "Num andar só", or later on the floor's own page. Names: "Subsolo 1" is just below the Térreo, "Subsolo 2" below it, and so on, even with one subsolo alone. A new tower copies the previous tower's subsolos, as it copies its ranges. "Adicionar andares" does not offer subsolos.
2. **Common areas in chosen towers** (step 2, two or more towers). The group "Em cada torre" becomes "Nas torres". Each area is a row with the same towers menu as the rules: a party room only in Torre A, a gym only in Torre B. A new area starts with "Todas as torres". "Todas as torres" follows the tower count, so a tower added later also gets the area; the menu says so in its footer. One chosen tower gives one area, two give two.
3. **The floor of an area on one floor** (step 2, "Num andar só"). This group already exists; today the floor is typed as a number, so the Térreo cannot be chosen. The floor becomes a select of the chosen tower's floors, top to bottom: numbered floors, Térreo, subsolos. It starts on the top floor. Nothing is typed, so the "floor outside the ranges" error cannot happen while adding. This is where a subsolo gets its garage.
4. **Façade**. Subsolo rows sit below the Térreo, with the label in the sans font like "Térreo" and a label column wide enough for "Subsolo 9". A subsolo with no area shows only its label, like a floor without units today. Floor areas sit on their own line below the units, as in the readable-façade change. The "Da torre" row lists only the areas of that tower.
5. **Help text**, with the texts the help-text review approved for these screens: one line in view per section and the rest behind the help icon beside the step title, which opens in place below the title line. The icon here is a local stand-in for the shared help icon that the help-text review adds to the design system and to `apps/web`.

## Help text in steps 1 and 2 and in Adicionar andares

| Where | In view | Behind the help icon of the step title |
| --- | --- | --- |
| Step 1, Torres e andares | Nothing | Uma torre nova começa igual à anterior, sem o Hall em cada andar. Com uma torre só, ela não aparece na navegação: a obra abre direto na fachada. Depois de criar, qualquer nome se troca na própria unidade. |
| Faixas de andares | Andar fora de uma faixa não existe. | |
| Finais | Separe os finais com vírgula e espaço. | |
| Andares sem unidades | Só áreas comuns, como um andar de lazer. | |
| Subsolos (new) | A garagem e outras áreas do subsolo entram no passo 2. | |
| Hall em cada andar | Cada um usa 1 da reserva. | |
| Numeração das unidades | Vale para a obra toda. | |
| Step 2, Áreas comuns | Cada área comum usa 1 da reserva. | O hall de entrada e o Hall em cada andar estão no passo 1. |
| Nas torres (new) | Uma em cada torre escolhida. | |
| Towers menu footer (new) | Uma torre criada depois também ganha esta área. | |
| Adicionar andares, Novos andares | Nothing | Use andares que ela ainda não tem. Os andares novos entram na Torre B pela ordem do número, com as suas faixas e finais. |
| Andares novos | A Torre B tem hoje do 1º ao 10º andar. | |

Lines marked (new) come from this version; the help-text review checked them against the approved pattern and kept them as they are. The others are the approved texts.

## States

| Id | State |
| --- | --- |
| W17 | Step 1, Torre A with 2 subsolos; the subsolo starts empty |
| W17b | Step 1 with its help open |
| W18 | Step 2: Piscina in "Da obra"; Salão de festas only in Torre A; Academia only in Torre B |
| W18b | The towers menu of an area, open |
| W18c | "Num andar só": a Garagem in each subsolo of both towers and the Terraço on the 17º andar of Torre A |
| W18d | Adding an area on one floor: Torre and Andar selects, Subsolo of Torre B chosen |
| W18e | One tower: no "Nas torres" group and no towers menu; garages in the subsolos, Salão de festas on the Térreo, Terraço on the 17º andar |
| W18f | Step 2 with its help open |
| W19 | Preview: the reservation counts tower and floor areas (86 of 400); a subsolo alone spends nothing |
| W19b | Façade bottom: Térreo, Subsolo 1, Subsolo 2 with the garages added in step 2, then "Da torre" |
| W19c | Check panel of a garage: changed in Áreas comuns, step 2 |
| W20 | Adicionar andares with the help of Novos andares open |

## Technical notes for `apps/web`

- The API does not change. `POST /structure` already accepts floors at any position, a floor with no children, and a common area under any tower or floor. Floor order is stored, not derived from the name, so a subsolo is an unnumbered floor placed before the Térreo. `floorNumber` in `locations/floorLabel.ts` already treats "Subsolo 2" as unnumbered.
- Draft (`wizardDraftFormat.ts`): `TowerDraft` gains `basements`; tower areas gain `towers: "all" | string[]` (tower keys, like rules); a floor area names its floor as a numbered floor, the Térreo or a subsolo depth instead of a typed number. Each change bumps `STRUCTURE_DRAFT_VERSION`, which discards older drafts whole (draft decision: the draft lives in the browser).
- Plan: `planTower` adds subsolo floors first (deepest first), then the Térreo, then the numbered floors. A subsolo spends nothing from the reservation; each area added to it spends 1, as any common area. `addTowerAreas` keeps only the areas whose towers include the tower.
- Several wizard files treat the Térreo as the only unnumbered floor: `preview/locationCheck.ts` writes "<label> andar" for any other label, `preview/PlanFacade.tsx` picks the sans font only for "Térreo", and `steps/DraftBatch.tsx` and `steps/AdjustmentList.tsx` list the Térreo by name. Each must handle subsolos.
- The rules' towers menu becomes one shared towers menu with its own label and footer, used by rules and by the "Nas torres" group.
- Name clashes on one floor (two areas with the same name, or one named "Hall de entrada" on the Térreo) keep the current message "Esse andar já tem uma área comum com esse nome.".
- The product rule in `docs/requisitos.md` (RF-206) gains one sentence per change.

## Prototype limits

- Removing a tower or a subsolo does not clean the areas that pointed at it; the app keeps its current validation for a floor that no longer exists.
- The help icon opens without animation; the help-text review sets its motion.
- The façade label column widens for every tower with a subsolo; the final width follows the readable-façade change.
