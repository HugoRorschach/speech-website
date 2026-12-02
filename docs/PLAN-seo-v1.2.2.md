# OFFTYPE 站内 SEO + 高意图着陆页 + 现网 Bug 修复 — DA-FROZEN PLAN (v1.2.2)

> **状态**：`DA-FROZEN` · 待 Owner 明确拍板授权 `IMPLEMENT`
> **权威基线**：`master@74c040b`（纯英文海外静态站，无主题 Hugo、零外部 CDN、零云依赖）
> 本文为单一冻结权威文档，整合 Claude Web 审查（R1–R6）与 DA 终审修正（DA-1–DA-3），取代此前所有 Step 2/3 草案。

---

## 0. Context

- **GSC 6 个月实测数据**：约 2,400 次曝光、29 次点击（CTR 1.2%），95%+ 来自 `"off-type"` 同名/错拼词噪音；目标语音输入与竞品替代词（`offline voice typing windows`、`wispr flow alternative`、`typeless alternative` 等）曝光为 **0**。
- **现网实锤缺陷**：4 个 i18n 渲染为空的线上 Bug（Footer 版权、License/Notice 页脚互链、Privacy Policy disclaimer）、Privacy 页 H2→H4 跳级、Contact 页残留退款文案，以及站内 `<title>`/`<meta description>`、JSON-LD、Favicon、CSS 缓存、内链与高意图着陆页缺口。
- **执行策略**：拆 **Batch A（4 个线上 Bug，单独提交/上线）** 与 **Batch B–D（SEO 门面 + Contact 清理 + 3 个高意图着陆页，单独提交/上线）**，降低回滚半径。

---

## 1. DA 终审裁决汇总（已收口原 §6 全部待决项 + DA 修正）

| # | 议题 | DA 终审裁决 | 依据 |
|---|---|---|---|
| **D1（§6.1）** | 着陆页数量 | **3 页全上**：`/offline-voice-typing-windows/`、`/wispr-flow-alternative/`、`/typeless-alternative/` | 共用 1 套 `landing.html` + `.prose` 边际成本极低；Wispr Flow 痛点搜索量最高，Typeless 呼应首页 `#compare`；先落盘 `docs/competitor-facts-2026-12.md` 保事实准确。 |
| **D2（§6.2）** | Contact 退款卡片 | **方案 A（彻底删除退款卡片与退款措辞）** | 与已冻结 `PLAN-v1.2.0.md` D7 及现网全免费一致；`LICENSE.txt` 无退款条款；删卡片不影响后台 `refund@offtype.app` 收信。 |
| **D3（§6.3）** | 首页 `VideoObject` JSON-LD | **本轮不加** | 非核心矛盾，避免引入额外维护字段与富结果误报风险。 |
| **D4（§6.4）** | 全站 `og:type` | **全站统一 `website`** | `head.html:16` 直接静态输出，不引入 `.Params.og_type` 与 `keywords` 死字段。 |
| **D5（§6.5）** | Footer 入口 & `enableGitInfo` | **Footer 新增第 4 列 `Comparisons`**；**不启用 `enableGitInfo`** | 避免 Cloudflare Pages 浅克隆导致 `:git` 覆盖 front matter `lastmod`；改在 5 个更新核心页 + 3 个新着陆页显式写 `lastmod`。 |
| **DA-1** | Contact 3 列桌面排版防折行 | **必须同步收紧 `.contact-card` 水平 padding 为 `var(--space-3)` 且 `.contact-card-email` 调为 `14px`** | 实测 `contact.html` 位于 `container-narrow`（760px，内宽 ~712px），若保留 `padding: var(--space-3) var(--space-4)` + `16px` monospace，19 字符邮箱 `support@offtype.app`（~183px）会超出 157px 内宽导致桌面端断词折行。 |
| **DA-2** | Footer 响应式媒体查询顺序 | **`@media (max-width: 900px)` 必须放在 `main.css:1189`（`@media (max-width: 700px)`）之前** | 保持 `900px → 700px → 480px` 清晰降序层叠，避免后置规则错序覆盖。 |
| **DA-3** | Sitemap `<lastmod>` 覆盖与验收口径 | **B2 修改的 5 个核心页与 3 个新着陆页均写 `lastmod: "2026-12-02"`**；Privacy 验收同时写明裸 `<h3>`=4、全 `<h3`=7（含 `verify-card` 3 步）、`<h4>`=0 | 零额外风险让 8 个主要入口页在 `sitemap.xml` 全部带 `<lastmod>`；消除验收正则歧义。 |

---

## 2. 硬约束与非目标

### 禁止触碰
- `static/version.json`
- `.github/workflows/pages.yml`
- `static/_redirects`
- `static/robots.txt`
- `layouts/partials/nav.html` 主导航项（不新增顶部导航）
- Goldmark `unsafe = true`
- 任何外部 CDN、分析脚本、第三方字体/图片服务、中国大陆接口

### 非目标
- 不新增 `FAQPage` JSON-LD（Google 已于 2026-05 全面下线 FAQ 富媒体摘要）。
- 不虚构竞品功能、价格、性能数据；所有竞品事实须源自公开页面并落盘 `docs/competitor-facts-2026-12.md`。
- 不发明字节级微观自虐约束；不修改产品功能、下载 URL、版本号、模型 manifest。
- 不修改 `content/en/privacy-policy.md`、`license.md`、`notice.md` 的 front matter。

---

## 3. Part A — 4 个线上真 Bug 修复（Batch A，单独提交/上线）

- **A1 `footer.copyright` 表作用域错位**：将 `i18n/en.toml:56` 的 `copyright = ...` 移到 `[footer]`（第 38 行）之后、`[footer.column]`（第 39 行）之前；删除原第 56 行；`footer.html` 不改。
- **A2 `license.footer` / `notice.footer` 键名不匹配**：
  - `layouts/_default/license.html:33`：`i18n "license.footer"` → `i18n "license.footer.text"`（保留 `| markdownify`）。
  - `layouts/_default/notice.html:25`：`i18n "notice.footer"` → `i18n "notice.footer.text"`（保留 `| markdownify`）。
- **A3 Privacy 页 H2 → H4 标题跳级**：
  - `layouts/_default/privacy.html:37, 44, 51, 58`：`<h4>` → `<h3>`。
  - `assets/css/main.css:848`：`.arch-content h4` → `.arch-content h3`。
- **A4 `privacy_policy.disclaimer` 表作用域错位**：将 `i18n/en.toml:383` 的 `disclaimer = ...` 移到 `[privacy_policy]`（第 329 行）之后、`[privacy_policy.hero]`（第 330 行）之前；删除原第 383 行；`privacy-policy.html` 不改。

---

## 4. Part B — 全站 SEO 门面、JSON-LD、Favicon、缓存与内链（Batch B–D）

### B1. `hugo.toml`
- `[params]` 新增默认描述兜底：`description = "Offline voice input and AI dictation for Windows. Speech recognition, translation, and text polishing run entirely on your device."`
- **不启用** `enableGitInfo`。

### B2. 核心页面 `<title>`、`<meta description>` 与 `lastmod`
子页 `<title>` 渲染为 `title + " — OFFTYPE"`（`head.html:2`）；以下 5 页同步新增 `lastmod: "2026-12-02"`（执行轮以实际日期为准）：

| 文件 | `title` | `description` |
|---|---|---|
| `content/en/_index.md` | `OFFTYPE — Offline Voice Input & AI Dictation for Windows` | `Offline voice input and AI dictation for Windows. Speech recognition, translation, and text polishing run entirely on your device. No cloud, no account.` |
| `content/en/download.md` | `Download Free Offline Voice Input for Windows` | `Download OFFTYPE for Windows 10 and 11. Free, no account. Models download on demand; speech recognition and translation run fully offline.` |
| `content/en/privacy.md` | `Private Offline Voice Input: Zero Network Requests` | `Verify OFFTYPE's zero-network claim yourself: disconnect Wi-Fi, keep dictating, translating, and polishing on-device. No cloud, no tracking.` |
| `content/en/docs.md` | `User Guide: Setup, Hotkeys, Models & Troubleshooting` | `OFFTYPE user guide: install on Windows, use Push-to-Talk and VAD, translate and polish text, manage offline models, and fix common issues quickly.` |
| `content/en/contact.md` | `Contact: Support, Privacy, Press & Partnerships` | `Reach the OFFTYPE team by email for product support, privacy questions, press, partnerships, or general questions. We reply within two business days.` |

### B3. `layouts/partials/head.html`
1. **`og:type`（第 16 行）**：直接固定输出 `<meta property="og:type" content="website">`。
2. **首页 `SoftwareApplication` JSON-LD（第 41–64 行）**：
   - 改用 Hugo `dict | jsonify` 生成；不添加 `FAQPage`、`VideoObject`、`fileSize`、`sameAs`、`inLanguage`。
   - 字段：`@context`、`@type`（`SoftwareApplication`）、`name`（`OFFTYPE`）、`description`（`$desc`）、`url`（`absURL ""`）、`image`（`absURL "og-image.png"`）、`applicationCategory`（`ProductivityApplication`）、`operatingSystem`（`Windows 10 or later (64-bit)`）、`softwareVersion`（`.Site.Params.version`）、`downloadUrl`（GitHub Release `.exe` 动态拼接版本号）、`softwareRequirements`（`Windows 10 or later (64-bit); 8 GB RAM recommended; 2 GB available disk space; standard Windows-compatible microphone`）、`featureList`（5 项核心功能数组）、`screenshot`（`resources.Get "media/screenshot-translate.jpg"` 经 `webp q90` 的 `.Permalink`，若为空则跳过）、`license`（`absURL "license/"`）、`releaseNotes`（GitHub Releases tag URL）、`softwareHelp`（`absURL "docs/"`）、`isAccessibleForFree`（`true`）、`offers`（`price: "0"`, `priceCurrency: "USD"`）、`publisher`（Organization `OFFTYPE`）。
   - **预期边界**：因无真实 `aggregateRating`/`review`（严禁伪造），本轮 JSON-LD 用于实体语义理解，不以 Google 富结果出现为验收门。
3. **CSS 管线（第 36–38 行）**：`resources.Get "css/main.css" | minify | fingerprint`，输出带 hash 的 `.RelPermalink`；**不加** SRI `integrity`。
4. **Favicon（第 35 行起）**：保留原 SVG 主图标，新增 `favicon-48x48.png`（48×48）与 `apple-touch-icon.png`（180×180）。

### B4. PNG Favicon 生成（外层辅助脚本）
- 新增外层脚本 `C:\Code\speech-website\scripts\gen-favicons.py`（不受本仓 git 跟踪，不动 `gen-og-image.py`）：读取 `scripts/og-icon.png`（130×140 RGBA），按 alpha bbox 裁切后居中放入 `max(w,h) + 6px` 透明正方形画布，导出 `static/favicon-48x48.png`（48×48 RGBA 透明底）与 `static/apple-touch-icon.png`（180×180，flatten 到 `#F4F2ED` 纸白底），Pillow 回读校验尺寸。

### B5. 首页 `#compare` 与图片懒加载
- `layouts/index.html:190` 之后、`:191` 之前新增 `.compare-note`：渲染 `compare.summary.title` / `compare.summary.body` 及指向 3 个着陆页的 `.caption.compare-links` 小链。
- `assets/css/main.css:2224` 之后追加 `.compare-note` 与 `.compare-links` 样式（2 条规则）。
- `layouts/index.html:92, 103` 两张首屏以下 WebP 截图加 `loading="lazy" decoding="async"`（保留现有 `width`/`height`）；不 lazy-load 首屏视频与 Logo。

### B6. 正文内链补齐
- `layouts/_default/download.html`（`:11` 之后）：新增一行 `.caption` 链接 `/docs/#install` 与 `/privacy/`。
- `layouts/_default/docs.html`（`:303` 之后、`:304` 之前）：文末新增 `.caption` 链接 `/download/` 与 `/privacy/`（不在 TOC 顶部重复加内链）。
- `layouts/_default/privacy.html`（`:62` 之后、`:63` 之前）：新增 `.caption` 链接 `/privacy-policy/` 与 `/docs/#faq`。

---

## 5. Part C — Contact 退款残留清理（方案 A + DA-1 修正）

- `layouts/_default/contact.html`：删除 `:40–44` Refunds & billing 卡片。
- `i18n/en.toml`：删除 `:409–411`（`refund_label` / `refund_email` / `refund_note`）；删除 `:394` 的 `"Refund requests are processed within 3 business days of receipt."`。
- `content/en/contact.md`：按 B2 更新 `title`/`description`（无 `refunds` / `Billing`）。
- `assets/css/main.css`（含 **DA-1 防折行修正**）：
  - `:1933`：`grid-template-columns: repeat(2, 1fr)` → `repeat(3, 1fr)`；
  - `:1942`：`.contact-card` padding 由 `var(--space-3) var(--space-4)` 收紧为 `var(--space-3)`；
  - `:1963`：`.contact-card-email` `font-size: 16px` → `14px`（确保 `support@offtype.app` 在 760px 容器 3 列桌面视图下整行不折断）；
  - `:1981`：`@media (max-width: 700px)` → `@media (max-width: 820px)`（单列时可将 `.contact-card-email` 恢复 `15px`）。

---

## 6. Part D — 3 个高意图英语着陆页

### D1. 内容文件与竞品事实留证
- **先落盘留证**：新建 `docs/competitor-facts-2026-12.md`，逐条记录 Wispr Flow 与 Typeless 的公开页面可核验事实、来源 URL 与核查日期；无法核实的事实不得写入页面。
- **新建 3 个纯 Markdown 着陆页**（无原始 HTML、无 `url`/`type`/`keywords`/`og_type`）：
  1. `content/en/offline-voice-typing-windows.md`（H1: `Offline Voice Typing for Windows`，`eyebrow: "Guide"`，`updated: "Reviewed Dec 2026"`，`show_verify: true`，900–1,300 words；顺带覆盖 MacWhisper/Superwhisper 的 Windows 替代需求）
  2. `content/en/wispr-flow-alternative.md`（H1: `A Local Alternative to Wispr Flow`，`eyebrow: "Comparison"`，`updated: "Verified as of Dec 2026"`，`competitor: "Wispr Flow"`，800–1,200 words；客观单列 *"Who should stay with Wispr Flow"* 与 Sources）
  3. `content/en/typeless-alternative.md`（H1: `A Local Alternative to Typeless`，`eyebrow: "Comparison"`，`updated: "Verified as of Dec 2026"`，`competitor: "Typeless"`，800–1,200 words；与首页 `compare.table` 口径一致，客观单列 *"When Typeless is the better choice"* 与 Sources）
- 统一克制工程师风，禁用 `revolutionary / best / #1` 等营销腔；`updated` 无模板默认值。

### D2. 专用模板 `layouts/_default/landing.html`
- 组合 `.page-hero`（含可选 `updated`）+ `.container-narrow` 内 `<article class="docs-doc prose">{{ .Content }}</article>` + 可选 `competitor` 商标非关联声明 + 可选 `verify-card.html` + `.cta-section`；不动 `single.html`。

### D3. `.prose` 样式组（`assets/css/main.css`，插在 `.docs-doc` 块 `:1569` 之后）
- 新增只作用于 `.prose` 的排版与表格规则（`h2`、`h2:first-of-type`、`h3`、`ul`、`ol`、`li`、`li > p`、`table`、`th/td`、`thead th`、`tbody tr:last-child td`、`td code`），表格使用 `table-layout: fixed` + `overflow-wrap: anywhere` 保证 375px 移动端不溢出；不扩大 `.docs-table` 选择器，不牵动 `/docs/` 既有表格。

### D4. 入口布局（不动 `nav.html`）
- `layouts/partials/footer.html`：新增第 4 列 `Comparisons`（位于 Product 与 Resources 之间，将原 Product 列的 `Compare` 锚点移入首项，下方加 3 个着陆页链接）；`i18n/en.toml` 补齐 4 个新键。
- `assets/css/main.css`（含 **DA-2 层叠顺序修正**）：
  - `:1148`：`repeat(3, 1fr)` → `repeat(4, 1fr)`（可选将 `:1127` `.footer-top` 调为 `1fr 2.2fr`）；
  - **在 `:1189` `@media (max-width: 700px)` 之前**插入 `@media (max-width: 900px) { .footer-cols { grid-template-columns: repeat(2, 1fr); } }`；
  - `:1196`（`≤700px` 块内）：`repeat(3, 1fr)` → `repeat(2, 1fr)`；保留 `:1189` 控制 `.footer-top` 变单列及 `:1201` `≤480px` 规则。

---

## 7. 验收边界（MAY-BLOCK / MUST-NOT-BLOCK）

### MAY-BLOCK（必须全部通过）
1. **Batch A 单独提交前**：`hugo --minify --gc` 退出码 0 无 ERROR；全量 i18n 扫描 `missing: 0`；实测产物中 `footer-copy`、`license` 页脚、`notice` 页脚、`privacy-policy` disclaimer 均非空；`privacy/index.html` 裸 `<h3>`=4（全 `<h3`=7）、`<h4>`=0。
2. **Batch B–D 单独提交前**：
   - `hugo --minify --gc` 退出码 0 无 ERROR；全量 i18n 扫描 `missing: 0`；
   - `public/index.html` 中 CSS 带指纹 hash、无 SRI `integrity`、`favicon-48x48.png` 与 `apple-touch-icon.png` 均存在且尺寸合规、`SoftwareApplication` JSON-LD 本地 `json.loads` 解析通过且 `softwareVersion == "1.2.0"`、`.compare-note` 与 2 处 `loading="lazy"` 命中；
   - 3 个新着陆页生成且收录进 `public/sitemap.xml`，5 个更新核心页 + 3 个着陆页均带 `<lastmod>`；
   - `docs/competitor-facts-2026-12.md` 落盘，且两个竞品页事实与来源 URL 一一对应、无未核实断言；
   - 桌面与移动端（375px / 768px / 1280px）实查：Contact 3 卡桌面邮箱不折行、Footer 4→2 列不挤压、`.prose` 3 列表在 375px 不溢出；
   - 边界零污染：`static/version.json`、`.github/workflows/pages.yml`、`static/_redirects`、`static/robots.txt`、`nav.html` 主导航项零改动。

### MUST-NOT-BLOCK（不阻断放行）
- Google `SoftwareApplication` 富结果未触发（因无 `aggregateRating`/`review`）；
- 未清理 `i18n/en.toml` 历史死键（`compare.hero.*` 等）或未使用的 `config/_default/menus.toml`；
- 未运行或未达到特定 `Unlighthouse` 绝对分数（仅作参考诊断）；
- 现有 `privacy-policy.md` / `license.md` / `notice.md` 无 `<lastmod>`。

---

## 8. 执行顺序

1. **DA-FROZEN 轮（本轮已完成）**：落盘 `docs/PLAN-seo-v1.2.2.md`、更新 `docs/STATE.md` 并提交文档；不动任何代码。
2. **Owner 拍板授权 `IMPLEMENT`** 后，DA 另起一轮下发执行指令：
   - **Batch A**：执行 A1–A4 → 构建与 `missing: 0` 校验 → 单独提交/推送；
   - **Batch B–D**：执行 B1–B6、Part C、D7 竞品核查留证、D1–D4 → 全量构建、JSON-LD/内链/移动端校验、diff 边界核查 → 单独提交/推送。
