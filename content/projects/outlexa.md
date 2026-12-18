---
title: "Outlexa"
description: "A privacy-first, local-first expense tracking mobile app engineered for sub-5-second expense capture via natural language, on-device Whisper voice AI, UPI receipt OCR, and automated bank SMS parsing."
date: "2026-12-18"
tags: ["React Native", "Expo", "TypeScript", "Whisper AI", "ML Kit OCR", "Local-First"]
coverImage: "/images/outlexa.png"
featured: true
githubUrl: ""
liveUrl: "https://play.google.com/store/apps/details?id=com.outlexa.app"
---

## Overview & Objective

**Outlexa** is a calm, privacy-first mobile expense tracker built around **zero-friction expense capture** and **behavioral financial clarity**. Instead of forcing users through multi-field forms or cluttered budgeting spreadsheets, Outlexa reduces logging time to under 5 seconds through natural language input, offline voice recognition, UPI screenshot OCR, and automated bank SMS parsing—while keeping 100% of financial data stored locally on the user's device.

The application turns raw daily cash, UPI, and card transactions into clear financial status signals, obligation reminders, and actionable spending insights without intrusive cloud tracking or notification spam.

---

## 🎯 The Problem

- **High Logging Friction**: Traditional finance apps require tedious manual category pickers and multi-step forms, causing users to abandon tracking within days.
- **Unparsed Digital Payment Fragmentation**: Everyday spending spans UPI apps (Google Pay, PhonePe, Paytm, BHIM, CRED), bank debit SMS alerts, and cash—making manual consolidation slow and error-prone.
- **Privacy Trade-offs in Cloud Trackers**: Most automated expense trackers upload sensitive SMS inboxes, transaction histories, and voice clips to external servers.
- **Notification Fatigue & Chart Overload**: Conventional apps overwhelm users with excessive alerts on every purchase and complex pie charts instead of clear answers on budget safety.

---

## 🛠️ Key Contributions & Architecture

- **Natural Language Expense Parser**: Instant chat-style parser supporting conversational entries and timestamps (e.g., `"chai 30"`, `"Uber 180"`, `"Rent 12k"`) with automatic category prediction and inline confirmation.
- **Offline On-Device Speech-to-Text (Whisper AI)**: Embedded `whisper.rn` (`whisper.cpp`) inference and downloadable local model management allowing private, offline voice expense logging with zero cloud audio uploads.
- **UPI Receipt OCR & Share-Intent Capture**: Integrated `@react-native-ml-kit/text-recognition` and `expo-share-intent` to extract amounts, payees, transaction references, and payment status (`SUCCESS`/`PENDING`/`FAILED`) directly from shared Google Pay, PhonePe, Paytm, Amazon Pay, BHIM, and CRED screenshots.
- **Automated Bank SMS Detection Engine**: Configurable on-device parser supporting major Indian banks (SBI, HDFC, ICICI, Axis, IOB, Central Bank of India, etc.) and custom sender keywords, with deterministic deduplication and automatic filtering of OTPs, promotional messages, and credit reversals.
- **Local-First Priority Notification System**: Smart on-device evaluation engine with anti-spam deduplication across High, Medium, and Low priority tiers (80% & 100% budget alerts, category caps, 3-day & due-date bill reminders, daily check-ins, weekly/monthly summaries, and unusual spending spikes).
- **Behavioral Insights & Tiered Budget Cockpit**: Real-time Home financial cockpit with dynamic greeting, tiered budget health thresholds (`Critical level`, `Limit reached`, `Over budget`), Mon–Sun spending bar charts with interactive total tooltips, and an expense timeline.
- **Portable Backup & Restore**: Offline JSON export/import pipeline with schema validation and native file sharing (`expo-file-system`, `expo-sharing`, `expo-document-picker`).

---

## 📐 Architecture Diagram

```
+-------------------------------------------------------------------------+
|                         Outlexa Mobile App                              |
|         (React Native | Expo SDK 57 | TypeScript | AsyncStorage)        |
+------------------------------------+------------------------------------+
                                     |
          ┌──────────────────────────┼──────────────────────────┐
          ▼                          ▼                          ▼
+--------------------+    +--------------------+    +--------------------+
|   Multi-Modal      |    |   Intelligence &   |    |  Local-First       |
|   Capture Layer    |    |   Budget Engine    |    |  Alerts & Backup   |
|                    |    |                    |    |                    |
| • NL Text Parser   |    | • Budget Telemetry |    | • Priority Notifs  |
| • Whisper AI Voice |    | • Habit Insights   |    |   (Expo Notifs)    |
| • ML Kit Receipt   |    | • Weekly Trends    |    | • JSON Export /    |
|   OCR (Share API)  |    | • Obligations      |    |   Validated Import |
| • Bank SMS Parser  |    |   Tracking         |    | • On-Device Store  |
+---------+----------+    +---------+----------+    +---------+----------+
          │                          │                          │
          └──────────────────────────┼──────────────────────────┘
                                     ▼
+-------------------------------------------------------------------------+
|                  Calm Minimalist UI & Design System                     |
|    (Home Cockpit | Expense Timeline | Insights Charts | Settings)       |
+-------------------------------------------------------------------------+
```

---

## 📈 Outcome & Key Deliverables

- **Live on Google Play**: Available for Android on the [Google Play Store](https://play.google.com/store/apps/details?id=com.outlexa.app).
- **Verified Parsing & Core Logic**: Backed by 49 automated unit tests across bank SMS parsing, UPI receipt OCR, JSON backup validation, and notification threshold evaluation.
- **100% On-Device Privacy**: Runs voice transcription, receipt OCR, SMS parsing, and behavioral analytics locally with zero required backend or user tracking.
- **Privacy Policy**: [View the Outlexa privacy policy](https://yogeshtandan.in/legal/outlexa/privacy-policy/).
- **Cross-Platform Expo Architecture**: Built with strict TypeScript, adaptive dark/light theming, modular settings modals, and EAS Android build pipelines (v1.3.0).
