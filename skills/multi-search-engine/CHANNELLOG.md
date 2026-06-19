# Multi Search Engine

## 基本信息

- **名称**: multi-search-engine
- **版本**: v3.0.0
- **描述**: 11 个在中国大陆网络下实测可用的搜索引擎，无 API Key、无 cookie 管理
- **更新时间**: 2026-06-18

## 搜索引擎

**中文综合（5）**: Bing CN、Baidu、360、Sogou、Shenma
**中文专项（2）**: WeChat（公众号）、Bilibili（视频）
**国际兜底（4）**: Bing INT、Mojeek、Marginalia、Yandex

> Google / DuckDuckGo / Yahoo / Startpage / Brave / Ecosia / Qwant / WolframAlpha 在中国大陆 webfetch 实测全部失败，已从清单移除。

## 核心功能

- Bing 系高级操作符（site:, "", -, OR）
- 中文综合 + 微信公众号 + B 站视频专项
- 国际英文检索兜底（Bing INT / Mojeek / Marginalia）

## 更新记录

### v3.0.0 (2026-06-18)
- 移除 9 个实测不可用引擎
- 新增 4 个实测可用引擎（Mojeek / Marginalia / Yandex / Bilibili）
- 重写高级搜索 reference 为 Bing-only 语法
- 文档化 Bing INT 短词歧义陷阱和 Mojeek 限流陷阱

### v2.x (2026-02 ~ 2026-04)
- 文档精简、ClawHub 发布

### v1.0.0 (2026-02-04)
- 初始版本：8 个国内搜索引擎

## 使用示例

```javascript
// 中文查询
web_fetch({"url": "https://cn.bing.com/search?q=BERT+%E9%A2%84%E8%AE%AD%E7%BB%83&ensearch=0"})

// 英文查询（用完整短语避免歧义）
web_fetch({"url": "https://cn.bing.com/search?q=cross+encoder+pytorch+sentence-transformers&ensearch=1"})

// 站内搜索
web_fetch({"url": "https://cn.bing.com/search?q=site:github.com+sentence-transformers&ensearch=1"})

// 微信公众号
web_fetch({"url": "https://wx.sogou.com/weixin?type=2&query=BERT"})

// 视频教程
web_fetch({"url": "https://search.bilibili.com/all?keyword=bert"})

// 独立索引兜底
web_fetch({"url": "https://www.mojeek.com/search?q=cross+encoder+pytorch"})
```

MIT License
