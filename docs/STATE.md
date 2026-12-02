# STATE

- **Current Phase / Slice**: Batch 1 — Compliance Cleanup & v1.2.0 Release
- **Status**: DA-FROZEN (awaiting Owner `IMPLEMENT` authorization for Batch 1)
- **Frozen Plan**: `docs/PLAN-v1.2.0.md`
- **Upstream Baseline**: `c:\Code\speech` `main@d962ce8`
  - `version.json` 3,170 B `3b16058f9651f108b5e89cdf7b56566117a9abd751f6f601fb4ad55acfa4c8ac`
  - `LICENSE.txt` 3,705 B `c01e445683e88ea93d1a4774c8894be882fd6930e72c8970b4a881ceab9c4a29`
  - `NOTICE.txt` 14,357 B `18021e6d45c325acb576b1860284f17a518106fb753e5f89468239659389c7f3`
  - `OFFTYPE-Setup-1.2.0.exe` 168,109,015 B `d3c06825e235488bb8ec83b9fe7c7e381234bc0be0dc326d63ce9f6e8640fdda`
- **Blocking / Residual**
  - MAY-BLOCK: `HugoRorschach.github.io/speech-website/version.json` 404; Batch 1 must enable Pages workflow.
  - MUST-NOT-BLOCK: installer `MyAppURL = https://offtype.ai`; defer to a later product build.
- **Round Log**
  - 2026-12-02 Step 1 REVIEW: facts captured.
  - 2026-12-02 Step 2 PLAN: draft + revisions.
  - 2026-12-02 Step 3 Convergence: decisions frozen.
  - 2026-12-02 Step 4 Freeze-to-Disk: this file + `docs/PLAN-v1.2.0.md`.
