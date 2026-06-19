# Bing 高级搜索指南（cn.bing.com）

适用于 Bing CN（`ensearch=0`）和 Bing INT（`ensearch=1`）。所有示例均在中国大陆 webfetch 实测有效。

## 1. 基础操作符

| 操作符 | 功能 | 示例 |
|--------|------|------|
| `""` | 精确匹配短语 | `"cross encoder"` |
| `-` | 排除关键词 | `python -snake` |
| `OR` | 或运算（必须大写） | `bert OR roberta` |
| `()` | 分组 | `(bert OR roberta) finetune` |
| `+` | 强制包含 | `+pytorch lightning` |

## 2. 站点与文件搜索

| 操作符 | 实测状态 | 示例 | 说明 |
|--------|---------|------|------|
| `site:` | ✅ 稳定 | `site:github.com sentence-transformers` | 站内搜索，最可靠 |
| `intitle:` | ✅ 稳定 | `intitle:"cross encoder"` | 标题包含 |
| `inurl:` | ⚠️ 部分 | `inurl:tutorial python` | 部分 query 触发歧义 |
| `inbody:` | ⚠️ 部分 | `inbody:"hard negative"` | 同上 |
| `filetype:` / `ext:` | ⚠️ 不稳定 | `filetype:pdf bert pretraining` | 短词组 query 下常被忽略，详见 §7 |
| `url:` | ⚠️ 部分 | `url:huggingface.co/docs` | 不如 `site:` 可靠 |

**最可靠的组合**：`site:` + 完整短语关键词，避免单独使用 `filetype:` `inurl:` `inbody:`。

## 3. CN / INT 切换

cn.bing.com 同一域名下通过 `ensearch` 参数切换语言：

| URL | 模式 |
|-----|------|
| `https://cn.bing.com/search?q={kw}&ensearch=0` | 中文结果优先（Bing CN） |
| `https://cn.bing.com/search?q={kw}&ensearch=1` | 国际英文结果（Bing INT） |

实测对比（query=`python tutorial`）：
- `ensearch=0` 返回 runoob、菜鸟教程、廖雪峰等中文站点
- `ensearch=1` 返回 W3Schools、GeeksforGeeks、Real Python、Python.org 等英文站点

## 4. 分页

| 参数 | 含义 | 示例 |
|------|------|------|
| `first=11` | 第 2 页（每页 10 条，从第 11 条开始） | `&first=11` |
| `first=21` | 第 3 页 | `&first=21` |

## 5. 实战示例（实测有效）

```javascript
// 中文查询：BERT 预训练原理
web_fetch({"url": "https://cn.bing.com/search?q=BERT+%E9%A2%84%E8%AE%AD%E7%BB%83+%E5%8E%9F%E7%90%86&ensearch=0"})

// 英文查询：完整短语 + 站内（推荐写法）
web_fetch({"url": "https://cn.bing.com/search?q=cross+encoder+pytorch+sentence-transformers&ensearch=1"})

// GitHub 站内（site: 在 ensearch=1 下实测可用）
web_fetch({"url": "https://cn.bing.com/search?q=site:github.com+sentence-transformers&ensearch=1"})

// HuggingFace 文档站内
web_fetch({"url": "https://cn.bing.com/search?q=site:huggingface.co+cross-encoder&ensearch=1"})

// 排除噪声词
web_fetch({"url": "https://cn.bing.com/search?q=python+%E6%95%99%E7%A8%8B+-%E5%B9%BF%E5%91%8A&ensearch=0"})

// 翻页
web_fetch({"url": "https://cn.bing.com/search?q=python&ensearch=0&first=11"})
```

## 6. ⚠️ Bing 短词歧义陷阱（重要）

cn.bing.com 在 `ensearch=1` 模式下，对**学术性短英文词组**（如 `hard negative mining`、`cross encoder`、`positive pair`）会触发**词典歧义识别**，把 `hard` `cross` 等词当独立单词去查 Merriam-Webster / Cambridge / 百度百科等词典站，导致结果完全失真，**即便加 `""` 精确匹配和 `site:` 限定也无法绕过**。

**规避方案**（按可靠性排序）：
1. **加技术上下文词**：`hard negative mining triplet loss` ✅ / `hard negative mining` ❌
2. **改用 Mojeek**：Mojeek 不做语义歧义识别，对短英文技术词组反而更精准
3. **加 site: arxiv.org / huggingface.co / github.com** 配合上下文词
4. **完全避免单 word + 修饰**结构，直接写完整术语 `hard-negative-mining`（连字符）

实测对比（query=`hard negative mining filetype:pdf`）：
- Bing INT → 全部是 hard 词典释义，filetype 失效
- Mojeek → Stack Overflow / GitHub / PyTorch 论坛精确命中

## 7. 不可用 / 已弃用参数

以下 Google 风格参数 Bing **不支持**，传入会被忽略或报错：

| Google 参数 | 状态 | 替代方案 |
|-------------|------|----------|
| `tbs=qdr:w` 时间过滤 | ❌ 不支持 | 在 query 里加年份关键词 `2025` `2024` |
| `tbm=isch/nws/vid` 垂类 | ❌ 不支持 | webfetch 拉 Bing 垂类 URL 实测会跳首页，**Bing 垂类不可用** |
| `lr=lang_zh-CN` | ❌ 不支持 | 用 `ensearch=0/1` |
| `gl=us` `cr=country*` | ❌ 不支持 | 用 `cc=us`（webfetch 实测效果不稳定） |
| `cache:` `related:` `info:` | ❌ Bing 无对应能力 | — |
| `filetype:pdf` | ⚠️ 实测效果不稳定 | 改在 query 加 `pdf` 关键词或直接 site:arxiv.org |

> **Bing 垂类搜索（图片/视频/新闻/学术/词典）实测在 webfetch 下全部跳到 Bing 首页，不可用**。视频教程改走 `search.bilibili.com`，新闻改走 `cn.bing.com/search?q=xxx+%E6%96%B0%E9%97%BB`（在 query 里加"新闻"关键词）。

## 8. 中文综合引擎对照

非 Bing 系的中文引擎高级语法支持参差不齐，实测可用最小集：

| 引擎 | site: | filetype: | "" 精确 | - 排除 |
|------|-------|-----------|---------|--------|
| Baidu | ✅ | ✅ | ✅ | ✅ |
| 360 | ✅ | ⚠️ 部分 | ✅ | ✅ |
| Sogou | ⚠️ 部分 | ❌ | ✅ | ✅ |
| WeChat (Sogou) | ❌ | ❌ | ✅ | ❌ |
| Shenma | ❌ | ❌ | ✅ | ⚠️ |
| Bilibili | ❌（关键词搜索） | ❌ | ❌ | ❌ |

需要严格高级语法时优先用 Bing 系。

## 9. 独立国际引擎语法

| 引擎 | 实测可用语法 | 备注 |
|------|--------------|------|
| Mojeek | 裸 query；空格分词；多词 AND | `site:` 实测超时；`-` 实测 403；不要用高级语法，直接堆关键词 |
| Marginalia | 裸 query；UI 端 filter（Blogs/Academia/Forums/Wikis 等） | URL 参数无标准化高级语法 |
| Yandex | `site:` `""` `-` | 输出含大量 JS 数据，提取困难 |

**Mojeek 关键提示**：实测对短英文技术词组的精准度优于 Bing INT（不触发歧义识别），但**不要用 `site:` 和 `-` 操作符**，会触发超时或 403 限流。直接堆相关关键词反而效果更好。

```javascript
// Mojeek 推荐写法（堆关键词，不用高级语法）
web_fetch({"url": "https://www.mojeek.com/search?q=cross+encoder+pytorch+sentence-transformers"})

// Marginalia 关键词检索
web_fetch({"url": "https://search.marginalia.nu/search?query=python+tutorial"})
```
