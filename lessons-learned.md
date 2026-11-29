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


