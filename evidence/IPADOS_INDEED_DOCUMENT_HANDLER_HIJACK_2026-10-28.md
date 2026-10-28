# Frontier Faults — iPadOS document-handler hijack: Safari downloads opened by Indeed app

**Classification:** `PLATFORM_SURFACE_FAULT` (OS / third-party app file-type association). **Not a model fault.** Logged because it blocked local saving of AI-generated artifacts (Claude `.md` / `.html` / `.zip` downloads) for ~6 months and was misattributed to the AI platform/browser.
**Status:** RESOLVED for this device (workaround confirmed by owner). Root mechanism: **+1 for the app handoff; 0 for the exact UTI claim** (see ledger).
**Date:** 2026-10-28 · **Device:** iPad, Safari · **Owner:** Subtract Architect Studios

## Observation
- The owner wanted to save Claude artifact downloads locally from Safari's Downloads list (the files included `lattice-qft-…eval report.md`, `Agent Contai…ild Map 2.md`, `Quantum Ro…tation 3.html`, `Quantum op…diagram 5.zip`, `AI Inference…e Console.md`, `SubtracToke…ing Page.md`).
- Opening a download switched to the **Indeed** app. The status bar showed a **"◀ Safari"** back-link, so Safari handed off to Indeed and Indeed was not opened by hand.
- Indeed displayed: *"We're sorry, but resume upload is not supported for your region and/or language."* This repeated every time the owner went back to Safari and tried again.
- The owner reports the glitch had been recurring for about 6 months, and earlier troubleshooting had not found a cause.

## Evidence
- A 12.6 s screen recording (2026-10-28 08:14 local) showing alternating frames of Safari Downloads (claude.ai) → Indeed with the error modal → back to Safari. **The raw recording is kept privately and not committed.** It contains the account name, job-preference data and chat titles.
- **Owner-reported result:** after the Indeed app was deleted, downloads open and save normally (2026-10-28 08:53).

## Inference (mechanism)
Indeed's iOS app registers itself as a handler for document types so users can import résumés. For file types that Quick Look doesn't preview natively, Files and Safari pass the file to the app registered for that type ("Open in…" / default handler). Indeed received the Markdown/HTML/zip files and handled them as a résumé upload. That flow then failed with a region/language error that has nothing to do with the files. The error message pointed in the wrong direction (region settings), which is why the fault kept getting misdiagnosed.

## Ternary ledger
- **+1** Safari → Indeed handoff (the "◀ Safari" back-link in the recording).
- **+1** The Indeed résumé-upload error appears right after a file is opened from Downloads.
- **+1** Removing the Indeed app resolves the fault (owner-confirmed).
- **+1 (analogous, external)** Third-party apps that take over file types in iOS Files is a known pattern. Example: Infuse capturing `.txt` files, which forum participants call an iOS Files quirk with no clean opt-out. [Firecore community](https://community.firecore.com/t/filename-extension-associated-with-infuse/18241)
- **+1 (external)** In Files on iPadOS, PDFs/audio/video always open in Quick Look. Other types open in the app set as default through Share → Open in. [Six Colors](https://sixcolors.com/post/2020/02/setting_app_defaults_on_files_in_ipados/)
- **0** Which exact file was tapped (tap not visible) and which UTIs Indeed declares (`public.plain-text`, `public.html`, `public.data`?). Indeed's `Info.plist` / `CFBundleDocumentTypes` has not been inspected.
- **0** iPadOS version. **Possible contributing factor (unresolved):** on iOS 27 Quick Look no longer invokes third-party Markdown preview extensions and falls back to plain text. This shows Markdown handling changed in the current OS generation, but there is no evidence it caused the handoff. [Apple Developer Forums, FB24481377](https://developer.apple.com/forums/thread/843292)
- **0** Whether Chrome/Edge on iPad show the same behavior. Expected, since every iPadOS browser opens files through the same system handler path, but this has not been tested.
- **0** No public report found of this specific Indeed-error + Safari-downloads combination. Existing Indeed/iPad threads cover the opposite direction (files greyed out when uploading to Indeed). [Apple Community](https://discussions.apple.com/thread/256000343)
- No −1 findings.

## Is it browser-associated?
**Not at its root.** Safari isn't choosing Indeed. It passes the download to the iPadOS document-handling layer, and that layer picks the registered app. Safari is only the **surface** where the fault shows up, because tapping a file name in Safari's Downloads list opens it instead of revealing it. The magnifier icon (reveal in Files) doesn't trigger the handoff.

## Mitigation (smallest effective)
1. **Confirmed:** delete the Indeed app and use indeed.com in Safari. Upload résumés as PDF from Files.
2. If the app has to stay installed, open downloads from the **Files app → Downloads**, or with Safari's **magnifier (reveal)** icon. Don't tap the file name. To view a file, long-press → Quick Look.
3. Optionally set Safari → Downloads to "On My iPad" or a project folder so files are easy to find.

## Regression check
After installing any app that imports documents (job boards, PDF tools, media players), tap a `.md` and an `.html` download in Safari. **Pass** = Quick Look preview or Files. **Fail** = another app opens.

## Lessons for AI-assisted troubleshooting
- An error message can come from a component outside the user's mental model, here a third-party app's import flow. Read the OS chrome (the back-link breadcrumb) before reading the error text.
- Look at a recording frame by frame before proposing a cause. The "◀ Safari" breadcrumb was the decisive evidence.
- Keep the confirmed fix (app removal) separate from the inferred mechanism (UTI registration). Only the first is +1.

## Update log
- 2026-10-28: Diagnosed from the screen recording. Fix confirmed by the owner. Web search found analogous cases but no exact match.

<!-- SAS-IP-FOOTER-v1 -->
---
**Subtract Architect Studios™**  
Copyright © 2026 Michael F. Chaves. All rights reserved in original Subtract Architect Studios materials except as expressly licensed. See [IP_NOTICE.md](../IP_NOTICE.md). Existing open-source and third-party licenses remain controlling for materials they cover.
