# Battle of Monsters Bug Report

## Confirmed Bugs

1. Title: Battle page heading typo
   Category: UI / Typo
   Severity: Low
   Description: The main page heading is rendered as "Battle of Monters" instead of "Battle of Monsters".
   Steps to Reproduce:
   1. Open the application.
   2. Observe the main heading text.
   Expected Result: "Battle of Monsters"
   Actual Result: "Battle of Monters"
   AI Tool Used: Source code inspection
   Prompt Used: Execute the workflow that is in the copilot-instructions.md

2. Title: Start battle button label typo
   Category: UI / Typo
   Severity: Low
   Description: The battle start button label is spelled "Start Batle" instead of "Start Battle".
   Steps to Reproduce:
   1. Open the application.
   2. Inspect the start battle button label.
   Expected Result: "Start Battle"
   Actual Result: "Start Batle"
   AI Tool Used: Source code inspection
   Prompt Used: Execute the workflow that is in the copilot-instructions.md

3. Title: Random enemy selection is hardcoded and incorrect
   Category: Functional
   Severity: High
   Description: The `randomMonsterSelect` function filters monsters using `id == 'monster-2'` instead of excluding the selected monster, causing the computer opponent to always be monster-2 or potentially undefined.
   Steps to Reproduce:
   1. Select any monster from the list.
   2. Observe the randomly assigned computer monster.
   Expected Result: A random enemy monster different from the selected one.
   Actual Result: The enemy is always `monster-2` for all selections, independent of the selected monster.
   AI Tool Used: Source code inspection
   Prompt Used: Execute the workflow that is in the copilot-instructions.md

4. Title: Monster battle progress bar uses wrong attack value and typo in defense label
   Category: UI / Functional
   Severity: Medium
   Description: The monster battle card renders Attack progress as `0` because the attack value is hardcoded, and the Defense label is misspelled as "Deffense".
   Steps to Reproduce:
   1. Select a monster.
   2. Inspect the computer or player monster card progress bars.
   Expected Result: Attack progress reflects `monster.attack` and the label reads "Defense".
   Actual Result: Attack progress is always `0`, and the label reads "Deffense".
   AI Tool Used: Source code inspection
   Prompt Used: Execute the workflow that is in the copilot-instructions.md

5. Title: Monster list empty state typo
   Category: UI / Typo
   Severity: Low
   Description: The empty monster list message is displayed as "No monsters avalable" instead of "No monsters available".
   Steps to Reproduce:
   1. Load the application with an empty monster list context.
   2. Observe the empty state message.
   Expected Result: "No monsters available"
   Actual Result: "No monsters avalable"
   AI Tool Used: Source code inspection
   Prompt Used: Execute the workflow that is in the copilot-instructions.md

---

## Additional Findings

* The battle page heading and start button both contain typos that impact user trust.
* The random opponent selection logic is functionally broken and may produce a non-random or invalid result.
* The progress bar rendering is inconsistent with expected monster stats.
* The backend is defined to run on port 3001 with CORS configured for http://localhost:3000.

---

## AI Workflow

* Created and initialized QA deliverables: `test-plan.md`, `bug-report.md`, `chat-history.md`, `.chat-history/log.md`.
* Inspected key application source files and identified confirmed UI and functional defects.
* Validated API intent from `data/server.js` and identified existing backend port usage.
* Prepared the next phase of dynamic testing and responsive verification.
