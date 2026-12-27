# PayPay Local Gift Vouchers (Tokyo, Chiba, Saitama & Kanagawa) × Michelin Guide, Tabelog Award 2026 & 百名店

Deduplicated, branch- and address-verified cross-match of all **82 participating municipalities** on [PayPay Local Gift Vouchers (`ふるさと納税` PayPay商品券)](https://paypay.ne.jp/guide/gift-vouchers-local/) across **Tokyo (20)**, **Chiba (25)**, **Saitama (20)**, and **Kanagawa (17)** against:

- **Michelin Guide Tokyo 2026** (3 Stars, 2 Stars, 1 Star, Green Star, Bib Gourmand, Selected — *note: no active Michelin Guide restaurant edition covers Chiba, Saitama, or Kanagawa*)
- **The Tabelog Award 2026** (Gold, Silver, Bronze, Chefs' Gold)
- **Tabelog Category-Specific 百名店** (latest edition across all relevant Tokyo/East/Prefecture/Nationwide categories)

**Verification Date:** December 12, 2026 (PayPay master snapshot `2026-11-27`)

## Summary

| Prefecture | Participating Municipalities | PayPay Restaurants | Verified Matches | Michelin Guide 2026 | Tabelog Award 2026 | 百名店 | Report |
|---|---:|---:|---:|---:|---:|---:|---|
| **東京都 (Tokyo)** | 20 (9 wards + 11 cities) | 12,242 | **98** | 30 | 7 | 78 | [tokyo.md](./tokyo.md) |
| **千葉県 (Chiba)** | 25 | 1,660 | **11** | 0 *(no active edition)* | 0 | 11 | [chiba_saitama_kanagawa.md](./chiba_saitama_kanagawa.md#%E5%8D%83%E8%91%89%E7%9C%8C-11-verified-across-7-of-25-participating-municipalities) |
| **埼玉県 (Saitama)** | 20 | 1,818 | **18** | 0 *(no active edition)* | 1 | 18 | [chiba_saitama_kanagawa.md](./chiba_saitama_kanagawa.md#%E5%9F%BC%E7%8E%89%E7%9C%8C-18-verified-across-8-of-20-participating-municipalities) |
| **神奈川県 (Kanagawa)** | 17 | 2,015 | **21** | 0 *(no active edition)* | 0 | 21 | [chiba_saitama_kanagawa.md](./chiba_saitama_kanagawa.md#%E7%A5%9E%E5%A5%88%E5%B7%9D%E7%9C%8C-21-verified-across-8-of-17-participating-municipalities) |
| **Total** | **82** | **17,735** | **148** | **30** | **8** | **128** | — |

## Repository Contents

- **[tokyo.md](./tokyo.md)** — Full Tokyo report (all 20 municipalities, 98 verified restaurants, source links, and coverage/limitations)
- **[chiba_saitama_kanagawa.md](./chiba_saitama_kanagawa.md)** — Full Chiba, Saitama & Kanagawa report (all 62 municipalities, 50 verified restaurants, source links, and coverage/limitations)
- **[data/all_kanto_verified.csv](./data/all_kanto_verified.csv)** — Combined Excel-friendly UTF-8 CSV of all **148** verified restaurants
- **[data/tokyo_verified.json](./data/tokyo_verified.json)** — Structured JSON for Tokyo (98 restaurants)
- **[data/chiba_saitama_kanagawa_verified.json](./data/chiba_saitama_kanagawa_verified.json)** — Structured JSON for Chiba, Saitama & Kanagawa (50 restaurants)

## Practical Notes

- PayPay local gift vouchers (`ふるさと納税`) are **strictly municipal-specific** (e.g., a 渋谷区 voucher can only be used at participating 渋谷区 merchants) and subject to `地場産品基準` and expiration dates.
- Always confirm live voucher acceptance in the PayPay app (`近くのおトク` → `My商品券`) before visiting; see each report's **Coverage, Verification Methodology & Limitations** section for flagged edge cases (e.g., `Ramen FeeL` in 青梅市 marked `【閉店】` on Tabelog, `マダム・トキ` registered under its affiliated patisserie `ラ コロンバ マダムトキ店`, and 7 bakeries/patisseries/gelaterias listed under PayPay's `services` / `その他` tab).
