# Review report template
Follow ../REPORTING_STANDARD.md. Use Persian headings and consequence-led titles by default.

## خلاصه مدیریتی
Verdict: آماده / نیازمند اصلاح / شواهد ناکافی. State top consequences and scope in plain language. Compact counts P0/P1/P2/P3, no invented score. P0 catastrophic credible outage/data loss/security; P1 significant correctness/security/reliability; P2 bounded material risk or maintainability; P3 localized improvement. Severity depends on impact, likelihood and scope, not confidence or effort.

## یافته‌ها
Group by severity. For each independent finding:
### [ID] — [Persian consequence title]
**اولویت:** Pn · **نوع:** confirmed defect / conditional risk / needs verification / improvement (translate labels) · **اطمینان:** high/medium/low
**شاهد:** exact relative file:line-range and relevant symbol; if line unavailable explicitly say why. Short code excerpt only if useful.
**سناریو و پیامد:** concrete trigger, behavior and user/system consequence; distinguish observed source from inferred runtime.
**اصل مهندسی:** relevant principle, not forced jargon.
**اصلاح پیشنهادی:** minimal verified fix, trade-off if material, effort S/M/L and dependencies.
**معیار پذیرش / تست رگرسیون:** trigger and expected observable result.
Separate independent causes or regression criteria; cross-reference shared causes. Do not double-count. Use compact paragraphs instead of a giant findings table.

## ارزیابی فنی و معماری
Summarize applicable correctness, architecture, each SOLID principle, cohesion/coupling, clean code, error handling, scalability, extensibility, security, performance, testability. Use pass/concern/fail/not assessed/not applicable with evidence; no forced violations. Compare actual architecture and realistic alternative when warranted, with trade-offs and incremental migration. Mention strengths. Static/dynamic inventory when relevant: value | location | current source/owner | keep/change | reason/risk. Avoid repeating findings.

## نقشه اصلاحات
Ordered IDs by impact and dependencies; distinguish required from optional. Explicit acceptance criteria. Stop for approval before edits.

## دامنه و اعتبارسنجی
Scope, baseline, reviewed files, exclusions, actual commands/results and permissions, unexecuted checks, official URLs and dates actually checked, unresolved questions. Distinguish source inspection, inference and runtime verification. After approved fixes report changed files, resolved/deferred IDs, actual tests, behavior changes and residual risks.

## کنترل نهایی نسخه ۱.۴
For Deep reports include a compact coverage map: module/path | full within stated boundary / sampled / not reviewed / inaccessible / not applicable | evidence or limitation. Full means relevant paths traced, not every possible runtime behavior. Add confidence and classification independently; use needs verification for unproven claims and identify the missing evidence. For P0 require a credible catastrophic consequence in the actual context; do not equate a secret literal or missing control with proven exploitation. Include owner, prerequisites, negative regression cases and remaining risks. Group related root causes with subcases where fixes overlap; count unique actionable IDs. For important findings explain why the fix works and what it does not guarantee. State tests not run, dependency/version checks not performed, and backend/deployment assumptions explicitly.

Required: include owner and exact acceptance for each retained ID (or explicit verification needed). Group by severity, preserve independent IDs. For Deep include compact coverage across modules/files, operations/features, behavioral scenarios and domains; identify gaps and limits. Reconcile unique registry IDs and counts with visible output. Avoid hidden-only findings and repeated report text. Severity rubric: P0 credible catastrophic consequence under actual exposure; P1 major impact on critical workflows, data or security; P2 bounded material impact or conditional risk; P3 localized low-impact issue. Consider likelihood, exposure, scope and recoverability; do not use severity to express confidence or implementation effort.

## v1.4 final report checks
Use Persian labels and short paragraphs; include a single metadata line with severity, status, confidence, owner and effort. Put exact paths on separate lines. For every ID include the relevant principle, concrete consequence, compatible remedy, and measurable acceptance or missing verification; no P3 exceptions. Use the risk rubric in risk-and-severity.md; remediation order is not simply severity or effort. Include a compact domain evidence map and explicit gaps for sensitive-data lifecycle, resource ownership/cleanup and performance assumptions where applicable. Distinguish static inference from measurement. Check negative acceptance wording (e.g. no exception, no duplicate effect), counts, registry reconciliation and no duplicated full report.
