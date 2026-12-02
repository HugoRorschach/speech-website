# OFFTYPE 官网重构与 v1.2.0 上线 — DA-FROZEN PLAN

> 状态：`DA-FROZEN` · 待 Owner 签署 Batch 1 `IMPLEMENT` 授权
> 本文为单一冻结权威文档，取代此前所有 Step 2/3 草案。

## Context

官网停在 v1.0.1，产品已在上游 `c:\Code\speech`（`main`，HEAD `d962ce8`）定稿 v1.2.0。官网为 7 语言 Hugo、无主题、Cloudflare Pages 托管；站内仍指向旧账号、manifest 含禁用源、协议页把闭源产品误标为 Apache 2.0，且客户端实际拉取的 `github.io/version.json` 当前 404。

本冻结方案拆两批：**Batch 1 立即安全上线 v1.2.0 并完成合规清洗**；**Batch 2 后补视觉与真机素材**。

---

## 第 1 节：已冻结决策

| # | 决策 | 定案 |
|---|---|---|
| D1 | 技术栈 | **保留无主题 Hugo**（Cloudflare Pages 零配置变更、本机 v0.161.1、Hugo Pipes WebP、`os.ReadFile` 单一源）。 |
| D2 | 批次 | **Batch 1 = 数据契约 + 合规清洗 + Runbook A**；**Batch 2 = 视觉 + 真机截图/Demo**。 |
| D3 | 设计规范 | **Impeccable**，安装于用户级 `~/.claude/skills/impeccable/`，不入公开仓；Hallmark 不引入。 |
| D4 | 美学 | 延续暖纸白 `#F4F2ED` + teal `#3A9A82`，升级为克制编辑/工具风；不重塑配色。 |
| D5 | IA（Batch 1） | 保留 `/`、`/download/`、`/privacy/`、`/privacy-policy/`、`/docs/`、`/notice/`、`/license/`、`/contact/`、`/compare/`。**Batch 1 删除 `/refund/`**，301 → `/contact/`。 |
| D6 | IA（Batch 2） | 首页新增 `#compare` 区块后，再删除独立 `/compare/` 页，301 → `/#compare`。 |
| D7 | 商业入口 | 保留 Ko-fi「Support development」；删除「Refundable within 7 days」及 `/refund/`。 |
| D8 | 发布顺序 | **Runbook A（两次推送）**：先推 manifest + 合规站（下载按钮仍指 v1.0.1）→ 验证双端 manifest → 发 Release → 二次推送切 1.2.0。 |
| D9 | 语言重定向 | `/en/*` 301；`/zh/* /ja/* /ko/* /fr/* /de/* /es/*` 302。 |
| D10 | 字体 | 自托管 Inter + Space Grotesk，各 2 字重 WOFF2；等宽用 `ui-monospace`；附 `static/fonts/OFL.txt`。 |
| D11 | Pages 根路径 | 发布物根目录放极简 `index.html` 跳转 `https://offtype.app`。 |
| D12 | Wireshark 图 | Batch 1 沿用并标注版本/日期；Batch 2 用 v1.2.0 重拍。 |
| D13 | 状态文件 | `docs/STATE.md` 极简路由指针。 |
| D14 | 去工程化 | `/download/` 的 SHA256 仅以次级 `<details>` 或低调单行呈现；`/license/`、`/notice/` 用 `os.ReadFile` 单一源。 |

### 权威锚点

- 上游：`c:\Code\speech`，`main`，`HEAD = d962ce8`。
- `version.json`：`3,170` B / `3b16058f9651f108b5e89cdf7b56566117a9abd751f6f601fb4ad55acfa4c8ac`
- `LICENSE.txt`：`3,705` B / `c01e445683e88ea93d1a4774c8894be882fd6930e72c8970b4a881ceab9c4a29`
- `NOTICE.txt`：`14,357` B / `18021e6d45c325acb576b1860284f17a518106fb753e5f89468239659389c7f3`
- `OFFTYPE-Setup-1.2.0.exe`：`168,109,015` B（160.3 MB）/ `d3c06825e235488bb8ec83b9fe7c7e381234bc0be0dc326d63ce9f6e8640fdda`

### MAY-BLOCK / MUST-NOT-BLOCK

| 项 | 判定 |
|---|---|
| `HugoRorschach.github.io/speech-website/version.json` 当前 404 | **MAY-BLOCK**：Batch 1 必须启用 Pages workflow 后才可发 Release |
| 安装包内 `MyAppURL = "https://offtype.ai"` | **MUST-NOT-BLOCK**：已编译锁定，留待后续产品版本改为 `offtype.app` |
| v1.0.1 客户端字段访问 | 全 `.get()`，新 schema 不 KeyError；不阻塞 |
| 外层旧 Apache 副本 | 归档到 `_archive/` 后不阻塞 |

---

## 第 2 节：Batch 1 — 数据契约、合规清洗、v1.2.0 上线（P0）

### 2.1 数据与仓库基建

| 动作 | 文件 | 定案 |
|---|---|---|
| 同步 manifest | `speech-website/static/version.json` | 取 `git show d962ce8:version.json`，逐字节一致 |
| 同步 EULA | `speech-website/static/LICENSE.txt` | 取 `git show d962ce8:LICENSE.txt` |
| 同步 NOTICE | `speech-website/static/NOTICE.txt` | 取 `git show d962ce8:NOTICE.txt` |
| 冻结换行 | 新增 `.gitattributes` | `static/version.json static/LICENSE.txt static/NOTICE.txt -text` |
| 外层旧副本 | `C:\Code\speech-website\{version.json,LICENSE.txt,NOTICE.txt}` 及旧口径文档 | 移入 `_archive/`，不删除；外层 `CLAUDE.md` 加「已过时」头注 |
| 单语言 | `hugo.toml` | 仅保留 `[languages.en]`；`disableKinds = ["taxonomy","term"]`；`version` 在 Runbook 第 4 步改 `1.2.0` |
| 删除未用模块 | `go.mod` | 直接删除 |
| 删除多语言 | `content/{zh,ja,ko,fr,de,es}/`、`i18n/{zh,ja,ko,fr,de,es}.toml` | 整目录/整文件删除 |
| 语言切换器 | `layouts/partials/nav.html:13-26` | 连同外层 `<li class="nav-utility">` 整体移除；保留 `relLangURL` |
| GitHub 入口 | `layouts/partials/nav.html:29` | 改 `HugoRorschach/speech-website`，文案 `Releases & Issues` |
| hreflang | `layouts/partials/head.html:15-23` | 删除 `AllTranslations` hreflang 与 x-default |
| og:locale | `layouts/partials/head.html:36-38` | 删除 `og:locale:alternate` 循环 |
| Google Fonts | `layouts/partials/head.html:49-51` | 删除外链 |
| JSON-LD | `layouts/partials/head.html:63` | 删除 `"alternateName": "语壳"` |
| 重定向 | `static/_redirects` | `/en/* /:splat 301`；六语言 `/xx/* /:splat 302`；`/refund /contact/ 301`、`/refund/* /contact/ 301`；补无斜杠形态。**Batch 1 不加 `/compare` 重定向** |
| Pages 发布 | 新增 `.github/workflows/pages.yml` | 发布含 `version.json` 与根 `index.html` 跳转页的目录；`paths: ['static/version.json', '.github/workflows/pages.yml']`；保留 `workflow_dispatch`；不设 CNAME；Pages source = GitHub Actions |
| 状态落盘 | 新增 `docs/STATE.md` | 极简路由指针（≤25 行） |

### 2.2 合规与文案

| 动作 | 文件 | 定案 |
|---|---|---|
| 协议页单一源 | `layouts/_default/license.html` | `{{ os.ReadFile "static/LICENSE.txt" }}` 渲染；删除 Apache 全文与 modify/redistribute |
| 声明页单一源 | `layouts/_default/notice.html` | `{{ os.ReadFile "static/NOTICE.txt" }}` 渲染；删除硬编码卡片；注明 Apache 2.0/MIT 仅适用第三方 |
| 协议/声明文案 | `content/en/license.md`、`i18n/en.toml:774-795` | 重写为闭源 EULA + 第三方归属 |
| 下载页 | `layouts/_default/download.html:9,80,85,101-102` | 仓库改 `HugoRorschach`；changelog 到 v1.2.0；删退款承诺，保留 Ko-fi；SHA256 放 `<details>` |
| 隐私页 | `privacy.html`、`privacy-policy.html`、`i18n/en.toml` | 列出 `huggingface.co`、`github.com/k2-fsa`、`HugoRorschach.github.io`；删未核实“设置可关闭” |
| 文案红线 | `i18n/en.toml`（288,307,450,455,656,697,698,708,714-715,733,821） | ModelScope / `speech-server` / `llama-cli.exe` / 6 语言 / 旧体积清零 |
| README | `README.md` | 纯英文闭源分发仓格式；删 `8765`/`Python 后端`/`PyAudio`/`WPF` 与旧 Apache |
| 字体 | `assets/css/main.css`、`static/fonts/` | Inter + Space Grotesk 各 2 字重；`OFL.txt` |
| 删除退款页 | `content/en/refund.md`、`layouts/_default/refund.html`、`footer.html` 链接 | Batch 1 删除 |
| compare 页 | `content/en/compare.md`、`layouts/_default/compare.html` | **Batch 1 保留可访问**，仅做红线文案同步清洗；Batch 2 再删 |

### 2.3 Batch 1 完成定义

`hugo` 零报错；`public/` 无多语言目录与 taxonomy；三份锁定文件入库哈希 = `d962ce8`；红线正则零命中；`/license/` 为 EULA、`/notice/` 为第三方声明；v1.2.0 Release 已发布并校验通过。

---

## 第 3 节：Batch 2 — 视觉重构与真机素材（P1）

### 3.1 视觉系统

- Impeccable（用户级）为唯一规范。
- 配色延续 `#F4F2ED` / `#3A9A82` / `#1A2A36`；无渐变、无装饰插画。
- Space Grotesk 标题 / Inter 正文；放大层级对比与留白；统一圆角/描边/阴影令牌。

### 3.2 首页叙事

1. Hero：价值主张 + 下载主 CTA + 「See the proof」。
2. Zero-network proof：Wireshark + 版本/日期注记。
3. Interaction：PTT `Ctrl+Space` / Continuous VAD / Translate `Ctrl+Shift+Space`（7 目标语言）。
4. Privacy by design：Recent Results 纯内存、退出即清、Clear/Copy/Paste + 剪贴板快照。
5. Screenshots：2–3 张真机截图。
6. Demo：15–30s 带声短片，默认静音、可开声。
7. `#compare` 对比区块。
8. Models & Download。
9. Final CTA + Footer。

Batch 2 完成 `#compare` 后，删除独立 `/compare/`，更新导航/CTA，加入 `/compare /#compare 301` 与 `/compare/* /#compare 301`。

### 3.3 素材契约

| 素材 | 路径 | 规格 | 降级 |
|---|---|---|---|
| 设置窗（英文） | `assets/media/screenshot-settings-en.png` | ≥1600px，16:10；Hugo 转 WebP | `fileExists` 占位 |
| 中译英 Recent Results | `assets/media/screenshot-translate-en.png` | 同上 | 同上 |
| PTT/托盘 | `assets/media/screenshot-ptt.png` | 同上 | 同上 |
| Demo | `static/media/demo.mp4` + `demo-poster.jpg` | 15–30s，H.264，≤8 MB | `<video controls muted playsinline poster>` + 声音开关；缺失回退 Poster |

### 3.4 OG 图

更新 `scripts/gen-og-image.py`，重生成 `static/og-image.png`（1200×630）。

---

## 第 4 节：Runbook A

1. **推送 Batch 1 站点（保持 `params.version = "1.0.1"`）**
   - 同步三份静态文件、Pages workflow、合规页、单语言配置、重定向；下载按钮仍指 v1.0.1。
2. **启用并验证 GitHub Pages**
   - 通过 `gh api` 开启 Pages：`build_type=workflow`、`cname=null`。
   - 需要时触发一次 `workflow_dispatch`。
   - `curl -sS https://offtype.app/version.json`：200、合法 JSON、`3b16058f…`。
   - `curl -sS https://HugoRorschach.github.io/speech-website/version.json`：200、同哈希。
   - 任一失败 → 停止。
3. **发布 Release**
   - `gh release create v1.2.0 c:\Code\speech\OFFTYPE-Setup-1.2.0.exe -R HugoRorschach/speech-website --title "OFFTYPE v1.2.0"`。
   - 验证直链 200、`168,109,015` B、`d3c06825…`。
4. **切换站点到 1.2.0**
   - `hugo.toml:7` 改 `1.2.0`，更新 changelog，二次推送。
   - 验证 `/download/` 直链 200。
5. **Batch 2**：视觉与素材就位后单独推送，不触碰 manifest/Release。

---

## 第 5 节：风险与回滚

| 风险 | 处置 |
|---|---|
| Pages 未启用 / workflow 失败 | `workflow_dispatch` 手动触发；确认 `build_type=workflow`、`cname=null`；未通过不发 Release |
| CRLF 导致哈希不符 | `.gitattributes -text`；用 `git show d962ce8:<file> \| sha256sum` 校验 |
| 站点先于 Release 改 1.2.0 → 404 | Runbook A 第 1 步保持 1.0.1 |
| Cloudflare 构建失败 | `git revert` 站点提交并 push |
| 旧语言链接 404 | 补 `/xx/* /:splat 302` |
| Release 资产错误 | `gh release delete v1.2.0 ... -y` 重建 |
| 素材缺失/超限 | `fileExists` 降级；Demo ≤8 MB |
| 外层旧 Apache 副本 | 移入 `_archive/`；扫描仅仓库 + `public/` |

---

## 第 6 节：验收门禁

- 扫描范围：`speech-website/` 源码 + `public/`；**排除**三份字节锁定文件（仅哈希校验）。
- 正则：`RorschachWang|modelscope\.cn|ghproxy|hf-mirror|ghfast|:8765|port 8765|OFFTYPE-Setup-1\.0|4FC1B56E|OFFTYPE is licensed under the Apache|speech-server`；changelog 历史条目对 `1\.0\.1` 开例外。
- 三份锁定文件：本仓入库哈希 = `d962ce8` 哈希 = 线上返回哈希。
- `/license/` 为 EULA；`/notice/` 为第三方声明；两者与 static 同源。
- `/download/` 直链 200 且资产哈希一致。
- DevTools Network 无第三方域；无调试文本/裸 JSON。
- `docs/STATE.md` 已记录执行状态。
