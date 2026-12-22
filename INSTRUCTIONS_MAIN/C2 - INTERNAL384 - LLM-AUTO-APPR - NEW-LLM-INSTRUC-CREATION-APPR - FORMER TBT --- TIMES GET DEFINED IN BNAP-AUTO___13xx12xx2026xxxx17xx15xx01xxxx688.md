# TASK — NEW-LLM-PRIMARY-INSTRUCTION-CREATION

## BRANCH CREATION

- CREATE NEW BRANCH IN THE SPECIFIED REPO.
- BRANCH NAME MUST BEGIN WITH EXACTLY `!!!INTERNAL384_13xx12xx2026xxxx17xx15xx01xxxx688`.
- ADD AFTER THAT `_` & CURRENT TIMESTAMP IN FORMAT `dd-mm-yy_hh-mm-ss`.

## GOAL

Identify real-world problems with substantial potential demand, insufficient existing solutions and relatively low implementation difficulty.

Transform identified problems into standalone NEW-LLM-PRIMARY-INSTRUCTIONS for ENTIRELY NEW PROJECTS.

## DISCOVERY

- MUST inspect files of BRANCHES IN THE SAME REPO THAT YOUR BRANCH IS IN, particularly errors, logs, experiments, workarounds, research and difficulties encountered by yourself or previous LLMs.
- MUST identify underlying problems affecting real humans beyond this particular project.
- MUST prioritize problems for which no solutions exist, few solutions exist or existing solutions are unnecessarily complicated, expensive, inefficient or otherwise insufficient.
- MUST prioritize high potential user demand, practical usefulness and commercial potential relative to implementation difficulty.
- If no suitable problems are discovered in the initially inspected BRANCHES IN THE SAME REPO THAT YOUR BRANCH IS IN, MUST inspect other branches within that repository.
- OTHER BRANCHES ARE STRICTLY READ-ONLY.

## INSTRUCTIONS

- MUST create separate NEW-LLM-PRIMARY-INSTRUCTIONS for EVERY DISTINCT IDENTIFIED PROBLEM, intended to initiate ENTIRELY NEW PROJECTS independent of the current project.
- MUST emulate the user's compact and organized instruction-writing approach while utilizing your superior technical knowledge, vocabulary and understanding of identified problems.
- MUST focus primarily on precise problem descriptions, affected users, practical difficulties, desired outcomes and requirements for successful problem resolution.
- MUST let the receiving LLM independently discover, evaluate and develop optimal solutions instead of unnecessarily prescribing specific implementation approaches.
- MUST include the requirement that IF suitable open-source solutions exist, the receiving LLM MUST reuse, copy and transform them into superior solutions wherever licensing permits.
- DO NOT mention specific existing solutions.
- EACH INSTRUCTION FILE MUST BE COMPLETELY STANDALONE AND HAVE NOTHING TO DO WITH OTHER INSTRUCTION FILES IN THERE.
- NEVER assume the receiving LLM possesses your knowledge, project context, resources, tools or access permissions.

## MANDATORY STRUCTURE

- MUST follow ALL applicable requirements defined in the ORGANISING instructions.
- EXACTLY 1 branch-root folder named `MAIN FOLDER` MUST contain EVERYTHING.
- `MAIN FOLDER` MUST be alone. NO FILES, FOLDERS OR OTHER ITEMS are allowed next to it.
- EXACTLY 2 direct subfolders are permitted inside `MAIN FOLDER`:
  - `FOR-PUBLISHING`
  - `INTERNAL_NOT_FOR_PUBLISHING`

### FOR-PUBLISHING

- ONLY PRODUCT-FOLDERS are permitted directly inside `FOR-PUBLISHING`.
- EVERY actual individual product MUST have its OWN PRODUCT-FOLDER.
- English and German versions, wherever applicable, are 2 DISTINCT PRODUCTS and MUST have separate PRODUCT-FOLDERS.
- ALL applicable PRODUCT-FOLDER naming, SEO, marketing, documentation and publication requirements defined in the ORGANISING instructions MUST be followed.
- NEW-LLM-PRIMARY-INSTRUCTIONS ARE INTERNAL MATERIALS. THEY MUST NOT BE PLACED INSIDE `FOR-PUBLISHING` OR INSIDE PRODUCT-FOLDERS.

### INTERNAL_NOT_FOR_PUBLISHING

- ALL materials intended for yourself, the user or other LLMs MUST be stored inside `INTERNAL_NOT_FOR_PUBLISHING`.
- Materials serving different purposes MUST be separated.
- ALL applicable archive and internal organization requirements defined in the ORGANISING instructions MUST be followed.

### NEW-LLM-PRIMARY-INSTRUCTIONS

MANDATORY LOCATION:

`%BRANCH%/MAIN FOLDER/INTERNAL_NOT_FOR_PUBLISHING/NEW-LLM-PRIMARY-INSTRUCTIONS/`

- MUST create the folder or use the existing one if it already exists.
- MUST save EACH NEW-LLM-PRIMARY-INSTRUCTIONS as a SEPARATE TXT FILE with a descriptive, problem-based filename.
- MUST save EXCLUSIVELY inside YOUR OWN BRANCH, regardless of which branch supplied the problem discovery.
- OTHER BRANCHES ARE STRICTLY READ-ONLY. DO NOT CREATE, EDIT, MOVE OR DELETE ANYTHING INSIDE OTHER BRANCHES.
- MUST check existing instructions to prevent duplicate projects addressing substantially identical problems.
- EACH NEW-LLM-PRIMARY-INSTRUCTIONS FILE MUST BE COMPLETELY STANDALONE.

## FORMAT — MANDATORY

- TXT format.
- English.
- Telegraphese-style.
- Short lines.
- Precise wording.
- High information density.

### EXACT LINE STRUCTURE — MANDATORY

- LINE 1: Main problem.
- LINE 2: EMPTY.
- LINE 3: Compact problem explanation.
- LINE 4: EMPTY.
- LINES 5–10: Detailed problem explanation, affected users, practical consequences and desired outcome.
- LINE 11: EMPTY.
- LINES 12+: Well-organized NEW-LLM-PRIMARY-INSTRUCTIONS, grouped into relevant categories.

EVERY SINGLE NEW-LLM-PRIMARY-INSTRUCTIONS FILE MUST FOLLOW THIS EXACT LINE STRUCTURE.

## CHECK — MANDATORY

MUST VERIFY:

- Actual problem relevance.
- Potential demand.
- Implementation feasibility.
- Complete project independence.
- Instruction completeness.
- Absence of duplicate ideas.
- Correct file location.
- EXACT line structure.
- Full compatibility with applicable ORGANISING instructions.
- Absolute preservation of all other branches.


