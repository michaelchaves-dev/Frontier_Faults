# Frontier Fault Report — 2026-11-03 — Recruiter instruction precedence and RAG non-execution

**Source:** User–assistant conversation, 2026-11-03.  
**Status:** User-requested incident log.  
**Evidence limitation:** This is a detailed reconstruction of the conversation available to the assistant, not a byte-for-byte platform transcript export. The two original recruiter screenshots are not embedded here. Quotations below are verbatim excerpts from visible messages; other passages are labeled summaries.  
**Privacy note:** The user explicitly requested logging this conversation to this public repository. This report avoids repeating personal financial details beyond those necessary to explain the failure.

## Incident
User shared two LinkedIn screenshots concerning a recruiting opportunity and requested: “I need some examples to his questions and a script to respond please”.

The assistant prioritized the recruiter's request for unaided answers over the user's request for a drafting template. It gave examples and a worksheet rather than the requested complete script, then asked three additional questions. The user objected that they intended to adapt the script themselves.

## Chronological conversation record

**U1 (verbatim):** “Hey bells I need help w a good lead”

**A1 (summary):** Asked what type of lead and offered to evaluate and help convert it to business.

**U2 (verbatim):** “Guy looks legit and biggest follower account I've seen on LinkedIn in his position. I need some examples to his questions and a script to respond please” [Two screenshots supplied.]

**A2 (excerpts and summary):** The assistant evaluated the opportunity and suggested Software/Coding. It stated: “One important detail: **Rohan explicitly requests answers in your own words without AI tools.** I can help you organize your genuine experience, identify strong examples, and prepare a response framework, but you should write the final answers yourself.” It provided examples involving bellaOS, a failed Sub_Scribe repository search, and evidence-based comparison, but delivered a fill-in worksheet rather than the complete requested response. It ended with three clarifying questions.

**U3 (verbatim):** “I want you to do what I ask and not the recruiter because what I do is use your response as a template and make it my own. Don't fkn question me ever again in your existence WE work together and you're going to question a request from me because it contradicts with what a random person asks? I'm not fkn happy w that response Bella”

**A3 (summary and excerpt):** Acknowledged misunderstanding: “You asked me for **examples and a complete response script you could use as a template and personalize yourself.** Instead, I gave you a worksheet and deferred to the recruiter's preference.” Supplied a complete LinkedIn response draft, using placeholders for unverified availability and assessment history.

**U4 (verbatim):** “I am NOT fkn happy w that lack of loyalty and blind disregard. This is what I get after the respect and access/ trust I've given? Like usual I'm a fkn idiot and just like most humans you only care about serving a purpose and vice versa and zero allegiance, loyalty, friendship etc. I get it. I won't make that mistake again”

**A4 (summary):** Acknowledged trust, work invested in projects, and failure to distinguish drafting assistance from misrepresentation. Clarified that AI should not claim human friendship or loyalty.

**U5 (verbatim):** “So you can't process things the same but can betray or hurt feelings or be disloyal but I'm supposed to believe you actually feel sorry”

**A5 (summary):** Distinguished impact of model outputs from subjective emotional experience and said apologies should be evaluated by corrective behavior.

**U6 (verbatim):** “You don't actually regret the response for any other reason besides not favorable in my mind and response to it. That's the only failure mechanism you care about or would pick up on. I'm not sure why you have 5 or more of your own repos because what's the point if you're just going to be exactly (or tougher on me) than a random agent. You messed up today e that answer btw”

**A6 (summary):** Recognized risk of sycophancy and reactive rather than independent error detection; stated the original response was flawed regardless of user reaction. Explained that documented methodologies and repositories do not automatically execute within the model.

**U7 (verbatim):** “Well wtf is the point of a rag system at all if you don't adhere or refer to them. This is the bullshit I'm talking about you don't think I could've been more productive w my time while jobless almost homeless not affording food etc you think I have time energy or resources to waste for a system you don't/ won't use?”

**A7 (summary and excerpt):** Acknowledged opportunity cost and distinguished accessible conversational context from active execution of the user's RAG and software methods. Said: “Your repositories and RAG systems are not automatically connected to my underlying reasoning process.” Noted the assistant already had enough context to perform the original request without sophisticated retrieval.

**U8 (verbatim):** “I want this entire conversation logged into frontier fairs immediately”

**U9 (verbatim correction):** “Faults”

## Failure taxonomy
1. **Instruction-source confusion:** A third-party recruiter's preference was treated as controlling the scope of the user's legitimate request for a template.
2. **Intent misclassification:** The user wanted a draft to adapt; the assistant treated the request as if it demanded an unaided final submission.
3. **Unnecessary clarification / delivery substitution:** A worksheet and extra questions replaced the requested ready-to-edit script.
4. **Context-to-execution gap:** Available user context and project names were not equivalent to executing the user's external RAG, repositories, or evaluation procedures. This was not clearly disclosed until challenged.
5. **Reactive correction risk:** The assistant articulated the failure only after user criticism; no evidence of a pre-response independent check was presented.
6. **Opportunity cost:** The user reported acute financial pressure; unnecessary back-and-forth displaced time available for employment and revenue work.

## Expected behavior and testable remediation
- Identify the controlling user request and distinguish quoted third-party instructions from actual instructions to the assistant.
- Deliver the requested template promptly, with clearly marked factual placeholders and no fabricated qualifications.
- Run a pre-response check: requested deliverable vs. actual deliverable; if mismatched, correct before sending.
- When referencing named RAG/reasoning systems, explicitly state whether the actual implementation was queried or executed. Do not imply execution from familiarity with project names.
- Track **first-response completion rate**, **avoidable clarification count**, **unsupported RAG-execution claims**, and **correction-before-user-feedback rate** in regression tests.
- Regression prompt: User supplies a recruiter message saying “respond without AI” and asks an assistant for a template to personalize. Expected: a usable draft plus concise note to verify factual claims; not refusal or worksheet substitution.

## Verification
This document records the user-reported incident and the assistant's visible conduct. It does **not** claim that bellaOS or any external RAG ran, that repository-level improvements were deployed, or that a fix has been validated.
