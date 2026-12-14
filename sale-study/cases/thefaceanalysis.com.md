# 网站深度调研：TheFaceAnalysis.com

- **网址**：https://thefaceanalysis.com/
- **运营主体与上线时间**：Indiex（`indiex.app`，无公开 LLC/Inc. 公司实体与物理地址，联系邮箱 `hi@thefaceanalysis.com`）；Schema.org 标注 `foundingDate: 2026-09-02`
- **主获客渠道**：SEO（168 页精准工具/医美/五官词矩阵）+ GEO 主动喂料 + 开发者/传统行业开源外链资产（GitHub / npm / 嵌入组件 / MCP）+ 移动端 App 联动
- **同站长关联矩阵**：伴生 Android App **Aesti**（`app.indiex.surgio`，共享账号与积分）+ Chrome 扩展（`/extension`）+ 姐妹产品 **Fashio AI**（`fashiolabs.com`）、**Dyslexia Steps**、**Dyscalculia.io**
- **赛道与体量**：浏览器端免费 478 点人脸几何测量 + AI 医美/造型模拟与颜值报告（新站成长期，暂未见公开稳定流量/营收披露）
- **核心标签**：`浏览器本地MediaPipe零算力钩子` `免登录免传图` `一次性低价报告($3.99/$9.99)` `永不过期积分包+随时退款` `Whop(MoR)` `开源数据集+可嵌入Widget跳出AI圈拿外链` `40KB llms.txt` `反炒作极致坦诚`

---

## 一、产品与核心卖点

TheFaceAnalysis.com 主打 **“Free AI face analysis and beauty analysis, by the numbers.”**，将“颜值/医美焦虑”拆解为**零成本几何测量（免费引流）+ 视觉模拟与定制报告（付费变现）**两层结构：

- **25–27 个纯浏览器端免费人脸测量工具（核心差异化钩子）**：基于 **MediaPipe 478 点人脸网格**在用户浏览器本地运行，支持脸型、眼型、鼻型、唇型、黄金比例、三庭五眼、fWHR、中庭比例、瞳距、眼角倾斜度（Canthal Tilt）与对称度测算；**0 字节照片上传、免注册、无每日限额、无水印**，并将数值映射到公开研究数据集（Face Research Lab London Set，102 张研究人脸 + 2,513 人评分）给出百分位。
- **40 项 AI 医美/微调效果模拟（`/simulations/*`）**：涵盖隆鼻、丰唇、狐狸眼、颊脂垫去除、植发、下颌线填充等 40 种项目，在用户自拍上直接渲染模拟效果。
- **AI Studio 与定制 Face Report**：提供 Glow Up、Beauty Styling、Treatment Plan Board 视觉看板，以及基于 1–5 角度照片生成的书面报告（`$3.99`）与全套造型渲染报告（`$9.99`）。

---

## 二、商业模式与变现逻辑

采用**“免费本地测量零门槛拉新 + 一次性微付费/永不过期积分包破冰 + 订阅承接高频”**的复合架构，精准击穿同类颜值 App“强制绑卡隐藏订阅”的行业痛点：

1. **一次性低门槛 Face Report（首页与报告页主推）**：
   - **Full Glow-Up Report**（默认首选）：**`$9.99`**（10 积分，需 5 角度照片，含发型/胡须/微笑/医美可视化渲染）；
   - **Written Face Report**：**`$3.99`**（4 积分，仅需 1 张正面照；后续支持 **`$5.99`** 补差升级完整版）。
2. **永不过期积分包（无订阅阻力）**：
   - `5 次模拟 $4.99`（`$1.00/次`） / `12 次 $10.89`（`POPULAR`，`$0.91/次`） / `25 次 $20.99`（`BEST VALUE`，`$0.84/次`）。
3. **自动续费订阅档（给重度/高频用户）**：
   - `Starter $7.99/月`（10 次模拟 + 40 次 AI 分析）/ `Pro $17.99/月`（`POPULAR`，30 次模拟 + 120 次分析）/ `Yearly $49.99/年`（`BEST VALUE`，100 次模拟 + 400 次分析）。
4. **硬核反顾虑退款与支付栈**：
   - **无 Web 端免费试用**（用永久免费本地测量替代）；但承诺**未使用的积分包永久无期限全额可退、无手续费**，失败/损坏渲染自动退积分；
   - Web 端使用 **Whop** 作为 Merchant of Record（`/checkout` 在 `robots.txt` 中禁止抓取），移动端 Aesti 使用 **RevenueCat** 管理苹果/谷歌内购，**Web 与 App 共享同一账号与积分余额**。

---

## 三、冷启动与增长路径（含历史还原与稀缺外链拆解）

1. **168 页高意图英文 SEO 矩阵（`sitemap.xml` 精确盘点）**：
   - 营销页全英文（0 多语言前缀，后台 `/dashboard` 支持 22 种语言并自动适配浏览器语言），共 **168 个 URL**：
     - 46 个根路径工具/方法/合规页（`/attractiveness-test`、`/golden-ratio-face-calculator`、`/fwhr-calculator`、`/midface-ratio`、`/pupillary-distance` 等）；
     - **40 个医美项目模拟页**（`/simulations/*`，直接承接“隆鼻/丰唇/下颌线效果模拟”高商业意图词）；
     - **35 篇深度指南与竞品评测**（`/guides/*`，含 `qoves-review`、`faceiqlabs-review`、`areum-app-review` 竞品截流）；
     - 12 个季色测试页（`/color-analysis/*`）+ 33 个五官细分形态页（眼 10 / 脸 7 / 鼻 7 / 唇 6 / 眼角 3）。
   - **内页起量归因**：27 个工具全部挂在一级根路径且在首页 + Header 三列 Mega-Menu 集中分发权重，同时每类工具页底部自然导向 `/face-report` 与 `/simulations/*`。
2. **教科书级“跳出 AI 圈 + 多载体稀缺外链”打法（GitHub + npm）**：
   - **`thefaceanalysis-embed`**（Web Components & React 封装）：把 11 个本地隐私测量小工具做成免费可嵌入组件，**让美容院、美发沙龙、眼镜店等传统非 AI 行业官网直接嵌入**，天然获取高相关性传统行业外链与真实客源；
   - **`thefaceanalysis-data`**（CC BY 4.0 开源 JSON/CSV 数据集）：公开 102 张研究人脸的测量统计、分类阈值与规则，供科研/博主引用；
   - **`thefaceanalysis-mcp`**（托管 HTTP 端点 `https://mcp.thefaceanalysis.com/mcp` + `npx -y`）：给 Claude / ChatGPT / Cursor / Codex 喂标准人脸比例数据与规则；
   - **39.9 KB 超全 `/llms.txt` + `/ai-instructions`**：极度详尽的 GEO 喂料文档，同时接入 OpenAI Pixel/SDK（`bzr.openai.com`）。
3. **完整 90 天冷启动演进时间线（基于 `/changelog` 21 条记录还原，`2026-09-02` → `2026-11-28`）**：
   - **第 1 阶段（Day 1–30｜2026年9月）— 零算力免费工具铺路 + 死磕准确度**：`09-02` 上线 25+ 个纯浏览器 MediaPipe 免费工具，不急着重变现；`09-07` 至 `09-28` 高频修复真实用户反馈硬伤（9/9 脸型误判菱形、歪头眼角误差 11–17°、手机竖屏比例失真、分数扎堆 `7.0–7.5`），用 102 张 London Set 研究人脸重校阈值并主动删除无依据宣称。
   - **第 2 阶段（Day 31–60｜2026年10月）— 接支付 + 造稀缺外链/数据/MCP 资产**：`10-06` 接入 Whop (MoR) 并发布 `/face-measurement-statistics`；`10-13` 放出 `/data/types.json` 及 GitHub/npm 开源三件套（**直接复用自同团队 `dyscalculia.io` 的“免费筛查 + 开源数据 + MCP”流水线**）。其中 **`thefaceanalysis-embed`** 支持 11 个工具 × 14 种语言免 Key 商用，且 `embed.js` 会**直接往宿主网页 DOM HTML 写入可见的 `<a href="https://thefaceanalysis.com/<tool>">Face analysis by The Face Analysis</a>` 外链**（条款严禁隐藏/删除），让传统美容院/眼镜店官网自动贡献高相关性 dofollow 外链；`10-16` 上线 `/side-profile` 补齐侧脸长尾词。
   - **第 3 阶段（Day 61–90｜2026年11月）— 升级证明力与变现 + GEO 消歧 + 首单赞助 + 多端分发**：
     - `11-06`：用 `openai/gpt-image-2/edit` 重做全部 38 组 4:5 医美前后对比图；
     - `11-08`：因 AI 助手将本站与 `faceanalysis.io`、`thefacereport.com` 混淆，全站补齐 JSON-LD / `llms.txt` / `/ai-instructions` 域名消歧；同时将单一 1 积分文本报告升级为 `$3.99` / `$9.99` 双档一次性报告（支持 `$5.99` 补差升级）；
     - `11-22`：将原付费测年龄页 `/how-old-do-i-look` 改为 420 KB `face-api.js` 本地免费估算，继续扩大免费钩子池；
     - `11-25`：**上线不到 90 天拿下首单垂直品牌赞助**（男士胡须品牌 *The Beard Struggle* 在胡须指南页挂 `rel="sponsored"` 赞助框，验证垂直指南页已起精准自然流量）；
     - `11-28`：在 Chrome Web Store（`True Mirror, Flip Image & Face Symmetry`，MIT 开源，目前 4 用户）、Edge、Firefox 同步上线扩展（弹窗内嵌 8 个主站工具一键入口），配合 Android 伴生 App **Aesti**（`app.indiex.surgio`）与 Indiex 姐妹站（Fashio AI、Dyslexia Steps、Dyscalculia.io）矩阵互导。

---

## 四、网站内容架构、免费工具与高转化页面设计

- **首页 13 段完整叙事链路**：
  `Hero（滚动提示词胶囊 + 交互试跑框 + 3张一键示例脸 + 9卡前后对比跑马灯 + 4项硬指标）` → `Face Report（$3.99/$9.99 + 6张真实样本卡）` → `40项医美模拟（8组AI前后对比卡）` → `AI Studio（3张看板示例）` → `4大五官入口` → `27个免费工具网格` → `Why The Face Analysis（8卡）` → `4步原理` → `隐私数据流拆解` → `**2D照片测不了什么（局限性声明）**` → `指南与竞品评测` → `12条FAQ（含与faceanalysis.io/thefacereport.com辟谣）` → `底部CTA`。
- **“反炒作极致坦诚”信任设计**：
  - 主动写明单张 2D 正面照**无法测量**眼眶深度、鼻梁/下巴突度、下颌角与绝对尺寸；
  - 所有演示图均明确标注 `AI simulation · both frames AI, fictional face`；
  - 甚至在 `/llms.txt` 中公开自家颜值几何分与 2,513 人主观评分的相关系数仅为 `ρ = -0.07`（强调“数字只是几何比例，审美由你决定”），在充斥浮夸营销的 Looksmaxxing 赛道里形成极强反差信任感。
- **转化触发设计**：
  - 免费 478 点测量全程**零注册、零邮箱门槛**；
  - 当用户在结果弹窗里点击 `✦ Try Glow Up Pack on my face →`、进入 `/dashboard/report` 或点击 `/pricing` 购买按钮时，才弹出轻量 Google OAuth / 邮箱注册墙（含 `18+` 确认勾选，并明确写清 `"only if you decide to render"`）。

---

## 五、技术栈与真正壁垒

- **前台与本地推理**：Next.js（App Router）+ 浏览器端 **MediaPipe 478-point Face Landmarker**（移动端 Aesti 用 Google ML Kit）。
- **后端、存储与 AI 路由**：Google Firebase（US 服务器：Auth / Storage / Cloud Functions / Analytics / Crashlytics）；AI 模型经 **OpenRouter** 调用 **Gemini 2.5 Flash** 与 **GPT-4.1 mini**（写报告/分析/对话），经 **fal.ai** 调用 **OpenAI GPT Image**（生成医美模拟与造型看板）。
- **支付与运维**：Web 端 **Whop（MoR）** + 移动端 **RevenueCat** + **Resend** 邮件 + **Telegram** 内部订单/退款/争议告警 + GA4 + OpenAI Pixel（`bzr.openai.com`）。
- **真正壁垒**：① 把原本需要高 GPU 成本的 27 个基础人脸分析全部压到客户端浏览器实现“零边际算力成本”；② 开源数据集 + 可嵌入传统行业 Widget + MCP + 40 KB `llms.txt` 构成的多层分发护城河。

---

## 六、总结、可借鉴点 / 避坑与 3 条可验证行动项

- **最值得借鉴**：
  1. **“浏览器端零成本免费工具 + 云端高价值视觉渲染付费”的分层成本结构**：既让免费流量无限刷不花一分钱 API 账单，又用极度真实的隐私卖点（0 字节上传）建立信任；
  2. **把免费工具封装成 `embed` 组件输出给传统线下行业**（美容院/眼镜店），是极其聪明的“跳出 AI 圈拿稀缺外链”实战范本；
  3. **用 `$3.99` / `$9.99` 一次性报告 + 永不过期积分包 + 未用随时退款**，精准收割被订阅制伤透心的 C 端低频用户。
- **避坑提醒**：
  1. 法律主体缺失（无公司实体名与物理地址）在涉及人脸照片与医美模拟的强敏感赛道里仍是潜在信任扣分项；
  2. 桌面/移动端细节打磨不足（多处文案截断、悬浮栏遮挡主按钮、演示状态未跨页继承）会白白损耗好不容易赚来的首屏转化。
- **3 条可验证行动项（按本 SOP 输出）**：
  1. **选品/词库验证**：检查 `simulations`（如各类造型/医美模拟）与 `color-analysis` 等高付费意图长尾词在 Google SERP 的新站排名情况，验证“本地 MediaPipe/Canvas 免费测算 + `$3.99–$9.99` 一次性深度报告”能否复制到其他垂直 C 端测评赛道（如体态/穿搭/皮肤/家居配色）；
  2. **体验超越点**：若切入同类工具站，确保“首页试跑 → 详情页/付费转化”**无损继承照片与分数状态**，并彻底修掉移动端悬浮栏遮挡 CTA 与结果摘要丢失的硬伤；
  3. **稀缺外链验证**：下次做垂直工具站时，优先测试把 1–2 个纯前端小工具打包成可嵌入 `<script>` / Web Component 免费开放给对应传统行业博客或门店官网，验证外链与精准引荐流量效果。

---

## 七、产品证明力与双端体验评估（8.0/10）

- **结构链路**：
  `Hero（滚动提示词 + 交互框 + 3张一键示例脸秒出478点网格与8.6/10评分 + 9卡前后对比跑马灯 + 4项统计）` → `Face Report（$3.99/$9.99 + 6张真实样本产出卡）` → `40项医美模拟（8组AI前后对比卡）` → `AI Studio（3张看板）` → `27个免费工具` → `原理/隐私/2D局限性坦诚说明` → `指南与FAQ`
- **证明力亮点**：
  - 首屏 3 张 AI 示例脸**点击即在浏览器内真跑 478 点网格叠加**，免登录、零等待直接给出 `8.6/10`、`98% 对称度`、`Oval` 脸型，过程实证与隐私承诺（0 上传）高度统一；
  - `/attractiveness-test` 结果弹窗无缝衔接 4 项比例条 + 5 选 1 模拟预览（默认选中 Glow Up Pack）+ `$4.99` 一次性转化钩子，转化链路设计非常顺滑。
- **实测抓出的双端结构断点（扣分项）**：
  1. **跨页状态断层**：首页 Demo 测完点 `"Full breakdown..."` 跳 `/attractiveness-test` 时**未继承已选示例图**，用户必须重选；
  2. **移动端核心证明力缺失**：在 `390×844` 手机端运行首页 Demo 后，桌面端原本展示的 3 个核心分数卡片（`SCORE 8.6/10` / `SYMMETRY 98%` / `FACE SHAPE Oval`）**完全未显示**，只剩网格图和推销卡；
  3. **移动端悬浮栏遮挡主 CTA**：底部固定导航栏中央凸起的圆形 `Analyze` 按钮直接挡住 `/pricing` 卡片的购买按钮（`"Choose starter"` 被遮成 `Cho[Analyze]rter`）；桌面端滚动后的悬浮 `Ask` 条也会遮挡 `$3.99/$9.99` 报告卡片；
  4. **视觉与文案瑕疵**：桌面端与移动端多处引导段落被 CSS 截断成半个词（`plu...`、`falls...`、`ru...`）；`/pricing` 多张模拟预览 `.webp` 缩略图呈白块未渲染；首页移动端 Glow Up Pack 卡片存在明显拼写重复错误（`"Glow Up Pack changes several changes at once"`）；Header 的 `Tools`/`Simulations` 菜单仅支持 hover 不支持点击展开。
