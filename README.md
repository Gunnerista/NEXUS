<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
  <img src="assets/banner-light.png" alt="NEXUS by L&K Agency. A transfer desk that publishes its own misses." width="100%">
</picture>

<p align="center">
  <a href="https://gunnerista.github.io/NEXUS/"><b>Open the live showcase</b></a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#the-ledger">Ledger</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#rules-written-by-misses">Rules</a>
  &nbsp;&nbsp;|&nbsp;&nbsp;
  <a href="#work-with-lk">Contact</a>
</p>

## About this showcase

I designed and operated NEXUS at L&K Agency to turn fragmented transfer-market evidence into practical recruitment decisions. This case study shows how AI supports the research, how I review recommendations before outreach, and what a dated evaluation revealed. The production engine and private data are not included.

— Ikjun Jang

## The question

Scouting tells you how a player performs. A transfer decision also depends on who can move, when, and on what terms. NEXUS supports two distinct decisions:

| Engine | Input | Output |
|---|---|---|
| **Demand Match** | A club brief: position, budget band, deadline | A sourced shortlist of players who fit the role and have a credible path to move within the window and budget |
| **Reverse Match** | A player profile | Ranked destination clubs, tiered into contact now, follow up, monitor |

The workflow is designed for markets such as Eastern Europe, the Gulf, K League and USL, where relevant evidence is often scattered across league rules, squad data and local reporting.

## How a brief moves

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/pipeline-dark.png">
  <img src="assets/pipeline-light.png" alt="Club brief, agent research, five gates, Transfermarkt check, human sign off, shortlist" width="100%">
</picture>

Demand Match screens for league and club fit, contract and option status, registration timing, and first-year cost before ranking players on sporting fit. A listed contract expiry is not proof of a free transfer, and market value is not an asking price. Material gaps are flagged for verification rather than counted as a pass. The gate questions are public; thresholds and ranking weights remain private.

## The ledger

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/ledger-dark.png">
  <img src="assets/ledger-light.png" alt="Prediction ledger: 23 percent, 7 of 30 points across 10 resolved cases" width="100%">
</picture>

**Reverse Match evaluation: 7 of 30 possible points (23%) across 10 resolved cases.** This is a rubric score, not an exact-club hit rate or a measure of Demand Match performance.

Predictions for 12 unattached players were locked on 16 August 2026. On 5 October, we narrowed the one-point rule from a comparable market to the same country, one division away. The score changed from **11/30 (37%) to 7/30 (23%)** without editing the original predictions. This small sample is useful for spotting failure patterns, not for estimating production accuracy. [See the case-by-case ledger and scoring rules](https://gunnerista.github.io/NEXUS/#ledger).

## Rules written by misses

Every rule in the system traces back to a specific failure and is loaded into every session after it.

| Rule | Where it came from |
|---|---|
| **A loud emergency is not a buyer.** | The club with the biggest injury headline had never heard of our player. The buyer had quietly freed a slot eight days earlier. |
| **The first sentence is their problem, not our player.** | Directors skim dozens of agent messages a day. A confirmed need gets read. "I have a player" does not. |
| **A deadline only works on someone who already wants the player.** | A clock set before intent was confirmed got a same day no. |
| **Lock it, date it, never touch it.** | Predictions freeze at the lock. Pre signed cases are voided, not counted. |
| **One case, one session.** | Each brief opens a clean workspace so no deal leaks into another. |

## How one person runs the desk

AI agents read, verify and draft. A human owns every relationship and approves every word that reaches a club. Each engine is a written, versioned playbook. Open cases are rescored by hand as they resolve. Client data, salaries and contact history live on one local disk and never in a repository.

## What this repository is

| Published | Sealed |
|---|---|
| Architecture and gate order | Gate thresholds and ranking weights |
| Operating rules and their origins | Agent playbooks and prompts |
| The full ledger, rescoring included | Source pipeline |
| The AI and human authority split | Player inventory, agreements, contacts |

This repository holds the showcase only. There is no engine code here.

## Work with L&K

| You are | Send | You get |
|---|---|---|
| A club | Position, budget band, registration limits | A dated, sourced shortlist with Verify flags |
| A player or intermediary | Profile and fee situation | Ranked destinations with the reasoning attached |
| An investor or owner | The opportunity | L&K's M&A and sponsorship desks, same method |

📧 **ikjunj19@gmail.com** with subject `NEXUS`

---

<sub>© 2026 L&K Agency. All rights reserved. A published showcase, not open source: it may be read and linked, not copied, redistributed or reused in a derivative product. See <a href="LICENSE">LICENSE</a>. Ledger players are anonymized to position, age and market. Designed and operated by Ikjun Jang, Director, L&K Agency, Seoul and New York.</sub>
