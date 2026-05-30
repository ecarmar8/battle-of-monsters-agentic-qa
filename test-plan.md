# Battle of Monsters QA Test Plan

## Objective
Validate the Battle of Monsters application at http://localhost:3000 with a focus on functional behavior, UI consistency, responsive design, typo accuracy, and image rendering.

## Scope
- Monster selection and enemy assignment
- Battle execution and result generation
- API request/response flows
- Loading, state handling, and edge cases
- UI consistency vs. reference images in `/images`
- Responsive behavior across mobile, tablet, and desktop
- Typographic and label validation
- Console, network, and image diagnostics

## Deliverables
- `test-plan.md`
- `bug-report.md`
- `chat-history.md`
- `.chat-history/log.md`

## Approach
1. Review the application source and existing workspace structure.
2. Create and maintain the required deliverables.
3. Execute exploratory functional testing.
4. Validate UI against reference images: `initial-state.png`, `monster-selected.png`, `battle-result.png`, `mobile-view.png`.
5. Perform typo and label validation across pages.
6. Perform responsive testing at mobile, tablet, and desktop widths.
7. Inspect console logs, network requests, and image loading behavior.
8. Record confirmed defects with reproducible evidence.
9. Perform QA lead validation pass to remove duplicates and confirm severity.

## Test Focus Areas
- Functional: monster selection, random enemy selection, battle start, win/loss flow, button behavior, error handling
- UI: layout, spacing, card rendering, progress bars, image visibility, typography
- Responsive: viewport adaptation, overflow, scaling, button accessibility
- Typo: headings, buttons, labels, messages, capitalization, punctuation
- Images: visible rendering, broken placeholders, network failures, CORS, aspect ratio

## Reference Assets
- `/images/initial-state.png`
- `/images/monster-selected.png`
- `/images/battle-result.png`
- `/images/mobile-view.png`
