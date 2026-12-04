# Swiftproxy residential proxy review: what $0.70/GB actually costs, how the static ISP plan compares, and when to skip it (full plan table)

Swiftproxy is a residential and ISP proxy seller run by Mescent Network Inc., Limited in Hong Kong, and the $0.70/GB figure on its homepage is the 10 TB price. The smallest plan is 5 GB for $15, which works out to $3.00/GB, and residential traffic stays on your balance until you spend it. Buy it if you want a large rotating pool with sticky sessions and no monthly commitment. Skip it if you need mobile or datacenter IPs, a published refund window, or a provider with more than two years of history.

Below is the price ladder behind the headline number, the static ISP complaints that show up in the company's own review page, and the two performance figures Swiftproxy publishes that nobody has independently verified.

> **The short version.** Start on the per-GB residential plan: 5 GB for $15 is the cheapest way in, and unused traffic doesn't expire, so a test pack isn't money thrown away. Move to static ISP at $6.00 per IP per month only when a task needs the same IP across days. The unlimited tier is quote-only and subject to a fair-use check, so it's a sales conversation rather than a checkout button.

👉 [See the current per-GB residential plans](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO)

## Every Swiftproxy plan and price in one table

Swiftproxy sells three billing models: residential by the gigabyte, static ISP by the IP, and unlimited residential by bandwidth. There is also a YouTube-focused proxy line for video data collection. Nothing else — no datacenter pool, no mobile pool, no managed scraping or unblocker API.

The figures below come from copies of the official pricing pages captured in August 2026 (residential) and April 2026 (static), because the live site blocks automated checks. Confirm the numbers on the page before paying; the $0.70/GB entry rate and the $6.00 static starting price are the two figures that independent write-ups agree on.

| Plan | What you get | Price | Billing | Get it |
| --- | --- | --- | --- | --- |
| Residential 5 GB | 5 GB rotating residential, non-expiring | $3.00/GB ($15 total) | One-time | [5 GB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Residential 25 GB | 25 GB, non-expiring | $2.70/GB ($67.50) | One-time | [25 GB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Residential 50 GB | 50 GB, non-expiring | $2.50/GB ($125) | One-time | [50 GB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Residential 100 GB | 100 GB, non-expiring | $2.20/GB ($220) | One-time | [100 GB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Residential 350 GB | 350 GB plus 50 GB bonus | $1.80/GB ($630; about $1.58/GB with the bonus) | One-time | [350 GB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Residential 1 TB | 1,000 GB, non-expiring | $1.20/GB ($1,200) | One-time | [1 TB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Residential 5 TB | 5,000 GB, non-expiring | $0.90/GB ($4,500) | One-time | [5 TB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Residential 10 TB | 10,000 GB, non-expiring | $0.70/GB ($7,000) | One-time | [10 TB pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO) |
| Static residential / ISP | 1 dedicated IP, unlimited traffic | From $6.00/IP, up to $12 in some locations | Per 30 days | [ISP plans](https://www.swiftproxy.net/pricing/static-residential-proxies?code=YB8X0WRHO) |
| Unlimited residential | Unmetered traffic, quote only, fair-use review | Priced by bandwidth, contact sales | Custom | [Unlimited quote](https://www.swiftproxy.net/pricing/unlimited-residential-proxies?code=YB8X0WRHO) |

Two details the table can't hold. Static ISP is not a flat $6 everywhere: the archived price list shows $6.00 in most locations including all US, UK and Canada slots, $9.00 in parts of Japan, Hong Kong, Taiwan, Vietnam, Indonesia, India, Malaysia, Thailand and Mexico, $11.00 in parts of Germany, France, Korea and Mexico, and $12.00 in one Brazil location. And the smaller residential packs display crossed-out reference prices (a $55 "original" against the 5 GB pack) that mean nothing; the number you pay is the one in the third column.

## Where $0.70/GB actually starts

Most reviews quote $0.70/GB as if it were the price. It's the price of a $7,000 order. A team buying 50 GB a month pays $2.50/GB, and a team buying 100 GB pays $2.20/GB, which is roughly three times the headline rate. The curve only bends hard past 1 TB: $1.20/GB at 1 TB, $0.90/GB at 5 TB, and then the advertised $0.70/GB at 10 TB.

This matters because "try small, scale later" usually costs you money twice. Here it doesn't. Traffic on the residential plans never expires, so a 5 GB pack bought for testing keeps its full value until you burn it, and if you later move to a volume tier you're paying for new gigabytes, not repurchasing the old ones. The $3.00/GB entry rate is a premium on the first 5 GB, not a penalty on the whole account.

For reference, one reseller lists Swiftproxy from about $1.15/GB. That's above the official 10 TB rate and below the official 5 GB rate, so the reseller channel is worth considering only if you specifically want to compare several providers inside one dashboard.

## The 80M IP pool and the 99.89% success rate are Swiftproxy's own numbers

Swiftproxy advertises 80M+ residential IPs across 195+ countries with a 99.89% success and uptime figure, plus real-time blacklist monitoring added in 2026. All of that is marketing copy. No auditor has checked the pool size, and a success rate is only meaningful against a specific target site with a specific scraping pattern.

Third-party numbers exist but are thin. One benchmark page lists 97.5% success and a 0.9-second P95 latency for rotating residential, and in the same breath says the provider hasn't been lab-tested. Treat 97.5% as directional and your own 24-hour test as the real answer.

One discrepancy worth knowing: an aggregator that checked both the marketing site and the documentation reports the docs quoting 9M+ residential IPs against 80M+ on the homepage. The two figures may describe different pools, but it's a reason to verify coverage on the countries and ASNs you actually need rather than trusting the big number.

What is documented: country, state and city targeting at no extra cost (third-party reviews put the city and state count above 2,000), sticky sessions up to about 180 minutes, endpoint creation, sub-accounts, IP whitelisting alongside username and password auth. Static ISP is a much smaller footprint, cited at 30+ countries and around 475,000 IPs.

## Static ISP at $6 per IP: when it beats per-GB pricing

The static plan gives you one dedicated IP for 30 days with unlimited traffic, so the comparison isn't per gigabyte at all. It's $6.00 against whatever rotating traffic you'd burn to keep the same identity.

Put a number on it. At the entry rate of $3.00/GB, $6.00 buys 2 GB of rotating traffic. At the 10 TB rate of $0.70/GB, the same $6.00 buys about 8.6 GB. If your task moves less than that in a month and doesn't care which IP it exits from, rotating is cheaper and simpler. If the task needs the same IP across days — account login flows, multi-step checkouts, ad account management, anything where a new IP looks like a new device — the per-IP plan is the only one that does the job, and the $6 is not really comparable to bandwidth pricing.

Shoppers who only need cheap static IPs should price dedicated ISP specialists before committing here. Reviewers consistently describe Swiftproxy's ISP rate as on the expensive side, and the location surcharges push it further.

## What the nine Trustpilot reviews actually say

The company's Trustpilot page carries a **3.1 out of 5** score from **9 reviews**, five of them written in the last 12 months. Trustpilot also flags that the company hasn't invited customers to review recently, so the sample may not represent the customer base at all, and that it replied to **33% of negative reviews**, typically within 48 hours.

The positives are specific enough to be credible. One reviewer in August 2026 praised clear documentation, low prices and easy account setup compared with residential providers charging more. Another, writing in January 2025 after a year of web scraping and social media work, mentioned per-country coverage, configurable rotation and sticky sessions, a usable API dashboard, and fast answers on Telegram.

The negatives are the ones to plan around. In April 2026 a reviewer wrote that Swiftproxy "sells Datacenter proxies as ISP" and that support read messages without replying. In December 2024 another reported that several static residential IPs returned inconsistent browser fingerprints on Pixelscan and at least a medium fraud score on Scamalytics, with repeated requests for a replacement or refund ignored.

You can't generalize from nine reviews. You can act on the pattern: the complaints cluster on static ISP quality, not on the rotating pool. If you buy static IPs here, check each one through a fingerprint and fraud-score tool the day it's delivered rather than after a month of failed sessions.

## Protocols, sessions and integrations

HTTP, HTTPS and SOCKS5 are all supported, which covers the usual scraping frameworks and automation stacks. Rotating and sticky modes are both available, with sticky sessions running up to roughly 180 minutes. Geo-targeting goes down to city and state level. Authentication works by username and password or by IP whitelist, and there's a management dashboard for rotation rules, endpoints and sub-accounts, with developer docs and code samples.

If your workflow runs through an antidetect browser, the documented integrations are AdsPower, Dolphin{Anty}, BitBrowser, Incogniton and Hidemium. Payment options include crypto (USDT, BTC, ETH), PayPal, Google Pay and cards, with regional methods such as Alipay HK and WeChat HK reported by third parties. The site occasionally puts PayPal into a maintenance window, so have a card or crypto ready if you're buying at an awkward hour.

Support is 24/7 live chat plus email. Third-party reviews mention Telegram and WhatsApp as well.

The refund position is the least friendly part of the whole package. Swiftproxy's own FAQ states that it does not offer refunds once the proxy has been used. For static ISP, if the assigned IP doesn't match what you purchased, support will swap the address. A free trial exists for new accounts, but you have to contact support to have it activated, and the docs don't state how much traffic it includes. The widely repeated "500 MB trial" figure comes from third-party write-ups, not from Swiftproxy's documentation.

👉 [Start on the 5 GB residential pack while you test](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO)

## Who should not buy Swiftproxy

Four groups should look elsewhere, and it's cheaper to know that now than after a top-up.

Anyone who needs **mobile 4G/5G proxies** — there is no mobile product. Anyone who needs **datacenter IPs** for cheap throughput — none sold. Anyone who wants **one vendor for scraping end to end**, including a SERP API or an unblocker — Swiftproxy sells raw proxy access and leaves the scraping layer to you. And anyone whose procurement requires a **documented refund window or formal compliance paperwork** — the refund policy is "no refunds once used", and enterprise compliance documents aren't publicly advertised.

The company also launched around late 2023, so there are roughly two years of operating history to look at. That's not disqualifying for a $15 test, but it is a reason to keep the first order small and to avoid prepaying for 10 TB until your own success-rate numbers justify it.

## Before you pay: a five-minute checklist

1. **Ask support to activate the free trial first.** It's request-based, and the docs don't publish a size, so confirm what you're getting before you spend anything.
2. **Buy the 5 GB pack, not a bigger one.** Run your real targets for 24 to 48 hours and measure success rate and latency yourself. Nothing in the marketing material substitutes for that.
3. **Test both HTTP and SOCKS5 endpoints**, and hold one sticky session close to the 180-minute limit to see whether it survives.
4. **Check geo-accuracy on the countries and cities you actually target**, not just the ones in the demo dashboard.
5. **For static ISP, score each IP on delivery** with a fingerprint checker and a fraud-score tool, and use the documented swap if the address doesn't match your order or the score is bad.
6. **Confirm the location price** before checkout — $6.00 is the common rate, but $9 to $12 applies in parts of Asia, Europe and Brazil.

The choice comes down to workload shape. Scraping under about 100 GB a month with no need for fixed IPs: take the 5 GB pack to validate, then the 50 or 100 GB tier. Account work that needs the same IP for weeks: static ISP at $6.00 per IP, after checking the location surcharge. Sustained multi-terabyte volume: ask for the unlimited quote and read the fair-use terms before signing, since "unlimited" here comes with a confirmation step. Need mobile, datacenter, or a managed scraping stack: this isn't the vendor.

👉 [Compare the Swiftproxy plans and start with the smallest pack](https://www.swiftproxy.net/pricing/residential-proxies?code=YB8X0WRHO)
