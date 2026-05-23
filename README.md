# AquaBot 🦐 — Shrimp Farming AI Assistant

A RAG-powered chatbot for shrimp aquaculture best practices, built as a portfolio project demonstrating GenAI application in precision agriculture.

**Live Demo:** https://srikanthcl.github.io/aquabot

## What It Does

AquaBot answers expert-level questions about shrimp farming using a curated knowledge base drawn from:

- FAO Fisheries Technical Papers and Aquaculture Manuals
- NACA Shrimp Health Management Guidelines
- World Bank/NACA/WWF/FAO Consortium Program on Shrimp Farming
- Production experience from Eruvaka Technologies (Vietnam, Ecuador, Mexico)

Topics covered:
- Water quality parameters and management (DO, pH, salinity, temperature, ammonia)
- Disease prevention and management (WSSV, EMS/AHPND, WFS, Vibriosis)
- Feeding strategy and FCR optimisation
- Pond preparation between crop cycles
- Stocking density and harvest management
- Biosecurity protocols
- AI and IoT applications in precision aquaculture

## Technical Architecture

```
User Question
     ↓
Knowledge Base (curated FAO/NACA content embedded in system prompt)
     ↓
Claude claude-haiku-4-5 (Anthropic API)
     ↓
Contextual answer with source attribution
```

This is a **browser-side RAG** implementation — the knowledge base is embedded directly in the system prompt, making it deployable as a single HTML file with no backend required.

## How to Use

1. Open the app at the GitHub Pages URL above
2. Enter your Anthropic API key (get one free at console.anthropic.com)
3. Click Save Key
4. Ask any question about shrimp farming or click a quick topic button

Your API key is stored in browser memory only — never persisted or transmitted anywhere except directly to api.anthropic.com.

## Knowledge Base Sources

| Source | Content |
|--------|---------|
| FAO AC210E | Shrimp Culture: Pond Design, Operation and Management |
| NACA Shrimp Health Manual | Disease prevention and biosecurity guidelines |
| FAO/NACA/WWF/WB Consortium | Best management practices, environmental guidelines |
| FAO I3481E | On-farm feeding and feed management in aquaculture |
| Eruvaka Technologies | Production AI experience — Vietnam, Ecuador, Mexico |

## Built By

**Dr. C L Srikanth** — Lead Data Scientist, Eruvaka Technologies (A Nutreco Company)

- PhD in Computer Science · IEEE HiPC Best Paper Award · 6 Publications
- 5+ years deploying production AI on shrimp farms across 3 countries
- Also see: [FinSight](https://srikanthcl.github.io/finsight) — Financial Anomaly Detection

## License

MIT License — free to use, modify, and share.
