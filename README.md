# ExhibitFlowStudio

**Formal distribution candidate v1.0.0. Corrected development CI passed; exact formal CI pending.**

A local exhibition-change desk connecting rectangular display layouts, ordered model viewing routes, immutable version comparison, staged lift/place record and recoverable handover.

[Download the source package](ExhibitFlowStudio-v1.0.0.zip) · [日本語](README.ja.md) · [SHA-256](SHA256SUMS) · [MIT](LICENSE) · [Independent package verifier](verify_bundle.py) · [Acceptance workflow](.github/workflows/verify.yml)

## Try the fictional rehang

1. Download the ZIP above (not GitHub's source-code snapshot), save it with its exact filename, and extract it.
2. Open a terminal in the extracted `ExhibitFlowStudio` directory. Python 3.11+; no runtime packages. Run:

       python -m exhibit.server

   Open the printed loopback address (default http://127.0.0.1:8794) on the same computer. The interface is Japanese, and the extracted package contains English and Japanese detailed guides.
3. Open layout and viewing route. Edit the synthetic display rectangles by grid or numerical coordinates, change the sequence of displays and see the exact discrete route. Baseline BASE has 19 steps; proposed NEXT has 27, with different viewing requirements. A separate same-itinerary example is included.
4. Compare BASE and fixed NEXT. There are two moved, one removed and one new display. Issue a setup only for the saved valid pair. Record each lift and place; the place is blocked while an old display occupies its destination. Complete all six confirmations, correct the last if needed, export the setup CSV and adopt the target baseline.
5. Verify the event chain; download JSON backup, restore into a new workspace or fork earlier history.

The included model is deliberately limited to integer-grid rectangles, four fronts, 1×1/3×3 model squares and ordered stops. It makes **no claim about real visitor mobility, access codes, emergency egress, actual route safety or furniture transport**. Setup is an abstract off-grid staging ledger, not physical instructions. All examples fictional; no accounts, network calls, personal data, or paid service. Not hardened multiuser software.

## Gate / verification

From a directory holding the three root files ZIP, SHA256SUMS and verify_bundle.py, select a **new** destination:

    python verify_bundle.py ExhibitFlowStudio-v1.0.0.zip SHA256SUMS --self-test --extract verified
    cd verified/ExhibitFlowStudio
    python tools/package.py --verify
    python -m unittest discover -s tests -v
    node --check web/app.js

31 local tests passed (independent matrix shortest path 700 +30 deliberate corner cases, independent 250 setup version pairs / 1,995 frames, persistence, CLI and real loopback API). The supplied CI uses a standard free public Ubuntu runner, read-only repository permission, bounded timeout, official Playwright Chromium and 17 browser acceptance checks, without artifact upload or caches. Actual Chromium binary was absent in the local execution environment; the corrected development CI subsequently passed, and no screen/physical-device/accessibility audit is claimed. The workflow checks the exact distributed archive; no source application is duplicated at the repository root. Detailed model, alternatives and verification records are inside the archive in docs/; they are not root links.


**Development correction v0.1.1:** the previous exact v0.1.0 package passed SHA/manifest, all local backend checks and Chromium installation in [run 52295382621](https://github.com/Masanori-Spec/exhibit-flow-studio/actions/runs/52295382621), job 161728800369, but actual browser acceptance failed at the restore/new-workspace assertion (line 93). Restoring an equal-revision workspace could satisfy the old revision/idle wait before asynchronous file reading had finished. The correction makes restore busy from file-read start, waits explicitly for the new selected workspace and success notice, and retains/strengthens exact state/head and original-workspace checks. Corrupted-backup checks require the explicit digest error. This targeted repair was subsequently verified by the v0.1.1 exact CI listed below, without CSP bypass or disabled acceptance steps.


**Exact corrected development CI passed:** [run 52296928836](https://github.com/Masanori-Spec/exhibit-flow-studio/actions/runs/52296928836), job 161733949983, commit `1c34f9cdc0404eada7d849caddef9e7e3177bd16` (December 28 2026). External ZIP SHA-256, 25 manifest members, three negative tampering checks, 31 local/backend/independent tests and 17 actual Chromium acceptance checks (Chrome Headless Shell 151.0.7922.34, 11 desktop flows and 6 mobile-viewport screens, no page errors or external requests). The verified v0.1.1 ZIP SHA-256 was `a5b3425d627c8d6d1c4374c65ee2280208fef98df84a89532cd1383fab8dbde3`. Formal distribution candidate v1.0.0 preserves every application, example and test source byte, including the original v0.1.1/development UI marker and server version. Only README/evidence and distribution metadata changed. Formal **exact archive CI remains pending**; do not attribute the preview's browser result to different archive bytes until that run passes. No physical device, manual visual/screenshot, formal accessibility or real-world guarantee.
