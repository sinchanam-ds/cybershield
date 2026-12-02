# CyberShield — Cyber Security Awareness Platform

**Project Title:** Cyber Security Awareness Platform for Phishing, Digital Arrest Scams, and Malicious Applications

## Overview

CyberShield is an interactive web application where users paste suspected SMS messages, emails, or URLs to receive an explainable **0–100 risk score**. It helps everyday users identify **phishing links**, **digital arrest scams**, and **malicious application (`.apk` / remote-access) prompts** before they click or respond.

## Project Objectives

1. **Dataset-Backed Threat Matching:** Check pasted text and URLs against known threat and safe records from the project datasets.

2. **Hybrid Algorithmic Risk Scoring:** Analyze unseen inputs using deceptive URL heuristics and expanded keyword dictionaries across phishing, digital arrest scams, and malicious apps.

3. **Explainable Awareness Web Interface:** Present a clear 0–100 risk gauge, highlight triggered red-flag keywords, and provide actionable safety and reporting guidance.

## How the Risk-Scoring Logic Works

1. **Dataset Lookup (Checked First):**

   * **Danger Match** (`bad`, `spam`, `phishing`, `malware`, `defacement`): Returns **Danger** with a risk score **above 70**.

   * **Safe Match** (`good`, `benign`, `ham`): Returns **Safe (0–5)** immediately.

2. **Algorithmic Fallback (Unseen Inputs):**

   * **Danger (`80–100`):** High-risk combinations or strong digital arrest / malicious app indicators.

   * **Intermediate (`60–79`):** Moderate or ambiguous suspicious signals requiring verification.

   * **Safe (`0–5`):** No deceptive URL patterns or high-risk keywords detected.

## Datasets Used

| Dataset | Records | Labels | Role in Project | 
| ----- | ----- | ----- | ----- | 
| `spam.csv` | 5,572 | `ham` (4,825), `spam` (747) | SMS spam lookup & urgency keyword extraction | 
| `phishing_site_urls.csv` | 549,346 | `good` (392,924), `bad` (156,422) | Phishing URL lookup & domain pattern rules | 
| `malicious_phish.csv` | 651,191 | `benign` (428,103), `defacement` (96,457), `phishing` (94,111), `malware` (32,520) | Multi-class URL lookup & malware/phishing tokens | 
| `CEAS_08.csv` | Email corpus | Phishing / legitimate emails | Email phishing pattern reference | 

## Application Pages

* **Home:** Landing page introducing the three threat pillars, quick-test links, and a 3-step explanation of the scoring engine.

* **Risk Scanner:** Paste text or URLs (or click one-click sample pills) to view the 0–100 risk gauge, highlighted red flags, detected signals, and tailored safety advice.

* **Awareness Hub:** Interactive threat playbooks for Phishing, Digital Arrest Scams, and Malicious Apps, a 3-question *Spot the Scam* quiz, and official reporting details (`cybercrime.gov.in` / Helpline `1930`).

* **Reports & Data:** Live session scan statistics, dataset coverage summary, and a clickable session scan log.

## How to Run

1. Download or clone the project files.

2. Open `cyber_shield.html` in any modern web browser (no backend server or package installation required).
