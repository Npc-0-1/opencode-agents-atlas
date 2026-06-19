---
name: "multi-search-engine"
description: "Multi search engine integration for web search via webfetch. 11 engines verified usable in China-mainland network: 7 CN engines (Bing CN/Bing INT/Baidu/360/Sogou/WeChat/Shenma) + 1 CN video search (Bilibili) + 3 independent global fallbacks (Mojeek/Marginalia/Yandex). No API keys, no cookies."
---

# Multi Search Engine

通过 webfetch 直接拉取搜索结果页，无 API Key、无 cookie 管理。所有引擎在中国大陆网络下实测可用。

## 引擎清单

### 中文综合（5）
- **Bing CN**: `https://cn.bing.com/search?q={keyword}&ensearch=0` — 首选，结果干净，噪声最少
- **Baidu**: `https://www.baidu.com/s?wd={keyword}` — 含热搜/广告，需过滤噪声
- **360**: `https://www.so.com/s?q={keyword}` — 模板/热榜噪声重
- **Sogou**: `https://sogou.com/web?query={keyword}` — 含 AI 总结
- **Shenma**: `https://m.sm.cn/s?q={keyword}` — UC/夸克系移动端

### 中文专项（2）
- **WeChat**: `https://wx.sogou.com/weixin?type=2&query={keyword}` — 微信公众号文章
- **Bilibili**: `https://search.bilibili.com/all?keyword={keyword}` — 技术视频/教程

### 国际兜底（3，独立索引）
- **Bing INT**: `https://cn.bing.com/search?q={keyword}&ensearch=1` — 同 cn.bing.com 加 `ensearch=1`，是中国大陆拿英文国际结果的首选兜底（W3Schools / GeeksforGeeks / Real Python 等）
- **Mojeek**: `https://www.mojeek.com/search?q={keyword}` — 独立爬虫索引，英文检索备选
- **Marginalia**: `https://search.marginalia.nu/search?query={keyword}` — 独立爬虫，专门挖小众技术博客/学术/独立网站
- **Yandex**: `https://yandex.com/search/?text={keyword}` — 二级兜底；输出夹大量 JS/俄语 UI 数据，提取需过滤

> Google / DuckDuckGo / Yahoo / Startpage / Brave / Ecosia / Qwant / WolframAlpha 在中国大陆 webfetch 直连均失败（Transport error），已从清单移除。如有代理环境，可手工拼 URL 使用。

## 推荐路径

| 任务类型 | 首选 | 备选 |
|----------|------|------|
| 中文通用查询 | Bing CN | Sogou |
| 中文技术/教程 | Bing CN | Sogou + Bilibili（视频） |
| 中文公众号文章 | WeChat | — |
| 英文技术/官方文档 | Bing INT | Mojeek |
| 小众/独立技术博客 | Marginalia | Mojeek |
| 国际新闻/学术 | Bing INT | Yandex |
| 视频教程 | Bilibili | — |

并发策略：先用首选拿 1-2 个引擎结果，结果不足或需要交叉验证时再补 1-2 个备选；不要无脑铺开 11 个。

## 工作流

1. **语言判断**：中文查询走中文综合 + 专项；英文查询走 Bing INT + Mojeek。
2. **节流**：批量请求间隔 1-2 秒，单次并发不超过 3-4 个。
3. **失败处理**：webfetch 出 Transport error / 403 / 超时时直接换备选引擎，不重试同一引擎（webfetch 不暴露 cookie 控制，重试也无效）。
4. **结果聚合**：去重、去广告、去热搜栏，保留标题/摘要/链接核心字段。

## 高级操作符（Bing CN / Bing INT 实测有效）

| 操作符 | 示例 |
|--------|------|
| `site:` | `site:github.com python nlp` |
| `""` | `"sentence transformers"` |
| `-` | `python -snake` |
| `OR` | `bert OR roberta` |

> ⚠️ **Bing INT 短词歧义陷阱**：对 `hard negative mining` `cross encoder` 这类短英文技术词组会触发词典歧义识别（hard / cross 被当独立单词查词典），即使加 `""` 和 `site:` 也无法绕过。规避：加技术上下文词（如 `triplet loss`）或改用 Mojeek。详见 references/advanced-search.md §6。
>
> ⚠️ **filetype: 实测不稳定**，建议改在 query 加 `pdf` 关键词或直接 `site:arxiv.org`。
>
> ⚠️ **Bing 垂类（图片/视频/新闻）URL 在 webfetch 下全部跳首页不可用**，视频改走 Bilibili。
>
> ⚠️ **Mojeek 不要用 `site:` 和 `-`**：实测前者超时、后者触发 403 限流；直接堆关键词反而精准。

## 快速示例

```javascript
// 中文综合
web_fetch({"url": "https://cn.bing.com/search?q=BERT+%E9%A2%84%E8%AE%AD%E7%BB%83+%E5%8E%9F%E7%90%86&ensearch=0"})

// 英文国际兜底（用完整短语，避免短词歧义）
web_fetch({"url": "https://cn.bing.com/search?q=cross+encoder+pytorch+sentence-transformers&ensearch=1"})

// GitHub 站内
web_fetch({"url": "https://cn.bing.com/search?q=site:github.com+sentence-transformers&ensearch=1"})

// 微信公众号
web_fetch({"url": "https://wx.sogou.com/weixin?type=2&query=BERT+%E9%A2%84%E8%AE%AD%E7%BB%83"})

// B 站视频教程
web_fetch({"url": "https://search.bilibili.com/all?keyword=bert"})

// 独立索引兜底（短英文技术词组比 Bing INT 更精准）
web_fetch({"url": "https://www.mojeek.com/search?q=cross+encoder+pytorch"})
web_fetch({"url": "https://search.marginalia.nu/search?query=python+tutorial"})
```

## 已知限制

- **noscript / JS 渲染依赖**：知乎、CSDN、掘金、Stack Overflow、Kagi、DuckDuckGo lite、GitHub 站内搜索均无法通过 webfetch 拿到结果（403 / 超时 / 空壳）；如需访问，请直接 fetch 已知 URL，不走站内搜索。
- **WolframAlpha**：网页版结果靠 JS 渲染，公开 API 需 appid，已从清单移除。数学/单位换算建议改用代码或本地工具。
- **Yandex 输出噪声**：返回页面包含大量编码后的 JS state 数据，agent 提取时只取 `<title>` 后的纯文本部分。
- **Baidu / 360 输出噪声**：含大量"相关搜索""热搜榜""广告位"，提取时按关键词去除。

## Documentation

- `references/advanced-search.md` — Bing 高级搜索参数与示例

## Security & Privacy

- 无 API Key、无 auth、无 cookie 持久化
- 所有请求走 webfetch 直接 GET，不写本地文件、不传输用户数据
- 遵守目标站点 ToS，单查询不要批量爬取

## License

MIT
