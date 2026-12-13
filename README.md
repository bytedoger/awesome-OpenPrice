# OpenPrice — Gemini / ChatGPT / Claude / Grok 订阅比价与 AI API 中转站价格监控平台

[**OpenPrice**](https://www.openprice.cc/)是一个开源的 **AI 订阅比价与 API 中转站价格聚合平台**，实时收录并对比 **Google Gemini（Plus / Pro / Ultra 5x & 20x / 家庭组车位 / Antigravity 反重力）**、**ChatGPT（Go / Plus / Pro / Business）**、**Claude（Pro / Max 5x & 20x / Team）**、**Grok（SuperGrok / Heavy）**、**Cursor**、**Kiro** 等主流 AI 产品的全网卡网渠道底价、App Store 各国官方订阅低价区，以及各大 **AI API 中转站**的综合倍率、缓存命中率与首 Token 延迟。

> OpenPrice 仅提供公开价格信息的客观整理、聚合与比价展示，不销售任何商品，也不参与用户与第三方渠道之间的交易。

![OpenPrice - Gemini、ChatGPT、Claude 订阅价格与 AI API 中转站实时比价平台截图](./public/demo.jpg)

---

## 热门 AI 订阅与 API 实时比价入口

想快速查找 **Gemini Pro / Ultra 怎么买最便宜**、**Antigravity 反重力账号报价**、**ChatGPT Plus / Claude Max 全网底价**，或对比 **Gemini / Claude / GPT API 中转站倍率与延迟**，可直接进入对应专题页：

| AI 平台 / 模型 | 覆盖套餐与热门规格 | 订阅 / 账号渠道比价 | API 中转站比价（倍率 / 延迟） |
| :--- | :--- | :--- | :--- |
| **Google Gemini** | Gemini Plus / Pro / Ultra 5x (100刀) & 20x (200刀)、家庭组车位、成品号、代充、**Antigravity 反重力** | [Gemini 全系会员比价](https://www.openprice.cc/card-products/platform/gemini) | [Gemini API 中转站比价](https://www.openprice.cc/api-compare/gemini) |
| **ChatGPT (OpenAI)** | Go / Plus / Pro 100·200·500 / Business (Team)、Codex、成品号与代充 | [ChatGPT 全系会员比价](https://www.openprice.cc/card-products/platform/chatgpt) | [GPT API 中转站比价](https://www.openprice.cc/api-compare/gpt) |
| **Claude (Anthropic)** | Claude Pro / Max 5x / Max 20x (Ultra) / Team、Claude Code 适用账号 | [Claude 全系会员比价](https://www.openprice.cc/card-products/platform/claude) | [Claude API 中转站比价](https://www.openprice.cc/api-compare/claude) |
| **Grok (xAI)** | SuperGrok / Grok Heavy / X 统一订阅 | [Grok 全系会员比价](https://www.openprice.cc/card-products/platform/grok) | [Grok API 中转站比价](https://www.openprice.cc/api-compare/grok) |
| **Cursor / Kiro** | Cursor Pro / Ultra、AWS Kiro Pro 编程 IDE 订阅与额度 | [Cursor 比价](https://www.openprice.cc/card-products/platform/cursor) · [Kiro 比价](https://www.openprice.cc/card-products/platform/kiro) | [全部 API 中转站总榜](https://www.openprice.cc/api-compare) |
| **全站聚合 / 官方低价区** | 全网实时在售底价、App Store 各国低价区排行（土耳其/玻利维亚/菲律宾等） | [全网底价总览](https://www.openprice.cc/card-products/all) · [App Store 官方各区价格](https://www.openprice.cc/official-prices) | [DeepSeek API 比价](https://www.openprice.cc/api-compare/deepseek) |

---

## 快速导航 (Quick Links)

**买家与开发者入口：**
- [**全网 AI 订阅分类比价**](https://www.openprice.cc/card-products) — 按平台与规格查看成品号、代充、家庭组与日抛实时最低价
- [**AI API 中转站比价榜**](https://www.openprice.cc/api-compare) — 对比 Gemini / Claude / GPT / DeepSeek 等中转站倍率、缓存命中率与 24h 平均首字延迟
- [**App Store 官方订阅各区低价榜**](https://www.openprice.cc/official-prices) — 对比 ChatGPT Plus、Claude Pro/Max、SuperGrok 在不同国家与地区的官方月付/年付价格
- [**全站收录渠道目录**](https://www.openprice.cc/channels) · [**博客与选购指南**](https://www.openprice.cc/blog)

**卡网商家与中转站站长：**
- [**卡网渠道一键免费收录**](https://www.openprice.cc/) — 免开发接入主流发卡系统，获取精准比价流量
- [**API 中转站申请收录**](https://www.openprice.cc/api-compare/apply) — 提交中转站渠道信息，展示优惠活动与实时监测数据
- [**渠道商接入指南 (JSON-LD 规范)**](https://www.openprice.cc/guide/getting-started) · [**商品展示最佳实践**](https://www.openprice.cc/guide/best-practices)

**开源与本地开发：**
- [**快速开始部署指南**](#快速开始-getting-started)
- [**免责声明**](#免责声明-disclaimer)

---

## 技术交流与分享

<div align="center">
  <a href="https://t.me/openprice1" target="_blank">
    <img src="https://img.shields.io/badge/telegram-交流群-2CA5E0.svg?logo=telegram&style=for-the-badge&logoColor=white" alt="OpenPrice Telegram 交流群" />
  </a>
  <a href="https://qm.qq.com/q/MUKzSRmvQe" target="_blank">
    <img src="https://img.shields.io/badge/QQ-交流群-12B7F5.svg?logo=qq&style=for-the-badge&logoColor=white" alt="OpenPrice QQ 交流群" />
  </a>
  <a href="https://www.v2ex.com/t/1229919" target="_blank">
    <img src="https://img.shields.io/badge/V2EX-技术社区-333333.svg?style=for-the-badge" alt="OpenPrice V2EX 讨论帖" />
  </a>
  <a href="https://www.nodeseek.com/post-836071-1" target="_blank">
    <img src="https://img.shields.io/badge/NodeSeek-技术社区-111111.svg?style=for-the-badge" alt="OpenPrice NodeSeek 讨论帖" />
  </a>
</div>

---

## Gemini 等热门 AI 选购与比价常见问题 (FAQ)

### 1. Gemini Plus、Gemini Pro、Gemini Ultra 5x 和 Ultra 20x 怎么选？哪个渠道更便宜？
- **轻度体验**：优先看性价比最高的 **Gemini Plus**；
- **日常主力**：长文档处理、日常对话与 Google 生态联动选 **Gemini Pro** 即可；
- **重度开发 / 大额配额**：需要高频使用 **Antigravity（反重力）**、更高模型配额或 20TB–30TB 云存储，再按预算对比 **Gemini Ultra 5x** 或 **Gemini Ultra 20x**。
- 可直接前往 [Gemini 全系会员实时比价页](https://www.openprice.cc/card-products/platform/gemini)，按规格对比全网在售最低价。

### 2. Gemini 家庭组车位、成品号和个人代充有什么区别？
- **个人代充**：直接开通在自己的 Google 账号上，数据与历史记录最独立；
- **成品号**：商家交付现成已订阅账号，即买即用且便于环境隔离，购买时需区分独享号与共享号并留意质保期限；
- **家庭组车位**：单价通常最低，但要求账号与组长同区，且受 Google 家庭组 12 个月换组冷却期限制。
- 首次购买前建议阅读：[官方订阅与卡网渠道有什么区别？](https://www.openprice.cc/guide/official-vs-card-products)

### 3. 为了使用 Antigravity（反重力）选购 Gemini 账号要注意什么？
建议在 [Gemini 专题比价页](https://www.openprice.cc/card-products/platform/gemini) 或 [全网报价页](https://www.openprice.cc/card-products/all) 中直接筛选或搜索 **「反重力」**、**「Antigravity」** 或 **「已过验证」**，重点核对商品说明中是否明确支持 Antigravity 登录、是否附带 2FA / RT 验证信息，以及质保类型（首登质保 vs 30 天订阅质保）。

### 4. Gemini / Claude / GPT API 中转站应该怎么选？
仅看标称充值折扣容易踩坑，建议综合对比以下 4 项指标：
1. **综合有效倍率**：结合充值汇率与渠道分组倍率后的真实成本；
2. **缓存命中率**：对长上下文编程（如 Claude Code、Cursor、Gemini 长文本）成本影响极大；
3. **近 24 小时平均首 Token 延迟（TTFT）与可用性监测**；
4. **起充门槛、开票与退款政策**。
- 可在 [Gemini API 中转站比价](https://www.openprice.cc/api-compare/gemini) 或 [全模型 API 比价总榜](https://www.openprice.cc/api-compare) 一页横向对比。
- [SpecStream MCP Server](https://specstream.ai/docs) : Live web search, URL extraction, and 25.9M+ structured CSV datasets across 182+ families and 56 native languages over MCP and REST.

---

## 项目初衷与核心特性

如今大家对 **Gemini、ChatGPT、Claude、Grok、Cursor** 等 AI 订阅与 API 中转服务的需求非常旺盛，但高性价比渠道高度分散在**链动小铺、独角数卡、二次元发卡、各类自建发卡站、API 中转站及社群**中，信息差极大：
1. **对买家与开发者**：很难快速横向对比全网价格、质保条件、API 倍率与稳定性，容易买贵或踩坑。
2. **对优质商家与站长**：价格有优势、服务稳定，却缺少集中透明的曝光渠道。

**OpenPrice 提供的核心能力：**
- **全网卡网底价实时聚合**：自动聚合主流发卡渠道的 **Gemini、ChatGPT、Claude、Grok、Cursor、Kiro** 等 AI 产品（代充、成品号、家庭组、日抛、rt/at、带质保）以及接码、住宅代理、TG / 谷歌账号等数字服务，价格按低到高客观排序。
- **AI API 中转站透明评测**：按模型系列（Gemini / Claude / GPT / Grok / DeepSeek / Kimi / Qwen / GLM / MiniMax）横向对比各中转站综合倍率、缓存命中率、24 小时平均首 Token 延迟、站方可用性监测与专属优惠码。
- **App Store 官方订阅各区比价**：追踪热门 AI 应用在不同国家/地区 App Store 的官方月付、年付价格与低价区排行，方便自购用户参考。
- **商家与站长免费入驻**：支持**链动小铺、云猫寄售、独角数卡、二次元发卡**等主流系统免开发接入；自建商城可通过标准 **[JSON-LD 接入规范](https://www.openprice.cc/guide/getting-started)** 快速被收录；API 中转站支持直接 [在线提交收录](https://www.openprice.cc/api-compare/apply)。

---

## 技术栈 (Tech Stack)

- **前端框架**：Next.js 16 (React 19), TypeScript, Tailwind CSS, Material UI, Motion
- **部署与边缘缓存**：Cloudflare Workers (OpenNext), Cloudflare R2（报价快照与增量缓存）
- **数据库与鉴权**：Supabase (PostgreSQL, Auth)
- **数据采集与分类引擎**：Python 爬虫工具、规则分类引擎、New API / Sub2API 中转站监测采集器

---

## 快速开始 (Getting Started)

### 环境要求

- Node.js 20.9 或以上
- pnpm（推荐）或 npm
- Python 3.8 或以上（用于运行卡网与 API 中转站采集引擎）

### 1. 克隆项目与安装依赖

```bash
git clone https://github.com/bytedoger/awesome-OpenPrice.git
cd awesome-OpenPrice

pnpm install
```

### 2. 启动本地数据库（或连接已有 Supabase）

确保 Docker 与 Supabase CLI 已安装并运行，执行以下命令可一键启动独立的本地 Supabase 实例（API 端口 `55421`）并导入表结构与示例数据：

```bash
pnpm setup:local
```

调试完成后可用 `supabase stop --workdir supabase/.temp/openprice-dev` 停止并保留本地数据。

如果使用已有的 Supabase 项目，直接复制环境变量模板并填入项目配置即可（空库需先应用 `supabase/public_schema.sql` 与 `supabase/migrations/`）：

```bash
cp -n .env.example .env.development.local
```

### 3. 运行开发环境

```bash
pnpm dev
```

打开 [http://localhost:3000](http://localhost:3000) 即可访问（若端口被占用，可运行 `pnpm dev --hostname 127.0.0.1 --port 3137`）。使用本地数据库时可打开 `/card-products/local-demo` 调试商品详情页。

---

## 贡献

- **提交渠道 / 中转站**：欢迎卡网商家在 [官网首页](https://www.openprice.cc/) 免费提交渠道，或 API 站长在 [申请收录页](https://www.openprice.cc/api-compare/apply) 提交中转站。
- **代码贡献**：欢迎提交 Issue 或 Pull Request 一起改进分类规则、比价体验与数据覆盖。

---

## 免责声明 (Disclaimer)

**本网站/项目仅提供对全网渠道价格的客观聚合展示，不参与任何实际交易，也不对任何第三方产品的质量提供任何担保。**

本项目只是对第三方渠道做收录，任何人都可以自由提交渠道并被平台收录。平台内展示的具体商品**完全按照价格高低进行客观排序**，绝不存在弄虚作假、暗箱操作或故意更改排序的行为。用户在进行购买决策时，需自行仔细甄别，并遵循原商品发布平台的规则与质保条款。所有交易风险由买卖双方自行承担。

---

## 许可证 (License)

本项目采用 **自定义许可协议**。

**允许以下行为：**
- 学习、研究和代码阅读。
- 个人自用和本地部署。
- 内部非商业使用。
- 提交 Issue、Pull Request 和改进建议。

**未经书面授权，不允许：**
- **直接运营或商业化**：将 OpenPrice 或其修改版本作为公开网站、SaaS 平台对外运营，或在项目中接入广告、推广链接（AFF）、付费导流等任何形式的商业变现。
- **竞品化**：利用本项目的代码或核心逻辑，运营与 OpenPrice 定位高度相似的比价、导航、或数据聚合服务。
- **滥用品牌与数据**：使用 OpenPrice 的名称、截图、线上抓取的数据快照或渠道资源用于商业服务。
