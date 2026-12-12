# Maldives Island Finder · 马尔代夫选岛器

**Find your Maldives island match — 36 resorts compared, free and open source.**


## Why this exists

In the Maldives, one island equals one resort. Once you board the seaplane, there is no turning back.

When you are investing significant money — and your scarcest asset, time — into a milestone journey, relying on glossy resort marketing is a gamble. Maldives Island Finder is a private, client-side decision tool built for discerning travellers: no accounts, no tracking, no sponsored bias. Just structured data across 36 resorts, so you can filter by transfer logistics, snorkelling quality, and privacy before you commit.

🌊 **[Try the live demo →](https://nguyenphuongtrinh38370-hash.github.io/maldives-island-finder/)**（开启 GitHub Pages 后生效）

## What it is

A free, client-side island picker for the Maldives. No account, no tracking, no backend — open `index.html` in a browser and it just works.

- **36 resorts** with real data: price range, transfer type (seaplane / speedboat / domestic flight), snorkelling quality, meal plans, and ratings
- **Search + 6 filters**: budget, snorkelling, transfer, occasion tag (honeymoon, families, first-timers…), meal plan, and sort by price
- **Bilingual EN / 中文** — switch language anytime; filters work identically in both languages
- **Island detail view** with a 5-night example budget, what's included, and booking links
- **Zero-trace**: runs 100% in your browser using local HTML/JS. No data ever leaves your device.
- **Honest data**: prices are reference ranges (last checked 2026-11-06), not live quotes. Always confirm with the resort or your agent before booking — seaplane transfers only run in daylight, and a missed flight can mean an extra overnight stay.

## Who it's for

Honeymooners, first-timers, and anyone planning a Maldives trip where getting the island right matters more than getting it booked fast. The wrong island can't be fixed after arrival — this tool exists so the decision happens before the seaplane, not after.

## Use it

**Option 1 — use the hosted version:** open the [live demo](https://nguyenphuongtrinh38370-hash.github.io/maldives-island-finder/). Free to use.

**Option 2 — run it yourself:** download this repo and open `index.html`, or deploy it to GitHub Pages / Netlify / any static host. No build step, no database, no server.

**Option 3 — support the project:** prefer a ready-to-go hosted link without touching code? The hosted edition is available ($19.90 via Ko-fi and Gumroad, Islands & Snow). Or fork the repo and run it locally forever, free.

## Customise it

Everything lives in the single `index.html` file — edit the `ISLANDS` array to update prices, add a resort, or change a tag. Prices are reference ranges: if you re-price an island, update its `price`, `priceLabel`, and `price5` (5-night example) together, and don't extend `priceValidUntil` without a fresh quote.

## A note on booking links

The comparison data is objective. Booking links included in the tool route through standard travel partner networks. If you choose to fork and self-host this repository, please update the affiliate parameters (`aid=146648`) to your own, or remove them entirely.

## Contributing

Issues and pull requests are welcome — especially price updates with a source, new resorts, and translations.

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, build on it.

---

## 中文简介

马尔代夫“一岛一酒店”，行程一旦开启便无法更改。这是一个专为高端旅行者设计的纯前端选岛决策工具：无广告、不收集隐私、无后端。涵盖 36 个度假岛的真实预算区间、浮潜评级、接驳方式（水飞／快艇／内飞）及私密性标签。价格最后核对于 2026-11-06，重大决策前请务必以度假村或专属顾问的最终确认函为准。

- 在线试用：[点这里](https://nguyenphuongtrinh38370-hash.github.io/maldives-island-finder/)
- 自己部署：下载后直接打开 `index.html`，或放到 GitHub Pages / Netlify，无需后端
- 完整托管版为付费产品（$19.90，Ko-fi / Gumroad，Islands & Snow）；代码开源，自部署免费
