# STATE

- **Current Phase / Slice**: SEO v1.2.2 — Track A 关门上线
- **Status**: `Complete`（Batch A + Batch B–D + REWORK #1 已推送；下一阶段：Track B 外部冷启动分发）
- **Frozen Plan**: `docs/PLAN-seo-v1.2.2.md`（v1.2.0 历史基线：`docs/PLAN-v1.2.0.md`）
- **Release**: https://github.com/HugoRorschach/speech-website/releases/tag/v1.2.0
- **Upstream Baseline**: `c:\Code\speech` `main@d962ce8`
  - `version.json` 3,170 B `3b16058f9651f108b5e89cdf7b56566117a9abd751f6f601fb4ad55acfa4c8ac`
  - `OFFTYPE-Setup-1.2.0.exe` 168,109,015 B `d3c06825e235488bb8ec83b9fe7c7e381234bc0be0dc326d63ce9f6e8640fdda`
- **Blocking / Residual**
  - None.
- **Round Log**
  - 2026-12-02 SEO v1.2.2 Track A 关门上线: DA 裁决 `PASS`，Owner 批准；`c1c027d` + `fe72b6b` 经 `git push origin master` 推送上线。
  - 2026-12-02 SEO v1.2.2 REWORK #1: 按 DA 核查统一回全球中立口径（`Chinese dialects`→`regional dialects`，head JSON-LD + 2 着陆页），并修正 SenseVoice-Small 为“默认模型”而非“bundled”（5 处文案）；仅文案，无 CSS/模板结构改动；本地提交，未推送。
  - 2026-12-02 SEO v1.2.2 Batch B–D (`IMPLEMENT`): 全站 SEO 门面（hugo.toml 默认描述、5 核心页 title/description/lastmod）、head.html（og:type=website、CSS minify+fingerprint、PNG favicon、SoftwareApplication JSON-LD 改用 dict）、Compare 摘要与内链、Contact 退款卡片与措辞清理（DA-1 3 列防折行）、3 个英语着陆页（`landing.html` + `.prose` + 竞品事实留证）+ Footer 第 4 列 Comparisons（DA-2 断点降序）；本地提交，未推送。
  - 2026-12-02 SEO v1.2.2 Batch A (`IMPLEMENT`): 修复 4 个线上 Bug（A1 `footer.copyright` / A4 `privacy_policy.disclaimer` 表作用域归位；A2 License/Notice 页脚 `*.footer.text` 键名；A3 Privacy 架构标题 H4→H3 + CSS 选择器），`hugo --minify --gc` 通过；待 DA 核查后推送。
  - 2026-12-02 SEO v1.2.2 Step 4 (`DA-FROZEN`): 终审 PLAN v1.2.2 (rev 2)，收口 §6 全部待决项并合入 DA-1（Contact 3 卡防邮箱折行）/ DA-2（Footer 断点降序）/ DA-3（核心页 lastmod + H3 校验口径），落盘 `docs/PLAN-seo-v1.2.2.md` 与 `docs/STATE.md`；待 Owner 签署 `IMPLEMENT`。
  - 2026-12-02 SEO v1.2.2 Steps 1–3: GSC 6 个月诊断（2,400 曝光全为 off-type 错词，目标词 0 曝光）→ Claude Code 只读摸底（确诊 4 个 i18n 空键 + Privacy H4 跳级）→ PLAN 初稿 → Claude Web R1–R6 审查收敛为 rev 2。
  - 2026-12-02 v1.2.0 Batch 1–2B: v1.2.0 Release 与纯英新版官网上线完成（`HEAD = 74c040b`）；双端 `version.json` 200 一致。
