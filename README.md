# ExhibitFlowStudio

**Development preview v0.1.1. Real Chromium acceptance pending for this exact package.**

A local exhibition-change desk connecting rectangular display layouts, ordered model viewing routes, immutable version comparison, staged lift/place record and recoverable handover.

[Download the source package](ExhibitFlowStudio-v0.1.1.zip) · [日本語](README.ja.md) · [SHA-256](SHA256SUMS) · [MIT](LICENSE) · [Independent package verifier](verify_bundle.py) · [Acceptance workflow](.github/workflows/verify.yml)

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

    python verify_bundle.py ExhibitFlowStudio-v0.1.1.zip SHA256SUMS --self-test --extract verified
    cd verified/ExhibitFlowStudio
    python tools/package.py --verify
    python -m unittest discover -s tests -v
    node --check web/app.js

31 local tests passed (independent matrix shortest path 700 +30 deliberate corner cases, independent 250 setup version pairs / 1,995 frames, persistence, CLI and real loopback API). The supplied CI uses a standard free public Ubuntu runner, read-only repository permission, bounded timeout, official Playwright Chromium and 17 browser acceptance checks, without artifact upload or caches. Actual Chromium binary was absent in the local execution environment; real browser acceptance remains pending, and no screen/physical-device/accessibility audit is claimed. The workflow checks the exact distributed archive; no source application is duplicated at the repository root. Detailed model, alternatives and verification records are inside the archive in docs/; they are not root links.


**Development correction v0.1.1:** the previous exact v0.1.0 package passed SHA/manifest, all local backend checks and Chromium installation in [run 52295382621](https://github.com/Masanori-Spec/exhibit-flow-studio/actions/runs/52295382621), job 161728800369, but actual browser acceptance failed at the restore/new-workspace assertion (line 93). Restoring an equal-revision workspace could satisfy the old revision/idle wait before asynchronous file reading had finished. The correction makes restore busy from file-read start, waits explicitly for the new selected workspace and success notice, and retains/strengthens exact state/head and original-workspace checks. Corrupted-backup checks require the explicit digest error. This is a diagnosed race and targeted repair, not a verified success yet. Exact v0.1.1 real browser CI is pending; no CSP bypass or disabled acceptance steps.
