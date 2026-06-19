## Description: <br>
Multi search engine integration with 11 engines verified usable in China-mainland network (7 CN + 1 CN video + 3 independent global fallbacks). Supports Bing advanced search operators, site search, and WeChat/Bilibili specialty search. No API keys required. <br>

This skill is ready for commercial/non-commercial use. <br>

## Publisher: <br>
[gpyangyoujun](https://clawhub.ai/user/gpyangyoujun) <br>

### License/Terms of Use: <br>
MIT-0 <br>


## Use Case: <br>
Developers and agents use this skill to route Chinese and international search queries across multiple public search engines verified working in mainland-China network, apply Bing-style search operators, and aggregate results into a concise search report. <br>

### Deployment Geography for Use: <br>
China-mainland network (primary); other regions may have additional engines available but this skill only ships verified-usable ones. <br>

## Known Risks and Mitigations: <br>
Risk: Search terms and request metadata are sent to selected third-party search engines. <br>
Mitigation: Avoid secrets, credentials, confidential business topics, regulated data, and highly sensitive personal searches. <br>
Risk: Bing INT triggers dictionary disambiguation on short technical terms (e.g. `hard`, `cross`), distorting results. <br>
Mitigation: Use full multi-word phrases or fall back to Mojeek for short technical terms. See references/advanced-search.md §6. <br>
Risk: Mojeek rate-limits `site:` and `-` operators (timeout / 403). <br>
Mitigation: Use bare keyword stacking instead of advanced operators on Mojeek. <br>


## Reference(s): <br>
- [Bing Advanced Search Guide](references/advanced-search.md) <br>
- [ClawHub Skill Page](https://clawhub.ai/gpyangyoujun/multi-search-engine) <br>


## Skill Output: <br>
**Output Type(s):** [text, markdown, code, guidance] <br>
**Output Format:** [Markdown with inline web_fetch examples and summarized search results] <br>
**Output Parameters:** [1D] <br>
**Other Properties Related to Output:** [Routes queries to selected third-party search engines via webfetch GET; no cookies, no API keys, no auth.] <br>

## Skill Version(s): <br>
3.0.0 <br>

## Ethical Considerations: <br>
Users should evaluate whether this skill is appropriate for their environment, review any generated or modified files before relying on them, and apply their organization's safety, security, and compliance requirements before deployment. <br>
