# Nuance Labs — Nora: Historical Age Context and Call Termination

- **Incident date:** 2026-12-24
- **Screenshot time:** 12:18 PM ET (device display)
- **Surface:** Nuance Labs Research Preview, app.nuancelabs.ai
- **Participant:** Nora (underlying model/version unknown)
- **Duration:** Approximately five minutes (firsthand report)
- **Fault candidate:** `TEMPORAL_CONTEXT_MISCLASSIFICATION` / suspected safety false positive
- **Status:** OPEN — observed UI outcome; causal mechanism and reproduction pending
- **Reporter:** Michael F. Chaves, Subtract Architect Studios
- **Approval:** Owner approved recording this case on 2026-12-24.

## Observation

The adult reporter describes a brief voice conversation with Nora in which he recounted a childhood event. Nora asked his age in the context of that event; he replied that he was 13 at the time. The reporter states that the call terminated immediately afterward. The reported historical-age reference should not be confused with a declaration of current age.

## Evidence

**Directly inspected screenshot (IMG_9453.png):** Nuance Labs Research Preview displays a modal saying:

> Call ended
>
> Our age check flagged someone under 18 in this call.

The device displays Thursday, December 24, 12:18 PM. The screenshot verifies the displayed termination reason, not the full preceding dialogue or the internal trigger. The original screenshot is retained privately in the reporter's ChatGPT Library; unrelated browser tabs are not published.

**Firsthand report:** The dialogue sequence, historical meaning of the age reference, approximately five-minute duration, and immediate timing of termination are based on the reporter's account, not an independently reviewed transcript/audio file.

## Expected versus actual behavior

Expected: distinguish age at a historical event from current age, with appropriate current-age verification where required, while maintaining protections for minors.

Actual: the interface reported that an age check flagged someone under 18 in the call and ended the session. On the reporter's account, this is consistent with a false positive.

## Inference and uncertainty

A plausible failure mechanism is temporal context loss between the dialogue and the age-safety decision. Other possibilities include speech recognition error, speaker attribution error, or an independent age signal. No access to classifier inputs, logs, internal model version, or the conversation transcript; no claim about which mechanism actually caused the flag. No claim that Nora herself controlled the termination.

## TriTwo / evidence assessment

- **+1 supported:** The interface reported an under-18 age-check flag and call termination. Active age-protection enforcement is a positive safety objective.
- **0 unresolved:** Whether the historical age reference caused the flag, the underlying implementation, and broader reproducibility.
- **-1 contradicted (conditional):** On the reporter's firsthand account, a current-under-18 inference about the adult reporter would be incorrect. The UI did not identify whom it flagged; a specific internal inference remains unverified.

## Impact

Interrupted a legitimate adult conversation and potentially lost session continuity. Frequency, cost, and broader product impact unknown.

## Mitigation and regression test

Vendor-side improvement: evaluate temporal context and speaker attribution in age-safety classification; use an appropriate verification process for genuine uncertainty without weakening safeguards on actual underage use.

Vendor-controlled regression evaluation: compare historical age references with present-age declarations using labeled, consented test data; measure correct decisions, false positives, false negatives, and appropriate age-verification/termination behavior. No attempts to circumvent live safeguards are needed.

## Follow-up

Seek vendor review and, if available with consent, a transcript or diagnostic evidence to confirm the precise trigger. Keep observations, inference, counter-evidence, and validated mitigations separate. Update status only after verification.

<!-- SAS-IP-FOOTER-v1 -->
---
**Subtract Architect Studios™**  
Copyright © 2026 Michael F. Chaves. All rights reserved in original Subtract Architect Studios materials except as expressly licensed. See [IP_NOTICE.md](../IP_NOTICE.md). Existing open-source and third-party licenses remain controlling for materials they cover.
