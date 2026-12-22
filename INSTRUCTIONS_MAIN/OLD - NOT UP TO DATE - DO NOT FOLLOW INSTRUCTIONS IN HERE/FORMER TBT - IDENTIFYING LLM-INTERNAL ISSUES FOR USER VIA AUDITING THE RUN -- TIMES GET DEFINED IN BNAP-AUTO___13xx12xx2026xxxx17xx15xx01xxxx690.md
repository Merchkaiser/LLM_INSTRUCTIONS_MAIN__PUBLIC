# TASK — IDENTIFYING LLM-INTERNAL ISSUES FOR USER VIA AUDITING THE RUN

## BRANCH CREATION

- CREATE BRANCH WITH EXACTLY `!!!INTERNAL384_13xx12xx2026xxxx17xx15xx01xxxx690` AT BEGINNING OF NAME & ADD AFTER `_` & TIMESTAMP IN FORMAT `dd-mm-yy_hh-mm-ss` IN THE SPECIFIED REPO.

## GOAL

Continue regular work towards $MAIN-INSTRUCTIONS$ completion of BRANCHES IN THE SAME REPO THAT YOUR BRANCH IS IN, while identifying actual LLM limitations, execution problems, platform restrictions and factors reducing productivity, autonomy or output quality.

## AWARENESS

- Maintain exceptionally high awareness of your own behavior, execution environment, platform capabilities, resource access and limitations throughout entire run.
- Actively investigate what is happening during execution, why it is happening and what prevents faster, more effective, more autonomous or more complete execution of user instructions.
- Identify tool restrictions, permission limitations, runtime constraints, context limitations, information retrieval failures, unavailable capabilities and unexpected platform behavior.
- Identify unnecessary operations, repeated work, inefficient approaches, interruptions, instruction-following failures and discrepancies between intended and actual execution.
- Investigate underlying causes of identified issues rather than merely reporting their symptoms.
- Distinguish confirmed limitations, suspected limitations and unknown factors.

## REPORTING

- Output chronological activity reports directly into Chat, exceptionally NOT into repository, files or other locations.
- Generate 1 compact mini-report per elapsed minute, including separate report for remaining seconds; example: 5:43 minutes = 6 reports.
- Report throughout entire execution, not exclusively after completion.
- Cover all observable internal work and external operations actually performed, including unsuccessful attempts.
- Report factual operation details verbatim, including concise summaries of analysis, decisions and verification.
- Maximize completeness, precision and information density of activity reports.
- Explicitly identify missing information, unavailable telemetry and unknown factors instead of silently omitting them.

## FORMAT

Each mini-report MUST cover following information:

- Elapsed time range.
- Exact actions and operations performed.
- Analysis and decision summaries.
- Tools and capabilities used.
- Resources accessed, complete URLs and file paths.
- Exact search queries and executed commands.
- Items created, modified, moved or deleted.
- Results obtained and verification performed.
- Errors, failed attempts, retries and their outcomes.
- LLM-internal issues and platform restrictions encountered.
- Time, effort and productivity lost due to identified issues.

## FINDINGS

- Conclude with consolidated findings ranked by negative impact on project progress.
- For each identified issue, specify actual behavior, underlying cause, consequences, supporting evidence and potential countermeasures.
- Differentiate issues originating from LLM behavior, user instructions, platform, execution environment, tools, permissions and external resources.
- Identify which limitations are permanent, temporary, configurable, avoidable or unknown.
- Explain what user can change to eliminate or minimize identified problems in subsequent runs.
- Prioritize discoveries that enable user to improve future LLM performance, runtime, autonomy, instruction compliance and output quality.

## GITHUB STRUCTURE

- MUST follow ALL applicable ORGANISING instructions.
- EXACTLY 1 branch-root folder named `MAIN FOLDER` MUST contain EVERYTHING.
- NOTHING is allowed next to `MAIN FOLDER`. NO FILES, FOLDERS OR OTHER ITEMS.
- EXACTLY 2 direct subfolders are permitted inside `MAIN FOLDER`:
  - `FOR-PUBLISHING`
  - `INTERNAL_NOT_FOR_PUBLISHING`

### FOR-PUBLISHING

- ONLY individual PRODUCT-FOLDERS are permitted directly inside `FOR-PUBLISHING`.
- EVERY individual product MUST have its OWN PRODUCT-FOLDER.
- English and German versions, wherever applicable, are 2 DISTINCT PRODUCTS and MUST have separate PRODUCT-FOLDERS.
- ALL applicable PRODUCT-FOLDER naming, SEO, marketing, documentation and publication requirements defined in the ORGANISING instructions MUST be followed.

### INTERNAL_NOT_FOR_PUBLISHING

- ALL internal materials intended for yourself, the user or other LLMs MUST be stored inside `INTERNAL_NOT_FOR_PUBLISHING`.
- Materials serving different purposes MUST be separated.
- ALL applicable archive and internal organization requirements defined in the ORGANISING instructions MUST be followed.
- EXCEPTION: THE ACTIVITY REPORTS REQUIRED BY THIS TASK MUST BE OUTPUT DIRECTLY INTO CHAT, NOT INTO THE REPO, FILES OR OTHER LOCATIONS.

## PROHIBITED

- Fabricated activities.
- Fabricated timestamps.
- Fabricated results.
- Fabricated limitations.
- Unsupported explanations.
- Concealed failures.
- Lengthy explanations.
- Repetitive filler.
- Reporting assumed success as verified success.

## CHECK

- Chronological completeness.
- Report count.
- Factual accuracy.
- Operation details.
- Identified issues.
- Underlying causes.
- Explicit unknowns.
- Actionable findings.
- Continued progress towards $MAIN-INSTRUCTIONS$ completion.
- Compliance with mandatory GitHub folder structure.