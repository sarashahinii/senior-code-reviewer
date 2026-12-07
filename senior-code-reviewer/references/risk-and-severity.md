# Risk, severity and remediation order
Evaluate each independent finding using credible impact, reachable trigger/exposure, affected users/data, recoverability, and deployment/product context. Record prerequisites and mitigating controls. Severity is independent of confidence, effort, and classification. Unknown likelihood or external contract must be explicit; do not use high confidence in code existence as proof of impact.

- P0: credible catastrophic impact in actual context, such as widespread irreversible data loss, severe compromise or critical service outage; justify exposure and magnitude.
- P1: major material impact on a critical workflow, financial integrity, security or availability, with credible scenario; conditional risks can be P1 when prerequisites and impact warrant it.
- P2: bounded material impact, recoverable correctness/security/reliability risk or meaningful maintenance burden.
- P3: localized low-impact defect or improvement. No automatic escalation for missing lint, public config, committed binary or style deviation.

For financial operations distinguish confirmed charge, pending verification, ambiguous response, duplicate launch, duplicate charge and duplicate credit. For security distinguish exposure, exploit prerequisites and demonstrated compromise. For data loss distinguish transient presentation from irreversible loss. Do not infer product requirements solely from conventions.

Order remediation by harm reduction, exposure, dependencies and recovery urgency. Explain any lower-severity prerequisite preceding a higher one; cost/quick wins are secondary, not severity. Do not rank repository hygiene above credible financial loss or security compromise without specific justification. Keep verification-needed work separate from approved implementation; request contract confirmation where needed. Recheck severity and ordering after counterevidence; reconcile counts against retained IDs and explain material trade-offs. No numeric risk scores unless a defined method and inputs exist.
