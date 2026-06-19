# Changelog

## v3.0.0 (2026-06-18)
- **BREAKING**: Removed 9 unusable engines after live testing on China-mainland network:
  - Google / Google HK / DuckDuckGo / Yahoo / Startpage / Brave / Ecosia / Qwant — all Transport error via webfetch
  - WolframAlpha — web page renders results via JS (empty body); public API requires appid
- Added 4 verified-working engines: Mojeek, Marginalia, Yandex, Bilibili
- Removed cookie management section (webfetch does not expose cookie store; "auto retry with fresh cookies" was non-functional)
- Removed DuckDuckGo Bangs section
- Rewrote advanced search reference with Bing-only operators (Google `tbs=qdr:*`, `tbm=*`, `lr=`, `cr=` removed — Bing does not support them)
- Documented Bing INT short-word disambiguation trap (e.g. `hard negative mining` falsely matched as `hard` dictionary entry)
- Documented Mojeek limitations (`site:` times out, `-` triggers 403)
- Documented that Bing vertical search URLs (images/news/videos) all redirect to homepage under webfetch

## v2.1.0 (2026-04-11)
- Version bump to 2.1.0

## v2.0.1 (2026-02-06)
- Simplified documentation
- Removed gov-related content
- Optimized for ClawHub publishing

## v2.0.0 (2026-02-06)
- Added 9 international search engines
- Enhanced advanced search capabilities
- Added DuckDuckGo Bangs support
- Added WolframAlpha knowledge queries

## v1.0.0 (2026-02-04)
- Initial release with 8 domestic search engines
