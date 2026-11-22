# Lessons Learned Register (Global)

This is the skill's single global register - it travels with the skill and applies to every script, tool, and project the skill touches. Project-local copies are no longer used.

> One entry per mistake, appended at the bottom.
> A lesson is only logged once - check existing entries and references/pitfalls.md before appending.

**Status: REGISTER RESET on 2026-08-24.** All 30 accumulated entries were reviewed,
promoted into the skill body (`references/pitfalls.md`, SKILL.md laws, templates),
and then cleared per owner decision - the skill evolves by absorbing its lessons,
not by hoarding them. The archive below records where each family of lessons now lives.

---

## How To Use This Register

1. **Before building:** read this file's tail. If a listed lesson applies to the current task, follow its rule.
2. **Append immediately** when any of these happens:
   - The user corrected your output (naming, structure, a rule you got wrong)
   - A delivered script crashed or failed at runtime (PS 5.1 incompatibility, XAML parse error, auth failure, culture-related date bug)
   - You hit a non-obvious pitfall not already in `references/pitfalls.md`
   - You discovered a new environment constraint (PS version, module availability, policy)
3. **Entry format:**

```markdown
## YYYY-MM-DD | <tool name> | <area>
- **Mistake:** what was done wrong
- **Cause:** why it happened
- **Fix:** what actually solved it
- **Rule:** the reusable rule, imperative
```

4. **Rules:** dedupe against this register and `references/pitfalls.md` before appending; entries are evidence-based (no speculation); one line per field.
5. **Promotion:** when a rule has proven itself twice, propose promoting it into `references/pitfalls.md` (ask the user), then log it in the Promotion Archive below.

---

## Promotion Archive

Everything learned before 2026-08-24 was absorbed into the skill body:

| Lesson family | Now encoded in |
|---|---|
| Test-Path ACL crash, BOM/ANSI reads, WhatIf logging leak, dot-source path crash, initial theme, HelpMessage attribute, array-preserve comma, Set-Theme indexer, bracket wildcard paths, handler closure scope, U+FEFF ghosts, -creplace, Parse-first loader, delivery hash baseline | `references/pitfalls.md` (Pitfalls 11-24 + inline sections) |
| RichTextBox LineBreak, DataGrid enterprise theme, premium HTML report, About dialog conciseness, DockPanel header rows, clipboard headless trap | `references/pitfalls.md` (XAML / Build Verification sections) |
| Canonical rich header + Get-Help trade-off, header spacing, `#Requires` order, banner for all CLI scripts | `references/_header-canonical.md`, HEADER LAW (SKILL.md) |
| English-only / no branding, report-path law | Laws 11 & 12 (SKILL.md) |
| README conditional sections, verbatim Disclaimer, variable header icons, template fidelity, centered hero + signature footer | `references/readme-template.md`, README templates |
| Template Lock (copy scaffold first), Fast Track delivery, Test-Delivery one-shot gate | SKILL.md workflow, `templates/`, `scripts/Test-Delivery.ps1` |
| Tier 3 modular guidance, gapfill-not-vendor rule | `references/file-architecture.md`, `references/advanced-capabilities.md` |
| Doc-drift discipline (Test-Skill + stale-count grep after structural change), SemVer + CHANGELOG, portable self-test paths | README Contributing, `CHANGELOG.md`, `scripts/Test-Skill.ps1` |
| External drift awareness (hash baseline CSV, behavior-vs-contract diff) | Generate `baseline.csv` on demand with the Pitfall 24 command; not committed (machine-specific paths) |
| **Mandatory-Message crash on empty-spacer calls (Pitfall 30)** — `Write-Log -Message ""` and `Add-LogLine -Message ""` must no-op, not crash | Empty-Message Spacer Rule (SKILL.md + `_logging-canonical.md`), Pitfall 30 gate (`scripts/Test-ToolCompliance.ps1`), AllowEmptyString + early-return fix in canonical `scripts/Write-Log.ps1` v1.2.0 + `scripts/Add-LogLine.ps1` v1.2.0 + `templates/intune-remediate.template.ps1` `Write-RemediationLog` |
| **Test-ToolCompliance regex quoting** — single-quoted regex strings prevent PowerShell from expanding `$true`/`$fn`/`$Message` before the regex engine sees them | Pitfall 30 gate uses `'(?ms)^\s*function\s+' + $fn + '\s*\{...'` instead of double-quoted `"...\$true..."` (double-quoted with `$true` becomes `\True` and crashes the regex parser with "Unrecognized escape sequence \T") |
| **`.LASTUPDATE` date drift** — `.LASTUPDATE` field can silently fall out of sync with the most recent `.CHANGELOG` date after each patch | Cross-file sweep + regex normalize; proposed `Test-Skill` invariant (`Script.L` first `.CHANGELOG` line equals `.LASTUPDATE`) — manual for now, automation pending |
| **Comment-based help field silently dropped** — losing the leading `.` on a field keyword like `.LASTUPDATE` (e.g., `$12026-08-20`) makes PowerShell treat the whole line as a comment instead of a help field; `Get-Help` returns nothing for that section with no parse error | Fixed in `scripts/Guard-Action.ps1` v1.1.1; proposed: `Get-Help <script> | Select-String '.LASTUPDATE'` smoke test in `Test-Skill.ps1` to catch future regressions |
| **TEMPLATE LOCK violation after canonical extraction** — when extracting a new helper into `scripts/`, hand-rolled copies in templates can survive the migration and never get retrofitted | `templates/wpf-gui-tool.template.ps1` Guard-Action / Release-Action re-declarations fixed (dot-source `scripts/Guard-Action.ps1`); rule: audit EVERY consumer template in the same PR, not just one |
| **Templates in nested subdirectories** — one-file subdirectories (`templates/html-report/`) add a navigation hop and break the flat-templates convention | `templates/html-report/EnterpriseHtmlReport.ps1` flattened to `templates/EnterpriseHtmlReport.template.ps1`; rule: templates go in `templates/` flat unless ≥3 peer files share the same theme |
| **Prose false-positive on alias regex** — the no-bare-aliases regex scans prose inside `.PARAMETER` / `.DESCRIPTION` blocks and flags English words that happen to be PowerShell aliases (`where`, `select`, `gci`) | `scripts/Send-EmailNotification.ps1` prose reworded "where → when" — no behavioral change; rule: prefer `when`/`pick`/`find` in prose to avoid the regex match |
| **2>&1 misses Write-Host** — capturing child-script output that uses `Write-Host` requires `*>&1`, not `2>&1` | Rule added to Test-ToolCompliance / Test-Delivery / Test-ReadmeFidelity docs: any gate that emits via `Write-Host` for color must be captured with `*>&1`; if `$out.Length -eq 0` after the call, treat as capture-failed not compliant |
| **Half-fix regex leaves residual declaration** — when a regex sweep replaces part of a multi-line parameter signature, the original `Mandatory=$true` may survive next to the new `AllowEmptyString()` | Always use a single anchored regex that consumes the whole block; add a post-sweep grep for the residual pattern; gate as primary check, manual grep as safety net |
| **Empty catch heuristic gap** — the compliance gate's empty-catch detection is per-file threshold-based; a file with 2 empty catches can pass COMPLIANT silently | Pitfall 30-style gate covers only logging helpers; Law 4 (no empty `catch {}`) needs a separate full-library grep `catch\s*\{\s*\}` independent of the compliance gate; never trust the gate alone |
| **`[string]$OutputPath = "."` bypasses PSScriptRoot** — the dot default resolves to the *caller's* cwd, not beside the script; the canonical guard's `if (-not $OutputPath -or $OutputPath -eq ".")` branch correctly redirects both `"."` and `""` to `$scriptDirectory` | Default for any path parameter MUST be `""`; add the canonical `$scriptDirectory` guard from `references/_logging-canonical.md` to `references/script-template.md` and `references/intune-patterns.md`; guard is mandatory for any param ending in `Path`/`Output`/`File`/`Dir`/`Folder` |
| **Here-string `^\)$` regex misses closing paren on continuation line** — `[string]$Foo = "bar")` ends the param block but the line is not `^\)$`; always combine the standalone `)` AND the trailing-`)`-after-default patterns | Use `^\s*(?:\)|\[string\]\$[A-Za-z]+ = ""\))\s*$` for "end of param block" detection; better: `[Parser]::ParseFile` and walk the AST's `ParamBlock` Extent |
| **Commit-after-sweep discipline** — deferring the commit "until everything is clean" leaves a single broken state with hundreds of uncommitted changes and no rollback point | After any multi-pass sweep touching >50 files, commit after EACH pass with a descriptive message: (1) `feat:` initial restructure, (2) `fix:` per compliance fix, (3) `chore:` final verification; atomic commits are the only way to bisect a future regression to the specific fix that introduced it |
| **Mandatory-Message crash on empty-spacer calls (Pitfall 30)** — `Write-Log -Message ""` and `Add-LogLine -Message ""` must no-op, not crash | Empty-Message Spacer Rule (SKILL.md + `_logging-canonical.md`), Pitfall 30 gate (`scripts/Test-ToolCompliance.ps1`), AllowEmptyString + early-return fix in canonical `scripts/Write-Log.ps1` v1.2.0 + `scripts/Add-LogLine.ps1` v1.2.0 + `templates/intune-remediate.template.ps1` `Write-RemediationLog` |
| **Test-ToolCompliance regex quoting** — single-quoted regex strings prevent PowerShell from expanding `$true`/`$fn`/`$Message` before the regex engine sees them | Pitfall 30 gate uses `'(?ms)^\s*function\s+' + $fn + '\s*\{...'` instead of double-quoted `"...\$true..."` (double-quoted with `$true` becomes `\True` and crashes the regex parser with "Unrecognized escape sequence \T") |
| **`.LASTUPDATE` date drift** — `.LASTUPDATE` field can silently fall out of sync with the most recent `.CHANGELOG` date after each patch | Cross-file sweep + regex normalize; proposed `Test-Skill` invariant (`Script.L` first `.CHANGELOG` line equals `.LASTUPDATE`) — manual for now, automation pending |
| **Comment-based help field silently dropped** — losing the leading `.` on a field keyword like `.LASTUPDATE` (e.g., `$12026-08-20`) makes PowerShell treat the whole line as a comment instead of a help field; `Get-Help` returns nothing for that section with no parse error | Fixed in `scripts/Guard-Action.ps1` v1.1.1; proposed: `Get-Help <script> | Select-String '.LASTUPDATE'` smoke test in `Test-Skill.ps1` to catch future regressions |
| **TEMPLATE LOCK violation after canonical extraction** — when extracting a new helper into `scripts/`, hand-rolled copies in templates can survive the migration and never get retrofitted | `templates/wpf-gui-tool.template.ps1` Guard-Action / Release-Action re-declarations fixed (dot-source `scripts/Guard-Action.ps1`); rule: audit EVERY consumer template in the same PR, not just one |
| **Templates in nested subdirectories** — one-file subdirectories (`templates/html-report/`) add a navigation hop and break the flat-templates convention | `templates/html-report/EnterpriseHtmlReport.ps1` flattened to `templates/EnterpriseHtmlReport.template.ps1`; rule: templates go in `templates/` flat unless ≥3 peer files share the same theme |
| **Prose false-positive on alias regex** — the no-bare-aliases regex scans prose inside `.PARAMETER` / `.DESCRIPTION` blocks and flags English words that happen to be PowerShell aliases (`where`, `select`, `gci`) | `scripts/Send-EmailNotification.ps1` prose reworded "where → when" — no behavioral change; rule: prefer `when`/`pick`/`find` in prose to avoid the regex match |

---

## Recent entries (last 20)

Older entries are preserved in `references/lessons-archive.md` and have been promoted into
`references/pitfalls.md`, the SKILL.md laws, and the templates. Append new entries below.

## 2026-09-01 | enterprise-library v2.1 audit | Skill improvement must keep README practical, not just rewrite SKILL.md body

- **Mistake:** Started the skill improvement session by editing the SKILL.md body (added 24 hardcoded rules in a new section) and updating the frontmatter description. But the user-facing `README.md` still had a sparse 4-row "💬 More Example Prompts" table that didn't help a new user get started in 2 minutes. The skill body is for the model; the README is for the human.
- **Cause:** When improving a skill, the natural focus is the SKILL.md (where the model reads). The README.md is a separate file that humans read on GitHub. The user said "حسن جزء 🚀 Quick Start" — they specifically wanted the Quick Start improved, not the SKILL.md. The session's first edits had been to the SKILL.md; the user's follow-up was about the README.
- **Fix:** Rewrote `README.md` to expand: (1) the `🚀 Quick Start` section from 4 generic steps to 6 detailed steps with copy-paste install commands, expected output, and a specific example prompt; (2) added a `💬 Examples & Use Cases` section with 30+ prompts organized by Type (WPF, Intune, CLI, macOS, Documentation, Auditing), 8 quick-copy-paste starter prompts (one per type), and a "Common mistakes that break the skill" table. The Quick Nav hero at the top was updated to point at the new section.
- **Rule:** When the user asks to improve a specific section of a skill (`Quick Start`, `Examples`, `FAQ`, etc.), improve THAT section, not the section you think needs improvement. Read the user's exact request — "حسن جزء 🚀 Quick Start" means "improve the Quick Start section", not "improve the SKILL.md". For multi-file skills (SKILL.md + README.md + templates + scripts + references), the README is the human-facing entry point; the SKILL.md is the model-facing entry point. Both need separate improvement passes. After improving the README, run the skill against a fresh user prompt to verify the section still answers the questions a new user would have.

## 2026-09-01 | enterprise-library v2.1 audit | Skill must produce deliverable-level rich content, not just pass the compliance gate

- **Mistake:** Across the 11 v2.1 README rewrites and the SKILL.md body improvement, the focus was on passing the gates (`Test-ToolCompliance.ps1`, `Test-ReadmeFidelity.ps1`, `[Parser]::ParseFile`). The gates correctly enforce the 12 laws and the template structure, but they do not check the *richness* of the content. A README that says "This tool does X" with no examples, no error scenarios, and no operational notes would pass the gate but be useless to a real operator.
- **Cause:** The gates are binary (PASS/FAIL) by design. They check for presence of fields, sections, and exit codes, but not for the depth of documentation, the number of examples, the level of operational detail, or the explanatory prose. A skill that produces thin-but-compliant deliverables is missing the point of the skill.
- **Fix:** Added Rule #24 to the "Hardcoded Rules" section: "Each script or README must be self-contained and rich in information, not surface-level. Every PowerShell script must include: comprehensive `.DESCRIPTION`, full `.EXAMPLE` blocks showing real usage, complete `.NOTES` documenting exit-code contracts and dependencies, and inline `# why` comments on non-obvious mechanics only. Every README must include the canonical hero with 5+ shields.io badges, the standard section sequence (Overview, Features, Structure, Scripts, Requirements, Deployment, Workflow, Operational Notes, Disclaimer, License, Author), and the signature footer. Shallow deliverables that pass the gate but are missing the rich content are drift, not compliance."
- **Rule:** A skill's gates enforce minimum compliance (no FAIL), but the model's value-add is producing deliverables that are 2-3x richer than the minimum. After passing the gate, ask: "Would a real operator learn everything they need from this README in 5 minutes? Would a future maintainer understand why this script exists from the .DESCRIPTION and .NOTES alone?" If the answer is no, add the missing rich content even though the gate would pass. The skill's "Inline Documentation Standard" is a good proxy for richness.

## 2026-09-01 | enterprise-library v2.1 audit | When the model itself analyzes and writes code, no helper scripts — Rule 23 applied

- **Mistake:** Earlier in the session, the model created Python `*.py` helper scripts to bulk-rewrite 11 README files. Each layer of indirection (PowerShell → Python file → back to PowerShell) introduced lossy pipes through the `bash` tool, especially with emoji bytes. The Python helper rewrote the emoji correctly inside the Python process, but the bash tool's text encoding mangled them when the file was re-read by PowerShell.
- **Cause:** When the model delegates the analysis or code-writing to a helper script (Python, PowerShell helper, or any external tool), every cross-process boundary is a chance for encoding bugs, line-ending mismatches, and stdout/stderr confusion. The original "lessons-learned" entries flagged this class of bug repeatedly.
- **Fix:** For this skill, the rule is: do NOT create external helper scripts. The model itself reads, analyzes, and creates scripts directly. The Edit tool makes surgical file changes; the Read tool does byte-level inspection; the bash tool runs one-off PowerShell commands inline. No intermediate Python files, no PowerShell helper modules. The skill has a dedicated "Hardcoded Rules" section with this as Rule #23.
- **Rule:** For the `powershell-enterprise-admin` skill, never create external helper scripts to drive code analysis or generation. The model itself reads, analyzes, and creates scripts directly. Do not create Python `*.py` helpers to drive PowerShell changes, and do not create PowerShell helpers to drive Python analysis — every layer of indirection introduces lossy pipes through the `bash` tool. Use the `read` tool for byte-level inspection, the `edit` tool for surgical file changes, and the `bash` tool for one-off PowerShell invocations. Keep all analysis and code generation in the conversation context, not in temporary scripts. This rule was applied in this very session — when improving the skill, all edits were made via `Edit` (no intermediate files) and the conversation flow stayed in the model's reasoning.
---

# Batch: 2026-09-01 — enterprise-scripts HTML report fidelity audit (32 scripts)

> User asked in Arabic: "راجع علي كل الاسكربتات ... وتاكد ان تقرير ال html بيخرج بيانات حقيقية مفصلة علي حسب وظيفة الاسكربت" — "Review all scripts in enterprise-scripts and confirm the HTML report outputs real, detailed, script-specific data." Audited 32 HTML-emitting scripts across 9 categories; found 23 PASS / 6 WEAK / 0 FAIL, fixed all 6 WEAK, and uncovered 2 latent bugs affecting ~10 other scripts. Second user request in this turn: "سجل كل الدروس المستفادة من هذه المحادثة بالانجليزي — اكتب انت مباشرة لا تستخدم اسكربتات خارجية" — record all lessons in English, write directly without external helper scripts.

## 2026-09-01 | enterprise-scripts HTML audit | Audit-before-classify: score KPI/body/chart provenance, not just "has a table"

- **Mistake:** First instinct was to grep for `<table>` and assume "has a table = PASS". That flagged all 32 scripts as passing. The user specifically asked for "real, detailed, script-specific data" — a 2-row stub would pass that naive check.
- **Cause:** "Has a table" is structural, not fidelity. Test-ToolCompliance does not gate HTML body content; HTML fidelity is an unmonitored quality dimension.
- **Fix:** Built a 4-metric rubric: (1) KPI tiles bound to real collected data, (2) body built from `$rows | ForEach-Object` dynamically, (3) >=5 rows of script-specific detail, (4) charts derived from same data. PASS=3-4, WEAK=1-2, FAIL=0. Result: 23 PASS / 6 WEAK / 0 FAIL.
- **Rule:** When auditing HTML reports for data fidelity, score KPI provenance, body provenance, row count, and chart provenance. Never grade on "has a table" alone. Encode rubric into a future ExampleFidelityTest.ps1.

## 2026-09-01 | enterprise-scripts HTML audit | HTML body must not depend on `$rows` from a different try block (try-scope leak)

- **Mistake:** Get-TLSConfiguration.ps1 had console `try { $rows = foreach(...) } catch{}` then HTML `try { $rows.Count } catch{}` consuming `$rows`. The console block used a chained `if` inside `[PSCustomObject]@{}` that PS 5.1 failed to tokenize; it fell into catch, `$rows` was never assigned, HTML read `$null` and rendered "0 combinations".
- **Cause:** Two try blocks, different scopes; HTML block read script-scope `$rows` that was never assigned because console try failed before assignment.
- **Fix:** Added defensive re-collection inside HTML block: `if (-not $rows) { $rows = foreach(...) }` and extracted chained `if` into named variables (`$enabledLabel`, `$enabledRaw`) before the hashtable literal. HTML now succeeds even when console block fails.
- **Rule:** When HTML export consumes `$rows` populated by a previous try, re-collect if empty inside the consumer. Never trust cross-try data survival. Use `$rows = if($existing){$existing}else{<fresh query>}`.

## 2026-09-01 | enterprise-scripts HTML audit | `$_` shadowing inside nested ForEach-Object over PSObject.Properties (badge bug)

- **Mistake:** Inside `$rows | ForEach-Object { $_.PSObject.Properties | Where-Object{} | ForEach-Object { if($_.Name -eq 'Enabled'){ $_.Enabled_Raw } } }`, `$_.Enabled_Raw` returned `$null`; every cell rendered `class="badge neutral"` regardless of value.
- **Cause:** PowerShell rebinds `$_` at every pipe boundary. Inner ForEach-Object over PSObject.Properties rebinds `$_` to PSPropertyInfo, breaking outer-row reference.
- **Fix:** Captured outer row at top of outer body: `$rowRef = $_`, then used `$rowRef.Enabled_Raw` inside inner block. TLS 1.2 now correctly renders `<span class="badge success">Yes</span>`.
- **Rule:** Inside any ForEach-Object body containing a nested ForEach-Object/Where-Object/Sort-Object, capture outer `$_` to a named variable (`$rowRef`) at the top, then reference `$rowRef.Property` inside inner blocks.

## 2026-09-01 | enterprise-scripts HTML audit | Do not pass unknown parameters — read param() block before invoking

- **Mistake:** Re-tested Find-LargeFiles.ps1 with `-LimitMB 10` (remembered from a similar tool). Script threw "A positional parameter cannot be found that accepts argument 10" and was misdiagnosed as a parser regression.
- **Cause:** Actual param is `[string[]]$TargetName`, not `-LimitMB`. Caller remembered wrong signature.
- **Fix:** Read `[CmdletBinding()] param()` first, re-ran with `-TargetName "$env:USERPROFILE\Downloads"` — produced 42-row HTML as expected.
- **Rule:** Before invoking any script, read its param() block or Get-Help. Never pass parameters from memory of similar scripts. Parameter errors are caller errors.

## 2026-09-01 | enterprise-scripts HTML audit | Recursive Get-ChildItem over large paths times out — test with small path

- **Mistake:** Tested Find-LargeFiles.ps1 with `-TargetName "$env:SystemDrive\"` and `"$env:TEMP"` (WinGet cache with 50k files); both timed out at 120s in bash tool.
- **Cause:** Get-ChildItem -Recurse enumerates every file; TEMP and drive root are huge.
- **Fix:** Validated with `"$env:USERPROFILE\Downloads"` (small, representative — ISOs, MSIs, installers). Documented that scan time scales with tree size; operators should point at a specific folder.
- **Rule:** Smoke-test recursive filesystem scripts against a small representative path. Never test -Recurse against a drive root in CI. For production, add -Depth or document a sensible default path.

## 2026-09-01 | enterprise-scripts HTML audit | KPI tiles must be domain-specific, not generic OK/Failed counters

- **Mistake:** WEAK scripts had KPIs like `@{value=$ok; label='Targets OK'}` — generic counters identical across 20 scripts, saying nothing about TLS/LAPS/SecureBoot.
- **Cause:** Copied a standard KPI block without rethinking what the operator needs at a glance for that domain.
- **Fix:** Replaced with domain KPIs: Get-TLSConfiguration now shows "Weak Protocols Enabled / Modern Protocols / Default (OS-managed) / Recommended"; Get-LAPSStatus shows "LAPS State / Password Age / Backup Directory"; Get-LocalUsersAndGroups shows "Local Users / Enabled vs Disabled / Local Groups".
- **Rule:** Every HTML report KPI must be domain-specific. If a KPI label could appear identically in 5 unrelated scripts, it is too generic. Counters like "OK/Failed" only fit pass/fail scripts (Test-SecureBoot, STIG).

## 2026-09-01 | enterprise-scripts HTML audit | Carbon Dark is for HTML, Tailwind Slate is for WPF — do not conflate

- **Mistake:** Easy to confuse Carbon (`#0f62fe`, IBM Plex Sans, `#161616`) with Slate (`#3B82F6`, Segoe UI Variable, `#F1F5F9`) since both use similar semantic red/yellow/green and the helper is generically named Export-ProfessionalHtmlReport.
- **Cause:** Helper name has no "Carbon" in it; inline CSS uses hex codes without token names.
- **Fix:** Verified all 32 scripts use Carbon (IBM Plex Sans/Mono, `#161616` background, Carbon tokens). No migration needed in this library. Kept distinction explicit in batch notes.
- **Rule:** HTML output always uses Carbon Dark (templates/EnterpriseHtmlReport.template.ps1). WPF always uses Tailwind Slate (references/xaml-styles.md). Never mix them. Inline Carbon CSS (hex) and Slate XAML (DynamicResource) are not interchangeable.

## 2026-09-01 | enterprise-scripts HTML audit | Classify fully before fixing — sorted FAIL/WEAK/PASS table first

- **Mistake:** Started fixing WEAK scripts immediately without a full classification. User saw individual fixes but no overall landscape.
- **Cause:** No triage pass before fix-start; audit and fixes were interleaved ad-hoc.
- **Fix:** Delegated full audit to task agent first: produced 23 PASS / 6 WEAK / 0 FAIL table with one-sentence issue per WEAK. Then fixed in order from most-generic to most-specific. User could review and re-prioritize before any code changed.
- **Rule:** When auditing a library, do a full classification pass before any fix. Output a sorted `| # | Path | Verdict | Issue |` table (FAIL -> WEAK -> PASS). Fixes then proceed progressively with predictable scope.

## 2026-09-01 | enterprise-scripts HTML audit | task agent for bulk audit (N>3), read+edit for single-file deep fixes

- **Mistake:** First instinct was to read 32 scripts one-by-one with read tool (16+ calls, 450-550 lines each) then manually cross-reference.
- **Cause:** read is for one-file depth; audit of 32 files needs parallelization and a single coherent output.
- **Fix:** Delegated audit to task agent with precise spec (read HTML export block, classify PASS/WEAK/FAIL, output one row per script, sort by severity). Got full table in one call, then drove fixes one-by-one with read+edit. Total: 1 audit + 6 read + 6 edit = 13 calls vs 32+ reads.
- **Rule:** For bulk-read-and-classify (N>3), use task agent with precise output spec. For single-file deep work, use read+edit directly. Boundary: N>3 -> batch audit; N<=3 -> inline.

## 2026-09-01 | enterprise-scripts HTML audit | HtmlEncode every dynamic cell value destined for HTML

- **Mistake:** ~80% of cells used `[System.Net.WebUtility]::HtmlEncode($value)` but ~20% interpolated directly (`<td>$value</td>`). Unsafe for `&`, `<`, `>`, `"`, `'` in computer names, cert subjects, registry paths, SIDs.
- **Cause:** Inconsistency across scripts authored at different times; "this is a number so it is safe" assumption.
- **Fix:** Standardized on HtmlEncode for every dynamic cell in 6 rewritten scripts. PATH column now wraps in `<code>HtmlEncode(path)</code>` for safety + styling.
- **Rule:** Every dynamic value rendered into HTML must go through `[System.Net.WebUtility]::HtmlEncode` — no exceptions. Wrap paths/identifiers/SIDs/GUIDs in `<code>` after encoding. Same for `<h2>` text containing data.

## 2026-09-01 | enterprise-scripts HTML audit | Pre-existing console bugs out of scope unless HTML depends on them

- **Mistake:** Noticed Test-SecureBoot and Get-TLSConfiguration had pre-existing console warnings "The term if is not recognized" from chained `if` inside `[PSCustomObject]@{}` inside foreach inside try. Tempted to fix console block too.
- **Cause:** Same chained-if-inside-hashtable pattern that failed in HTML block; HTML fix extracted variables but console block was already broken before this session.
- **Fix:** Left console block alone — pre-existing tech debt, out of scope for HTML fidelity audit. Added defensive re-collection in HTML block so HTML succeeds regardless. Console warning remains as WARNING log; script still returns 0.
- **Rule:** When auditing for one concern (HTML fidelity), fix only that concern. Log additional bugs as separate follow-ups. Exception: if pre-existing bug makes the fix impossible (HTML depends on its variable), either fix upstream or add defensive re-collection.

## 2026-09-01 | enterprise-scripts HTML audit | Verify fixes by re-running each script and counting HTML rows/cells/badges

- **Mistake:** First verification only checked `[Parser]::ParseFile` (0 errors) — necessary but not sufficient. Parse success does not prove HTML renders correctly or contains real data.
- **Cause:** Parser gate catches syntax errors but not logic errors (empty table, wrong badges, missing sections).
- **Fix:** After each fix, re-ran the script and counted HTML metrics: `([regex]::Matches($html,'<tr>')).Count`, `<td>`, `<h2>`, `class="badge"`. Compared before/after: e.g., Find-LargeFiles 2 cols/15 rows -> 5 cols/42 rows/161 cells, Get-TLSConfiguration 8 rows/3 badges -> 21 rows/27 badges, Get-LocalUsersAndGroups 2 cols -> 6 cols + Groups + Administrators (39 rows/159 cells).
- **Rule:** After fixing HTML fidelity, verify with three gates: (1) Parser 0 errors, (2) script runs and produces HTML file, (3) HTML metrics show expected row/cell/badge counts. Parser alone is not proof of data fidelity.

## 2026-09-13 | Intune-Proactive-Remediations audit | `Get-ItemPropertyValue` on a missing registry value throws terminating `PSArgumentException` even with `-ErrorAction SilentlyContinue`

- **Mistake:** `repair-Repair-KB5124008SecureChannel.ps1` crashed (exit 2, `Status: Error`) before writing any fix, and `detect-Enable-MultiSession.ps1` would have crashed on devices where `fSingleSessionPerUser` is absent (the default compliant state) — both relying on `Get-ItemPropertyValue ... -ErrorAction SilentlyContinue` to return `$null` when the value is absent. Also visible in the sibling `Repair-KB5124008SecureChannel` detection's isolation DEBUG read path on a patched device.
- **Cause:** `Get-ItemPropertyValue` throws a **terminating** `PSArgumentException` (full ID: `Microsoft.PowerShell.Commands.GetItemPropertyValueCommand.PropertyDoesNotExistException`) when the named value is absent from the key. `-ErrorAction SilentlyContinue` cannot suppress terminating errors; the exception propagates past `catch [ItemNotFoundException]` to the generic catch or MAIN catch, producing exit 2. In contrast, `Get-ItemProperty` returns the `PSCustomObject`/`RegistryKey` and the missing property simply resolves to `$null` via normal member access — no terminating error.
- **Fix:** Replaced every runtime `Get-ItemPropertyValue -LiteralPath $p -Name $n -ErrorAction ...` read with the null-safe two-step: `(Get-ItemProperty -LiteralPath $p -ErrorAction Stop|SilentlyContinue).$n`. Files corrected: `detect-Enable-MultiSession.ps1` (CHECK 1 + CHECK 2), `remediate-Enable-MultiSession.ps1` (Test-FixApplied + two MAIN current reads), `detect-Repair-KB5124008SecureChannel.ps1` (isolation DEBUG read), `remediate-Repair-KB5124008SecureChannel.ps1` (Test-FixApplied + MAIN current read). Verified: `Repair-KB5124008SecureChannel` remediation now runs the full pre→fix→verify→JSON pipeline instead of crashing (exit 1 with honest "Administrator rights required" per-target warnings in the non-elevated test shell — correct behavior).
- **Rule:** Never use `Get-ItemPropertyValue` in scripts that must tolerate absent registry values (Intune remediations, idempotent tools). Use `(Get-ItemProperty -LiteralPath $path -ErrorAction Stop|SilentlyContinue).$name` — member access on a missing property returns `$null` silently with no terminating error. If the *path itself* is absent, guard with `Test-Path` first or use `-ErrorAction SilentlyContinue` (which *does* suppress non-terminating path-not-found errors). Update `references/pitfalls.md` if the `Get-ItemPropertyValue` command is added to the forbidden pattern list.

## 2026-09-16 | log-folder exclusivity | IntuneLogs reserved for Type 2 only
- **Mistake:** Skill documented three log paths but never stated exclusivity as an enforceable rule, so non-Intune scripts could reference IntuneLogs without failing any gate.
- **Cause:** Canonical table listed paths per type with no FAIL condition for cross-type use; Test-ToolCompliance only checked Intune pairs positively.
- **Fix:** Added exclusivity note to SKILL.md canonical table and references/_logging-canonical.md, plus Test-ToolCompliance.ps1 v1.5.0 gate that FAILs any non-pair script referencing IntuneLogs (canonical Write-Log.ps1 exempt).
- **Rule:** IntuneLogs is Type 2 Intune ONLY; Type 1 GUI uses %LOCALAPPDATA% and Type 3 general CLI uses C:\ProgramData - enforce with a negative gate, not prose alone.

## 2026-09-16 | skill slim refactor | Shrink SKILL.md by moving section bodies to references, fix BOM FAILs
- **Mistake:** SKILL.md grew to 870 lines / 68KB with full section bodies (HTML tokens, progress pattern, dual-export, checklist) duplicating references/ files; Test-Skill reported 2 FAILs (AST + Get-Help on Test-ToolCompliance.ps1) from a BOM-less file holding one non-ASCII char.
- **Cause:** Sections were copied into SKILL.md for locality instead of referenced; the gate script was saved UTF-8 without BOM so PS 5.1 ANSI-fallback misdecoded one multi-byte char into a string terminator.
- **Fix:** Moved bodies to references/html-reports.md (new), references/cli-progress.md (new), references/verification.md (new), references/file-architecture.md (Output Placement); SKILL.md keeps headers + tables + pointers (584 lines / 51KB). Rewrote Test-ToolCompliance.ps1 UTF-8 with BOM (11 5.1 errors to 0). Test-Skill now 122/122.
- **Rule:** SKILL.md owns routing, laws, tables, and pointers only; full patterns live in references/ - and any .ps1 edit must end UTF-8 with BOM when non-ASCII is present.

## 2026-09-22 | Intune Custom Compliance discovery | Write-Host stdout pollution (Error 65009)
- **Mistake:** Three Custom Compliance discovery scripts (TrendMicro-Agent-Compliance, Get-AppPresenceCompliance, Get-AppVersionCompliance) used canonical Write-Log/Write-Banner with Write-Host plus Finish-Script after Write-Output, and catch wrote plain-text errors with exit 2. Fleet showed intermittent 65009 Invalid json for the discovered setting.
- **Cause:** IME captures Write-Host (Information stream) into stdout, so host logging + post-JSON messages + plain-text catch corrupt the single-line JSON payload. Skill intune-patterns.md said log with Write-Log instead of console, but canonical Write-Log itself writes to host, and allowed exit 2 on crash.
- **Fix:** File-only logging override for discovery type (deleted Write-Host branches, silent Initialize-Log catch), exactly one Write-Output JSON line then exit 0, catch emits fallback JSON (false/0.0.0.0) + exit 0. Verified each script with *>&1: LINES=1, ConvertFrom-Json OK, exit 0. Bitlocker script already matched this pattern and needed no change.
- **Rule:** Discovery scripts MUST be file-log-only with zero host output, one Write-Output, and JSON-emitting catch with exit 0 always; verify with *>&1 never 2>&1.

## 2026-09-22 | Intune-Custom-Compliance full review | Registry-only detection gap + doc drift
- **Mistake:** Three doc/code drifts survived prior fix passes: TrendMicro .LASTUPDATE 2026-09-07 vs CHANGELOG 2.1.1 (2026-09-22), two README Overview lines still naming Get-AppPresence/VersionCompliance.json instead of actual App-Presence/Version-Compliance.json, and both app scripts detected Chrome via ARP registry only so Chrome 153 with chrome.exe present but no uninstall entry reported false/0.0.0.0.
- **Cause:** LASTUPDATE and Overview prose are edited on different passes than CHANGELOG/structure fixes so they drift silently; registry-only detection assumed every installer writes an ARP entry, which Google Updater-based Chrome installs violate (verified: exe present, zero entries in all 4 uninstall hives).
- **Fix:** Normalized LASTUPDATE to CHANGELOG head date, fixed both Overview filename refs, added $AppFileMarkers fallback (registry wins, else marker exe counts as installed + file product version in version mode) to both app scripts v2.1.0; verified all 4 scripts LINES=1 JSON_OK=1 EXIT=0 plus parser/Get-Help/alias/empty-catch gates.
- **Rule:** Custom Compliance reviews MUST assert five cross-file invariants every pass: LASTUPDATE equals CHANGELOG head date, README filenames equal disk filenames, README badges equal script VERSION, rule SettingName equals emitted JSON key, and detection covers no-ARP installs via file-marker fallback, not registry alone.

## 2026-11-22 | skill review | Encoding law contradicted itself in frontmatter
- **Mistake:** The 2026-09-16 lesson required UTF-8 with BOM for `.ps1` with non-ASCII, while SKILL.md's description and Hardcoded Rule 1 mandated `UTF8Encoding($false)` (no BOM) as a universal rule; 20 of 26 `.ps1` files had non-ASCII bytes and no BOM.
- **Cause:** The BOM fix was recorded in the lessons register but never propagated into the canonical rules or the gate, so the agent kept receiving the opposite instruction on every load.
- **Fix:** Added a File Encoding Law table to SKILL.md (`.ps1` BOM, markdown/JSON/sh no BOM), shortened the frontmatter to triggers only, re-saved all `.ps1` with BOM, and added `Test-Skill.ps1` check scanning only `scripts/` and `templates/` (installed skills may share their folder with unrelated projects).
- **Rule:** A lesson is not learned until it is encoded in the canonical rule AND enforced by a gate; cross-check the lessons register against SKILL.md on every structural review.

## 2026-11-22 | skill review | Prose-only gates and hidden template hardlinks
- **Mistake:** Hardcoded Rule 29 declared four v2 routing FAIL conditions that `Test-ToolCompliance.ps1` never implemented; `Test-Delivery.ps1` accepted exit 1/2 as a smoke-test PASS; gate aliases scanned prose and missed `?`/`%`; `readme-intune`/`readme-basic` were silent hardlinks used only to satisfy the fidelity gate's derived filename.
- **Cause:** Gates were extended by adding prose to SKILL.md without adding matching checks, and the hardlink trick was recorded only in the lessons archive, not in the canonical docs.
- **Fix:** Implemented the routing gates with an INFO route line; smoke test now requires exit 0 with a 60s timeout and no dot-source; alias check scans code only; explicit variant-to-template map replaced the hardlinks; all four violations verified to FAIL with fixtures.
- **Rule:** Every rule phrased as "FAILS compliance" must have a named check in the gate; verify new checks with negative fixtures, not just a green self-test.

## 2026-11-22 | Public library audit | Help openers, credentials, filenames, and repo hygiene
- **Mistake:** A library-wide review treated `.TITLE` before `.SYNOPSIS` as a defect and reordered help blocks in ~80 scripts. Re-checking with `Get-Help` showed only the scripts whose headers contained no custom metadata fields were fixed; the rest still showed syntax only. Separately, four GUI scripts opened help with `<#!` instead of `<#`.
- **Cause:** The skill already documents that the canonical rich header intentionally disables `Get-Help` when unrecognized dotted keywords are present. The audit did not read that trade-off section before acting.
- **Fix:** Changed `<#!` to `<#` in the four GUI scripts and verified non-empty Synopsis. Left the canonical field order and compliance gate unchanged. Added Hardcoded Rules 30 and 31 to record the distinction between a real defect (`<#!`) and an accepted trade-off (custom metadata vs inline help).
- **Rule:** A trailing `!` after `<#` is a real bug; custom metadata fields disabling `Get-Help` is an accepted trade-off. Reordering `.TITLE` does not fix it. Converting dotted metadata fields to plain text inside `.NOTES` does fix `Get-Help` but fails `Test-ToolCompliance` with seven missing-header FAILs; a later audit attempt was reverted. Gate compliance wins. Verify with both `Get-Help -Name <path>` and `Test-ToolCompliance.ps1`.

## 2026-11-22 | Public library audit | Credential-shaped defaults tracked in source
- **Mistake:** Five `M365-Auth-Modules` modules shipped `$script:DefaultClientId` and `$script:DefaultClientSecret` with realistic-looking literal values while the README claimed no credentials are embedded in scripts.
- **Cause:** Placeholder values were written as plausible secrets and never reconciled with the documentation claim.
- **Fix:** Replaced the literals with `$null` and comments pointing to parameters and environment variables. Kept interactive fallback behavior intact.
- **Rule:** Ship `$null` defaults for secrets and app IDs. Resolve from parameters or `$env:*_CLIENT_SECRET` and fail clearly. Never write realistic-looking secret placeholders into source.

## 2026-11-22 | Public library audit | Private keys, logs, and identity samples committed
- **Mistake:** A public repo tracked a private-key PFX, three runtime compilation logs containing a personal home path, guest CSV exports with real UPNs, and generated event JSON with a personal email and hostname.
- **Cause:** No `.gitignore` and no review gate for generated artifacts or sample data.
- **Fix:** Removed the PFX, logs, and real sample exports; replaced the CSVs with fictional data; redacted the archived event JSON and hostname; added `.gitignore` to repos that lacked it.
- **Rule:** Never commit `*.pfx`, `*.snk`, logs, generated archives, or sample exports containing real identities. Rotate any key that was ever published. Cleaning current files does not remove values from git history.

## 2026-11-22 | Public library audit | Duplicate names and build artifacts
- **Mistake:** 31 script names appeared in multiple public repos with different implementations. The skill hub also shipped vendored ZIP dumps with double-nested `*-main/*-main` folders, compiled executables, and a stale byte-identical self-copy.
- **Cause:** Tools were copied between repos and never reconciled; vendored downloads were committed instead of linked upstream.
- **Fix:** Wrote `PUBLIC-REPOS-IMPROVEMENT-PLAN.md` with a canonical-per-family plan, rename matrix, and removal list. Started Phase 0 and Phase 1 fixes.
- **Rule:** Search sibling repos before adding a script name. Link upstream projects instead of vendoring ZIP dumps. Remove nested copies and generated build output from published repos.

## 2026-11-22 | Public library audit | Repo and filename hygiene
- **Mistake:** Public repos contained filenames with spaces, `(1)` download suffixes, embedded version tokens, case-only mismatches (`Csv`/`CSV`, `Bitlocker`/`BitLocker`), and README links to missing LICENSE files.
- **Cause:** Names were never checked against a convention; LICENSE files were assumed rather than verified.
- **Fix:** Added the missing MIT LICENSE files and `.gitignore` files. Documented the rename matrix and two-step case-rename rule in the improvement plan and Hardcoded Rules 34 and 36.
- **Rule:** Filename = Verb-Noun, no spaces, no version tokens. Keep conventional names such as `autounattend.xml`. Every README link to LICENSE must resolve.
