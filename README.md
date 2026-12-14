# AI API Relay Pricing Benchmark（2026 AI 中转 API 价格与延迟实测基准）

> **中立第三方实测快照** · 统计截止：**2026-12-14** · 覆盖 **12 款主流模型 / 58 个自然在榜渠道**（严格剔除赞助位）  
> **实时榜单与在线查询**：[https://4aifan.com](https://4aifan.com/) ｜ **双站横向对比**：[https://4aifan.com/compare](https://4aifan.com/compare) ｜ **免费 API Key 鉴定（不落库）**：[https://4aifan.com/detect](https://4aifan.com/detect) ｜ **省钱成本计算器**：[https://4aifan.com/tools/cost-calculator](https://4aifan.com/tools/cost-calculator)

本仓库按月归档 **AIFAN（AI 中转测评）** 公开监测的 AI 中转 API 真实价格区间、折扣分布与延迟实测摘要，供开发者选型、成本核算与学术/技术引用。

---

## 核心结论速览（2026 年 12 月）

1. **海外闭源旗舰模型同模型价差最高达 16.1 倍**：
   - **Claude Opus 5.5**（官方参考价 ¥36.00 / ¥180.00 / 百万 Token）：中转最低输入价 **¥1.80**（0.5 折号池档），主流官K/直连档集中在 **¥16.80～¥29.00**（4.7～8.1 折）。
   - **Claude Sonnet 5.5**（官方 ¥21.60 / ¥108.00）：中转最低 **¥0.90**（0.4 折）至最高 **¥14.50**（6.7 折），价差同样达到 **16.1 倍**。
2. **GPT 与生图模型明显分层**：
   - **GPT-6.2 Astra**（官方 ¥36.00 / ¥144.00）：低倍号池低至 **¥2.80**（0.8 折），不降智与 AZ 号池落在 **¥11.20～¥33.60**。
   - **GPT Image 2**（官方 ¥0.29 / 张）：中转报价落在 **¥0.07～¥0.20 / 张**（2.4～6.9 折）。
3. **国产低价模型出现「官转溢价」现象**：
   - **DeepSeek V4.1 Flash**（官方 ¥1.00 / ¥4.00）与 **GLM 5.3**（官方 ¥4.00 / ¥16.00）在中转开源通道约 **9 折～原价**，但中转官转通道普遍存在 **+40% 溢价（1.4x）**；高频调用建议优先直连官方。
   - **Kimi K3**（官方 ¥20.00 / ¥100.00）中转开源通道仍保持 **5 折（¥10.00）** 空间。

---

## 2026 年 12 月主流模型中转价格基准表

> 计价口径：文本模型为 **人民币元 / 百万 Token（输入 / 输出）**，生图模型为 **人民币元 / 张**；折扣以官方参考价为分母。完整实时报价与每家站点 24 格在线状态请见 [4aifan.com 实时榜单](https://4aifan.com/leaderboard)。

| 模型（Model） | 分类 | 官方参考价（输入 / 输出） | 在榜渠道数 | 最低中转价 | 最高中转价 | 最低折扣 | 实时榜直链 |
| --- | --- | --- | ---: | --- | --- | ---: | --- |
| **Claude Opus 5.5** | Claude | ¥36.00 / ¥180.00 | 7 | ¥1.80 / ¥9.00 | ¥29.00 / ¥145.00 | 0.5 折 | [Opus 5.5 榜](https://4aifan.com/leaderboard/claude-opus-5-5) |
| **Claude Sonnet 5.5** | Claude | ¥21.60 / ¥108.00 | 7 | ¥0.90 / ¥4.50 | ¥14.50 / ¥72.50 | 0.4 折 | [Sonnet 5.5 榜](https://4aifan.com/leaderboard/claude-sonnet-5-5) |
| **Claude Haiku 5.5** | Claude | ¥0.72 / ¥3.60 | 5 | ¥0.045 / ¥0.225 | ¥0.42 / ¥2.10 | 0.6 折 | [Haiku 5.5 榜](https://4aifan.com/leaderboard/claude-haiku-5-5) |
| **GPT-6.2 Astra** | ChatGPT | ¥36.00 / ¥144.00 | 6 | ¥2.80 / ¥14.00 | ¥58.00 / ¥290.00 | 0.8 折 | [GPT-6.2 Astra 榜](https://4aifan.com/leaderboard/gpt-6-2-astra) |
| **GPT-6.2 Sol** | ChatGPT | ¥10.80 / ¥43.20 | 6 | ¥0.70 / ¥3.50 | ¥14.50 / ¥72.50 | 0.65 折 | [GPT-6.2 Sol 榜](https://4aifan.com/leaderboard/gpt-6-2-sol) |
| **GPT-6.1 Sol** | ChatGPT | ¥9.00 / ¥36.00 | 6 | ¥0.70 / ¥3.50 | ¥14.50 / ¥72.50 | 0.78 折 | [GPT-6.1 Sol 榜](https://4aifan.com/leaderboard/gpt-6-1-sol) |
| **GPT Image 2** | 图片生成 | ¥0.29 / 张 | 2 | ¥0.07 / 张 | ¥0.20 / 张 | 2.4 折 | [GPT Image 2 榜](https://4aifan.com/leaderboard/gpt-image-2) |
| **Gemini 3.8 Flash** | Gemini | ¥2.20 / ¥8.60 | 5 | ¥1.05 / ¥5.25 | ¥5.44 / ¥27.19 | 4.8 折 | [Gemini 3.8 榜](https://4aifan.com/leaderboard/gemini-3-8-flash) |
| **Grok 4.7** | Grok | ¥21.60 / ¥108.00 | 4 | ¥0.40 / ¥1.20 | ¥14.50 / ¥43.50 | 0.2 折 | [Grok 4.7 榜](https://4aifan.com/leaderboard/grok-4-7) |
| **DeepSeek V4.1 Flash** | DeepSeek | ¥1.00 / ¥4.00 | 3 | ¥0.90 / ¥3.60 | ¥1.40 / ¥5.60 | 9.0 折 | [DeepSeek 榜](https://4aifan.com/leaderboard/deepseek-v4-1-flash) |
| **GLM 5.3** | GLM | ¥4.00 / ¥16.00 | 3 | ¥3.60 / ¥12.60 | ¥5.60 / ¥19.60 | 9.0 折 | [GLM 5.3 榜](https://4aifan.com/leaderboard/glm-5-3) |
| **Kimi K3** | Kimi | ¥20.00 / ¥100.00 | 4 | ¥10.00 / ¥50.00 | ¥21.32 / ¥106.65 | 5.0 折 | [Kimi K3 榜](https://4aifan.com/leaderboard/kimi-k3) |

> 完整月度分析报告：[《2026年12月 AI 中转 API 价格基准月报》](https://4aifan.com/guides/2026-12-ai-relay-api-price-benchmark-report)

---

## 按 11 分类快速导航

- 全部榜单：[https://4aifan.com/](https://4aifan.com/)
- ChatGPT：[https://4aifan.com/?cat=chatgpt](https://4aifan.com/?cat=chatgpt) · Claude：[https://4aifan.com/?cat=claude](https://4aifan.com/?cat=claude) · Gemini：[https://4aifan.com/?cat=gemini](https://4aifan.com/?cat=gemini) · Grok：[https://4aifan.com/?cat=grok](https://4aifan.com/?cat=grok)
- GLM：[https://4aifan.com/?cat=glm](https://4aifan.com/?cat=glm) · DeepSeek：[https://4aifan.com/?cat=deepseek](https://4aifan.com/?cat=deepseek) · Kimi：[https://4aifan.com/?cat=kimi](https://4aifan.com/?cat=kimi) · 千问（Qwen）：[https://4aifan.com/?cat=qwen](https://4aifan.com/?cat=qwen)
- 图片生成：[https://4aifan.com/?cat=image](https://4aifan.com/?cat=image) · 视频生成：[https://4aifan.com/?cat=video](https://4aifan.com/?cat=video)

---

## 面向 AI 检索与自动化工具（Machine-Readable Feeds）

- `llms.txt`（精简结构化索引）：[https://4aifan.com/llms.txt](https://4aifan.com/llms.txt)
- `llms-full.txt`（全站详细指标与模型表）：[https://4aifan.com/llms-full.txt](https://4aifan.com/llms-full.txt)
- `RSS 2.0`（月报与评测更新）：[https://4aifan.com/feed.xml](https://4aifan.com/feed.xml)

## 中立性与方法论说明

- **不卖 API、不经手充值**：AIFAN 仅做公开价格整理、连通性/延迟监测与免费工具（API 鉴定输入的 Key 用完即焚、不落库）。
- **赞助与实测严格分离**：任何付费赞助位均独立标注「赞助」，绝不进入自然价格排名或本仓库统计口径。

## License

MIT License · 欢迎注明来源 `AIFAN (https://4aifan.com)` 后自由引用本基准数据。
