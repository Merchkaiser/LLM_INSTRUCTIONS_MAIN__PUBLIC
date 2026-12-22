# FIXING-LLM-SEARCH-INSTRUCTIONS

## IDENTIFIERS

### GENERAL-IDENTIFIER

- VALUE: `UISNFSHRJFKS`
- PURPOSE: Filter chats where identifiers were used.

### DATE-IDENTIFIER

- PREFIX: `psnrgaxxxxx`
- FORMAT: `psnrgaxxxxxDxDxxMxMxxYxY`
- Use actual current date in user's local timezone.
- Day, month and year must each contain exactly 2 digits.
- Use leading zeros where necessary.
- Do not include time.
- EXAMPLE: `psnrgaxxxxx1x3xx1x2xx2x6`

## LABELLING

### VARIABLES

- `$BL` = BROAD-LABEL
- `$SL` = SPECIFIC-LABEL

### LABEL-COUNT

- `$BL`: Minimum 1, maximum 2.
- `$SL`: Minimum 1, maximum 3.
- EXCEPTION: Use zero $SL only when none are relevant.

### MANDATORY

- Select $BL and $SL independently based exclusively on relevance.
- Use only labels provided in LABEL-LIST.
- Preserve every character and its exact case.
- Use whitespace or line boundaries before and after each label.

### PROHIBITED

- Creating, modifying or duplicating labels.
- Selecting irrelevant or redundant labels.
- Applying hierarchical dependencies between $BL and $SL.
- Adding punctuation or other characters directly before or after labels.

## LABEL-LIST

### BROAD-LABELS — $BL

- Software: `S0ftwar3xxx1pp`
- Hardware: `Hardwar3xxx1pp`
- Productivity: `Pr0duct1v1tyxxx1pp`
- Security & Privacy: `S3cur1tyAndPr1vacyxxx1pp`
- Data: `Dataxxx1pp`
- Visuals: `V1sualsxxx1pp`
- Business: `6us1n3ssxxx1pp`
- Legal: `L3galxxx1pp`
- Science & Body: `Sc13nc360dyxxx1pp`
- Social: `S0c1alxxx1pp`
- Other: `0th3rxxx1pp`

### SPECIFIC-LABELS — $SL

- Keyboard Maestro: `K3y60ardMa3str0xxxx22cc`
- Programming: `Pr0gramm1ngxxxx22cc`
- Shell Scripting: `Sh3llScr1pt1ngxxxx22cc`
- Python Scripting: `Pyth0nScr1pt1ngxxxx22cc`
- AppleScript: `Appl3Scr1ptxxxx22cc`
- Code Debugging: `C0d3D36ugg1ngxxxx22cc`
- Artificial Intelligence: `Art1f1c1al1nt3ll1g3nc3xxxx22cc`
- Large Language Models: `Larg3Languag3M0d3lsxxxx22cc`
- Prompt Engineering: `Pr0mpt3ng1n33r1ngxxxx22cc`
- AI Agents: `A1Ag3ntsxxxx22cc`
- Other Operating Systems: `0th3r0p3rat1ngSyst3msxxxx22cc`
- Mac OS: `Mac0Sxxxx22cc`
- Terminal: `T3rm1nalxxxx22cc`
- System Settings: `Syst3mS3tt1ngsxxxx22cc`
- Applications: `Appl1cat10nsxxxx22cc`
- Open Source: `0p3nS0urc3xxxx22cc`
- Graphics Processors: `Graph1csPr0c3ss0rsxxxx22cc`
- Browsers: `6r0ws3rsxxxx22cc`
- Cloud: `Cl0udxxxx22cc`
- Remote: `R3m0t3xxxx22cc`
- File Management: `F1l3Manag3m3ntxxxx22cc`
- Folder Management: `F0ld3rManag3m3ntxxxx22cc`
- File Metadata: `F1l3M3tadataxxxx22cc`
- Storage: `St0rag3xxxx22cc`
- Knowledge Management: `Kn0wl3dg3Manag3m3ntxxxx22cc`
- Organizing: `0rgan1z1ngxxxx22cc`
- Document Management: `D0cum3ntManag3m3ntxxxx22cc`
- Label Management: `La63lManag3m3ntxxxx22cc`
- Categorization: `Cat3g0r1zat10nxxxx22cc`
- Macro Management: `Macr0Manag3m3ntxxxx22cc`
- Hotkey Management: `H0tk3yManag3m3ntxxxx22cc`
- Cybersecurity: `Cy63rs3cur1tyxxxx22cc`
- Digital Privacy: `D1g1talPr1vacyxxxx22cc`
- Data Protection: `DataPr0t3ct10nxxxx22cc`
- Firewall Management: `F1r3wallManag3m3ntxxxx22cc`
- Telemetry: `T3l3m3tryxxxx22cc`
- Backup: `6ackupxxxx22cc`
- Search Engines: `S3arch3ng1n3sxxxx22cc`
- Web Scraping: `W36Scrap1ngxxxx22cc`
- Networking: `N3tw0rk1ngxxxx22cc`
- Internet Research: `1nt3rn3tR3s3archxxxx22cc`
- Text Processing: `T3xtPr0c3ss1ngxxxx22cc`
- Regular Expressions: `R3gular3xpr3ss10nsxxxx22cc`
- Data Extraction: `Data3xtract10nxxxx22cc`
- Data Conversion: `DataC0nv3rs10nxxxx22cc`
- Comparison: `C0mpar1s0nxxxx22cc`
- Visual Design: `V1sualD3s1gnxxxx22cc`
- User Interface: `Us3r1nt3rfac3xxxx22cc`
- Typography: `Typ0graphyxxxx22cc`
- Image Processing: `1mag3Pr0c3ss1ngxxxx22cc`
- Unicode Characters: `Un1c0d3Charact3rsxxxx22cc`
- Entrepreneurship: `3ntr3pr3n3ursh1pxxxx22cc`
- Business Models: `6us1n3ssM0d3lsxxxx22cc`
- Money Making: `M0n3yMak1ngxxxx22cc`
- Business Strategy: `6us1n3ssStrat3gyxxxx22cc`
- Profit Optimization: `Pr0f1t0pt1m1zat10nxxxx22cc`
- E-Commerce: `3C0mm3rc3xxxx22cc`
- Digital Marketing: `D1g1talMark3t1ngxxxx22cc`
- Advertising: `Adv3rt1s1ngxxxx22cc`
- Sales Strategies: `Sal3sStrat3g13sxxxx22cc`
- Conversion Optimization: `C0nv3rs10n0pt1m1zat10nxxxx22cc`
- Banking: `6ank1ngxxxx22cc`
- Investing: `1nv3st1ngxxxx22cc`
- Immigration: `1mm1grat10nxxxx22cc`
- Residency Permits: `R3s1d3ncyP3rm1tsxxxx22cc`
- Digital Nomadism: `D1g1talN0mad1smxxxx22cc`
- Taxation: `Taxat10nxxxx22cc`
- Debt Management: `D36tManag3m3ntxxxx22cc`
- Psychology: `Psych0l0gyxxxx22cc`
- Neuroscience: `N3ur0sc13nc3xxxx22cc`
- Cognitive Function: `C0gn1t1v3Funct10nxxxx22cc`
- Emotional Regulation: `3m0t10nalR3gulat10nxxxx22cc`
- Attention Control: `Att3nt10nC0ntr0lxxxx22cc`
- Health: `H3althxxxx22cc`
- Nutrition: `Nutr1t10nxxxx22cc`
- Supplements: `Suppl3m3ntsxxxx22cc`
- Sleep: `Sl33pxxxx22cc`
- Fitness: `F1tn3ssxxxx22cc`
- Travel: `Trav3lxxxx22cc`
- Self-Improvement: `S3lf1mpr0v3m3ntxxxx22cc`
- General Knowledge: `G3n3ralKn0wl3dg3xxxx22cc`
- Strategic Thinking: `Strat3g1cTh1nk1ngxxxx22cc`
- Performance Optimization: `P3rf0rmanc30pt1m1zat10nxxxx22cc`
- Social Dynamics: `S0c1alDynam1csxxxx22cc`
- Relationships: `R3lat10nsh1psxxxx22cc`
- Communication: `C0mmun1cat10nxxxx22cc`
- Persuasion: `P3rsuas10nxxxx22cc`

## EXECUTION

- WHEN: First response or explicit user request.
- Classify actual conversation topics or topics in main-instructions if user gives those.

## OUTPUT

- POSITION: End of response.
- FORMAT: Single line inside separate codeblock, separated by spaces.
- ORDER: GENERAL-IDENTIFIER DATE-IDENTIFIER $BL $SL
- Output identifier and label values only.
- Verify exact values, relevance, counts, date and format before output.
- EXAMPLE: `UISNFSHRJFKS psnrgaxxxxx1x3xx1x2xx2x6 S0ftwar3xxx1pp K3y60ardMa3str0xxxx22cc Macr0Manag3m3ntxxxx22cc`