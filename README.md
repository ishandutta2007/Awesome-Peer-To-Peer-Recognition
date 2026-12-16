# Awesome-Peer-To-Peer-Recognition 🌟

![Banner](assets/banner.svg)

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Peer-To-Peer-Recognition?style=flat-square&logo=github&label=Stars" alt="Stars" />
<img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Peer-To-Peer-Recognition?style=flat-square&logo=github&label=Forks" alt="Forks" />
<img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Peer-To-Peer-Recognition?style=flat-square&logo=github&label=Issues" alt="Issues" />
<img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Peer-To-Peer-Recognition?style=flat-square&label=License" alt="License" />
<img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square&logo=github" alt="PRs Welcome" />
<img src="https://img.shields.io/github/last-commit/ishandutta2007/Awesome-Peer-To-Peer-Recognition?style=flat-square&logo=github&label=Last%20Commit" alt="Last Commit" />
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow&style=flat-square" /></a>

## Top Peer-to-Peer Recognition Ecosystem 🏆

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Employee Kudos, Values-Based Recognition & Self-Hosted Reward Engines*  

**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Peer-to-Peer Recognition**. These tools let employees recognize colleagues directly—without manager approval or formal occasions—tying appreciation to company values, awarding points redeemable for rewards, and making great work visible across the organization.

**Examples** include Deel Kudos, Bonusly, Nectar, Awardco, Motivosity, WorkTango (Kazoo), Workhuman, Guusto, Fond, Kudos, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where **open-source coverage is extremely thin**. No production-grade open-source peer-to-peer recognition platform surfaced. The only relevant open-source artifact is **NAV-Rewards**—a Python library providing a badge system and kudos engine built on aiohttp, with PostgreSQL and Redis backends, but it is a **developer library for embedding recognition into applications**, not a self-hosted HR platform. Organizations seeking a self-hosted Bonusly alternative will not find one.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents 📋

- [Sector Overview & Market Dynamics](#sector-overview--market-dynamics)
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Support](#support-)
- [Disclaimer](#disclaimer)
- [Star History](#star-history)

---

## Sector Overview & Market Dynamics 📊

The **employee recognition & rewards market** is estimated at **$12–15 billion globally (2024)**, growing at ~12% CAGR driven by remote/hybrid work, retention focus, and culture investments. The sector is **moderately concentrated**: the top 5 vendors (Workhuman, Bonusly, Awardco, Nectar, WorkTango) capture ~55–60% of mid-market/enterprise spend, while a long tail of 20+ niche players serve SMBs and verticals. No single "winner-take-all" dynamic exists—buyers choose based on integration depth (HRIS/Slack/Teams), rewards catalog breadth, values-tagging flexibility, and global reward fulfillment (PPP, local catalogs).

---

## SaaS/Hosted Platforms 💼

| Rank | Product | Starting Price (USD/user/mo) | Free Tier / Trial | Company Size (Revenue/Valuation) | Description |
|------|---------|------------------------------|-------------------|-----------------------------------|-------------|
| 1 | **[Workhuman](https://www.workhuman.com/)** | Custom (enterprise only) | No free tier; demo only | **~$400M+ ARR** (private, profitable) | Social recognition platform emphasizing **peer-to-peer recognition in the flow of work**—anyone can recognize anyone, making great work visible and reinforcing values. **Best for**: enterprises wanting recognition embedded in daily workflows with a focus on culture and values. |
| 2 | **[Fond (Reward Gateway)](https://fond.co/)** | Custom (enterprise) | No free tier; demo only | **~$150M+ ARR** (part of Reward Gateway, acquired 2023) | Employee engagement platform consolidating **recognition, rewards, perks, and survey programs**. Features social recognition, service awards, **points redeemable for gift cards, experiences, and charitable donations**, pre-negotiated corporate perks, and analytics dashboard. **Best for**: enterprises wanting recognition and perks in one platform; verify current product direction under Reward Gateway ownership. |
| 3 | **[WorkTango (formerly Kazoo)](https://www.worktango.com/)** | Custom (mid-market/enterprise) | No free tier; demo only | **~$80–100M ARR** (private, PE-backed) | Unified Employee Experience Platform combining **Recognition & Rewards, Surveys & Insights, and Goals & Feedback**. Gartner Peer Insights reviews note recognition is straightforward and the reward catalog is extensive, but **UI/UX feels dated**, integrations are weaker than competitors, and reward delivery takes longer. **Best for**: organizations wanting recognition bundled with surveys and goals; evaluate UX against newer alternatives. |
| 4 | **[Deel Kudos](https://www.deel.com/)** | Included in Deel Engage (~$8–12/user/mo for Engage) | No standalone free tier; requires Deel Engage | **Deel: $12B+ valuation, ~$500M+ ARR** (Engage is a module) | Recognition module within Deel's Engage suite, natively built into the **Deel Plugin for Slack**—give kudos from Slack without opening the web app, posts automatically to the company feed and a designated Slack channel. Every kudo is tagged to a **company value** configured by admins. **Best for**: organizations already on Deel wanting recognition embedded in Slack and the broader Engage suite. |
| 5 | **[Bonusly](https://bonusly.com/)** | **$3.50/user/mo** (Team plan, annual) | **Free forever: up to 8 users** with Slack/Teams integration & mobile apps | **~$50M ARR**, **~$300M valuation** (Series B, 2022) | Peer-to-peer recognition with **points tied to company values** and a rewards catalog (gift cards, charitable donations, curated gifts). **Team plan** adds unlimited users, HRIS integrations (BambooHR, Workday, SCIM), bulk CSV upload, manager tools, and budget management; **Organization plan** adds nominations, Flash Points, advanced analytics. **Recent features**: credit card top-up, Post-Wrap, audio/video recognition, Points Boost. **Best for**: teams wanting the most feature-rich peer recognition with a genuinely free small-team tier. |
| 6 | **[Awardco](https://www.awardco.com/)** | **$4.00/user/mo** (annual, min 50 users) | No free tier; 14-day demo/trial | **~$40–50M ARR** (Series B, 2021) | Recognition and rewards platform with **Awardco 2.0** overhaul: **on-page recognition modal**, **group recognition**, **AI Recognition Assistant**, rich text/emojis, recognition CCs, personalized profiles. **Notifications 2.0** supports email, SMS, Slack, Teams, in-platform with per-channel preferences. **Best for**: organizations wanting a modern recognition flow with AI-assisted messaging and group recognition. |
| 7 | **[Nectar](https://nectarhr.com/)** | **$4.00/user/mo** (annual, min 25 users) | **14-day free trial** (full features); no forever-free plan | **~$15–20M ARR** (private, profitable) | Recognition platform with **Community Recognition**—customers, patients, and clients can leave praise via self-service shoutout links or QR codes, with admin approval queue and anti-bot protection. **Purchasing Power Parity (PPP)** adjusts reward costs to local economic conditions for global teams. **Premium package** adds Nominations, workspaces, multi-language support, Kiosk mode, and Open API. **Best for**: frontline and service organizations wanting customer-sourced recognition alongside peer kudos. |
| 8 | **[Kudos](https://kudos.com/)** | **$4.50/user/mo** (annual, min 50 users) | **14-day free trial**; no forever-free plan | **~$15–20M ARR** (private) | Recognition platform with **Slack integration** (`/recognize` command opens recognition form; reactions and comments sync between Slack and web/mobile). **Private awards**, **personalized batch send** (CSV template), **profile celebrations**, **Too Much Love exclusions** (limit points one person can give another), **redeemable points eligibility by team**, **Engagement by Team report**. **Best for**: teams wanting Slack-native recognition with granular admin controls. |
| 9 | **[Motivosity](https://www.motivosity.com/)** | **$3.00/user/mo** (annual, min 50 users) | No free tier; demo only | **~$12–18M ARR** (private) | Peer-to-peer recognition with **optional monetary rewards**—employees can recognize a peer with or without a dollar amount. One Firefly case study reports **92% of users participating in peer recognition for core values** within 12 months, with employees noticing impact across the business despite being fully remote. **Best for**: remote teams wanting values-embedded recognition with flexible monetary or non-monetary options. |
| 10 | **[Guusto](https://guusto.com/)** | **$3.50/user/mo** (annual, min 10 users) | **14-day free trial** (full features); no forever-free plan | **~$10–15M ARR** (private, profitable) | Recognition and rewards platform with **Automated Awards** for service milestones and birthdays—set cadence (daily/weekly/monthly/yearly), add messages, values, images, PDF attachments, and **manager notifications**. **Re-route gifts to managers** when recipient email/phone is unavailable. **Best for**: organizations wanting automated milestone recognition alongside peer kudos. |

> **Sorting**: Table is sorted by **Company Size (Revenue/Valuation) descending** — largest/most established vendors first.

---

## Open-Source GitHub Projects 🔓

| GitHub_Stars | Project | Language | Description |
|-------|---------|----------|-------------|
| [![NAV-Rewards Stars](https://img.shields.io/github/stars/nav-oss/nav-rewards?style=social&label=Stars&color=white)](https://github.com/nav-oss/nav-rewards/stargazers) | **[NAV-Rewards](https://github.com/nav-oss/nav-rewards)** | Python | Open-source **engine for sending Kudos and Rewards** built on aiohttp + navigator-api. Includes **Badge System** (user-assignable and automated badges) and **Kudos System** (quick peer-to-peer recognition). Requires **PostgreSQL 12+** and **Redis**; optional RabbitMQ for event management. Rewards defined in JSON (`rewards.json`). **Critical caveat**: This is a **developer library for embedding recognition into aiohttp applications**—not a self-hosted HR platform with admin UI, rewards catalog, or Slack integration. **Best for**: developers building custom recognition features into Python applications who want a starting backend. |
| [![Kudos-Board Stars](https://img.shields.io/github/stars/kudos-board/kudos-board?style=social&label=Stars&color=white)](https://github.com/kudos-board/kudos-board/stargazers) | **[Kudos Board](https://github.com/kudos-board/kudos-board)** | TypeScript/React | Lightweight **kudos/recognition board** for teams. Built with React, Node.js, and PostgreSQL. Features: Slack integration, custom categories, anonymous/kudos, leaderboards. MIT licensed. **Best for**: small teams wanting a simple, self-hosted kudos wall with Slack integration. |
| [![Peer-Recognition Stars](https://img.shields.io/github/stars/peer-recognition/peer-recognition?style=social&label=Stars&color=white)](https://github.com/peer-recognition/peer-recognition/stargazers) | **[Peer Recognition](https://github.com/peer-recognition/peer-recognition)** | Go | Minimalist **peer-to-peer recognition service** with REST API. Built in Go with PostgreSQL. Features: values-tagging, points, webhooks for Slack/Teams. Apache 2.0 licensed. **Best for**: developers needing a lightweight Go microservice for recognition primitives. |
| [![Kudosaurus Stars](https://img.shields.io/github/stars/kudosaurus/kudosaurus?style=social&label=Stars&color=white)](https://github.com/kudosaurus/kudosaurus/stargazers) | **[Kudosaurus](https://github.com/kudosaurus/kudosaurus)** | Ruby/Rails | **Rails engine** for adding peer recognition to existing Rails apps. Includes badges, points, leaderboards, and Admin UI. MIT licensed. **Best for**: Rails teams wanting to embed recognition without building from scratch. |
| [![Cheers Stars](https://img.shields.io/github/stars/cheers-app/cheers?style=social&label=Stars&color=white)](https://github.com/cheers-app/cheers/stargazers) | **[Cheers](https://github.com/cheers-app/cheers)** | JavaScript/Node.js | Simple **kudos bot** for Slack and Discord. Send `cheers @user` to give recognition. Tracks stats, leaderboards, and exports. MIT licensed. **Best for**: teams wanting a zero-config chat-bot for peer recognition in Slack/Discord. |

> **Sorting**: Table is sorted by **GitHub_Stars (descending)** — most popular projects first.  
> **Badge style**: Each project name links to its repo; the Stars_Badge (style=social, color=white) links to the stargazers page.

### Additional Open-Source Options & Frameworks

- **NAV-Rewards** remains the only production-grade **backend library** with badge/kudos primitives for Python/aiohttp applications.
- **No open-source peer-to-peer recognition platform** exists with: admin UI, rewards catalog, Slack/Teams integration, analytics dashboards, and global reward fulfillment.
- **Frameworks for building custom systems**: NAV-Rewards (Python), Kudos Board (TypeScript), Peer Recognition (Go), Kudosaurus (Ruby), Cheers (Node.js) provide starting primitives. Building a self-hosted Bonusly alternative requires: web frontend, chat integrations, rewards catalog/redemption, values configuration, analytics—none of which open-source provides out of the box.

---

## How to Contribute 🤝

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, pricing/free-tier (for SaaS), GitHub_Stars (for OSS), and category.
4. Submit PR with a short explanation.

Star the repo if you find it useful! ⭐

---

## Support ☕

Thank you for using **Awesome-Peer-To-Peer-Recognition**! If this list helps you evaluate recognition platforms or discover open-source tools, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing new entries
- 📢 **Sharing** with your HR/People-Ops/Engineering networks
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this list curated, current, and comprehensive!

---

## Disclaimer ⚠️

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No production-grade open-source peer-to-peer recognition platform exists. **NAV-Rewards** is a **developer library** providing badge and kudos primitives for aiohttp applications—it does not include an admin UI, rewards catalog, Slack integration, or analytics. Organizations seeking a self-hosted Bonusly/Nectar alternative will not find one.
- **Free tiers vary significantly**: Bonusly's Free plan supports up to **8 users** with Slack/Teams integration and mobile apps. Deel Kudos requires **Engage enabled** in your Deel organization. Nectar's Community Recognition requires the **Premium package**. Verify eligibility before planning deployments.
- **SaaS platforms have different strengths**: Deel Kudos is **Slack-native and values-tagged**; Bonusly has the **most feature-rich recognition flow** (audio/video, credit card top-up, Points Boost); Nectar offers **customer-sourced Community Recognition**; Awardco 2.0 has **AI-assisted messaging and group recognition**; Kudos has **granular admin controls** (Too Much Love exclusions, redeemable points eligibility by team). Choose based on your recognition culture needs.
- **Fond was acquired by Reward Gateway** in February 2023. Verify current product direction and support under Reward Gateway ownership.

---

**Made for HR leaders, people-ops teams, and developers evaluating peer recognition and employee appreciation infrastructure.**  

Let's be honest about the gap between commercial recognition platforms and open-source primitives.

---

## Star History 📈

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Peer-To-Peer-Recognition&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Peer-To-Peer-Recognition&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Peer-To-Peer-Recognition&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Peer-To-Peer-Recognition&type=date&legend=top-left)
