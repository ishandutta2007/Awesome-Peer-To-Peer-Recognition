# Awesome-Peer-To-Peer-Recognition

# Top Peer-to-Peer Recognition Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Employee Kudos, Values-Based Recognition & Self-Hosted Reward Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Peer-to-Peer Recognition**. These tools let employees recognize colleagues directly—without manager approval or formal occasions—tying appreciation to company values, awarding points redeemable for rewards, and making great work visible across the organization.

**Examples** include Deel Kudos, Bonusly, Nectar, Awardco, Motivosity, WorkTango (Kazoo), Workhuman, Guusto, Fond, Kudos, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where **open-source coverage is extremely thin**. No production-grade open-source peer-to-peer recognition platform surfaced. The only relevant open-source artifact is **NAV-Rewards**—a Python library providing a badge system and kudos engine built on aiohttp, with PostgreSQL and Redis backends, but it is a **developer library for embedding recognition into applications**, not a self-hosted HR platform. Organizations seeking a self-hosted Bonusly alternative will not find one.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Deel Kudos](https://www.deel.com/)**  
  Recognition module within Deel's Engage suite, natively built into the **Deel Plugin for Slack**—give kudos from Slack without opening the web app, posts automatically to the company feed and a designated Slack channel . Every kudo is tagged to a **company value** configured by admins, turning the feed into a dataset HR can analyze for which values are lived and where recognition is sparse . **Company feed** is public to everyone; **My space** shows personal received/given history filterable by date and value . No public/private visibility setting—everything goes to the company feed . **Best for**: organizations already on Deel wanting recognition embedded in Slack and the broader Engage suite.

- **[Bonusly](https://bonusly.com/)**  
  Peer-to-peer recognition with **points tied to company values** and a rewards catalog (gift cards, charitable donations, curated gifts) . **Free plan** supports up to 8 users with Slack/Teams integration and mobile apps; **Team plan** adds unlimited users, HRIS integrations (BambooHR, Workday, SCIM), bulk CSV upload, manager tools, and budget management; **Organization plan** adds recognition programs with per-award budgets and approvals, **nominations** (Employee of the Month), **Flash Points** (temporary bonus budgets), advanced analytics, and custom saved feeds . **Recent features**: **credit card top-up** (use points + pay difference for rewards above balance), **Post-Wrap** (decorative gift wrap on recognition posts), **audio/video recognition** (attach voice or video recordings), and **Points Boost** (spend earned points to buy additional recognition allowance that rolls over) . **Best for**: teams wanting the most feature-rich peer recognition with a genuinely free small-team tier.

- **[Nectar](https://nectarhr.com/)**  
  Recognition platform with **Community Recognition**—customers, patients, and clients can leave praise via self-service shoutout links or QR codes, with admin approval queue and anti-bot protection . Approved messages appear in the feed with a Community Recognition tag and can carry points . **Purchasing Power Parity (PPP)** adjusts reward costs to local economic conditions for global teams . **Premium package** adds Nominations, workspaces, multi-language support, Kiosk mode, and Open API . **Best for**: frontline and service organizations wanting customer-sourced recognition alongside peer kudos.

- **[Awardco](https://www.awardco.com/)**  
  Recognition and rewards platform with **Awardco 2.0** overhaul: **on-page recognition modal** (recognize without leaving your current page), **group recognition** (search and select teams/departments directly, or pull dynamic groups from uploaded metadata), **AI Recognition Assistant** (suggestions based on company values and behavioral prompts), **rich text and emojis**, **recognition CCs** (notify managers), and **personalized profiles** (recognition style public/private, preferred format, incentive preferences) . **Notifications 2.0** supports email, SMS, Slack, Teams, and in-platform delivery with per-channel preferences . **Best for**: organizations wanting a modern recognition flow with AI-assisted messaging and group recognition.

- **[Motivosity](https://www.motivosity.com/)**  
  Peer-to-peer recognition with **optional monetary rewards**—employees can recognize a peer with or without a dollar amount . One Firefly case study reports **92% of users participating in peer recognition for core values** within 12 months, with employees noticing impact across the business despite being fully remote . **Best for**: remote teams wanting values-embedded recognition with flexible monetary or non-monetary options.

- **[WorkTango (formerly Kazoo)](https://www.worktango.com/)**  
  Unified Employee Experience Platform combining **Recognition & Rewards, Surveys & Insights, and Goals & Feedback** . Gartner Peer Insights reviews note recognition is straightforward and the reward catalog is extensive, but **UI/UX feels dated**, integrations are weaker than competitors, and reward delivery takes longer . **Best for**: organizations wanting recognition bundled with surveys and goals; evaluate UX against newer alternatives.

- **[Workhuman](https://www.workhuman.com/)**  
  Social recognition platform emphasizing **peer-to-peer recognition in the flow of work**—anyone can recognize anyone, making great work visible and reinforcing values . **Best for**: enterprises wanting recognition embedded in daily workflows with a focus on culture and values.

- **[Guusto](https://guusto.com/)**  
  Recognition and rewards platform with **Automated Awards** for service milestones and birthdays—set cadence (daily/weekly/monthly/yearly), add messages, values, images, PDF attachments, and **manager notifications** (day-of or customizable days before) . **Re-route gifts to managers** when recipient email/phone is unavailable . **Best for**: organizations wanting automated milestone recognition alongside peer kudos.

- **[Fond](https://fond.co/)**  
  Employee engagement platform consolidating **recognition, rewards, perks, and survey programs** . Features social recognition, service awards, **points redeemable for gift cards, experiences, and charitable donations**, pre-negotiated corporate perks, and an analytics dashboard tracking usage, redemption history, and budget spending . Acquired by **Reward Gateway** in February 2023 . **Best for**: enterprises wanting recognition and perks in one platform; verify current product direction under Reward Gateway ownership.

- **[Kudos](https://kudos.com/)**  
  Recognition platform with **Slack integration** (`/recognize` command opens recognition form; reactions and comments sync between Slack and web/mobile) . **Private awards** for moments not suited to public posts; **personalized batch send** (different message and points per recipient via CSV template); **profile celebrations** (birthdays and work anniversaries flagged on profile pictures); **Too Much Love exclusions** (limit points one person can give another, with team exceptions); **redeemable points eligibility by team** (exclude contractors from earning points); **Engagement by Team report** . **Best for**: teams wanting Slack-native recognition with granular admin controls.

## Open-Source GitHub Projects

- **[NAV-Rewards](https://pypi.org/project/nav-rewards/)**  
  Open-source **engine for sending Kudos and Rewards** built on aiohttp + navigator-api . Includes **Badge System** (user-assignable and automated badges) and **Kudos System** (quick peer-to-peer recognition). Requires **PostgreSQL 12+** and **Redis**; optional RabbitMQ for event management. Rewards defined in JSON (`rewards.json`) with fields for reward name, description, points, type, category, group, and multiplicity . **Critical caveat**: This is a **developer library for embedding recognition into aiohttp applications**—not a self-hosted HR platform with admin UI, rewards catalog, or Slack integration. It provides the backend primitives (badges, kudos, points) but you build the frontend and operational layer yourself. **Best for**: developers building custom recognition features into Python applications who want a starting backend.

### Additional Strong Open-Source Options

- **None identified.** The search results do not surface any production-grade open-source peer-to-peer recognition platform comparable to Bonusly, Nectar, or Awardco. NAV-Rewards is the only open-source artifact with recognition primitives, and it is a library rather than a platform.

**Frameworks for building custom systems**: There is **no open-source peer-to-peer recognition platform** with admin UI, rewards catalog, Slack integration, or analytics. **NAV-Rewards** provides backend primitives (badges, kudos, points, PostgreSQL/Redis) for developers embedding recognition into aiohttp applications . Building a self-hosted alternative would require: a web frontend, Slack/Teams integration, rewards catalog and redemption workflow, company values configuration, and analytics dashboards—none of which open-source provides. Organizations seeking a self-hosted Bonusly alternative will need to build it from scratch or accept commercial SaaS.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Critical scope note**: No production-grade open-source peer-to-peer recognition platform exists. **NAV-Rewards** is a **developer library** providing badge and kudos primitives for aiohttp applications—it does not include an admin UI, rewards catalog, Slack integration, or analytics . Organizations seeking a self-hosted Bonusly/Nectar alternative will not find one.
- **Free tiers vary significantly**: Bonusly's Free plan supports up to **8 users** with Slack/Teams integration and mobile apps . Deel Kudos requires **Engage enabled** in your Deel organization . Nectar's Community Recognition requires the **Premium package** . Verify eligibility before planning deployments.
- **SaaS platforms have different strengths**: Deel Kudos is **Slack-native and values-tagged** ; Bonusly has the **most feature-rich recognition flow** (audio/video, credit card top-up, Points Boost) ; Nectar offers **customer-sourced Community Recognition** ; Awardco 2.0 has **AI-assisted messaging and group recognition** ; Kudos has **granular admin controls** (Too Much Love exclusions, redeemable points eligibility by team) . Choose based on your recognition culture needs.
- **Fond was acquired by Reward Gateway** in February 2023 . Verify current product direction and support under Reward Gateway ownership.

---

**Made for HR leaders, people-ops teams, and developers evaluating peer recognition and employee appreciation infrastructure.**  
Let's be honest about the gap between commercial recognition platforms and open-source primitives.
