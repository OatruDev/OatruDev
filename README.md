# Hi, I'm Daniel — OatruDev 👋

I build **practical, self-contained tools** around my hobbies, mostly
**Magic: The Gathering**, data and applied AI. My engineering philosophy:
lightweight architectures, zero-cost by default, quantitative thinking
(expected value, ratios, first principles) and rigorous verification —
no claim without primary evidence.

## 🦊 Main project: the ManaFox ecosystem

**ManaFox** is an MTG companion PWA (Vanilla JS + Tailwind, Vercel
serverless, GitHub as database) with a Commander life counter, a Jumpstart
deck randomizer with Swiss tournaments and a Scryfall market view.
Two modules grow around it:

| Module | What it does | Status |
|---|---|---|
| **ManaFox** | Game hub: life counter, deck pools, Swiss, market, Deck Forge builder | Live, private repo |
| **SAURON** | Visual card scanner: photo → card → collection (CLIP + FAISS + OCR) | Python prototype, public |
| **KOMUGI** | Deck builder that builds from *your own scanned bulk*, not the whole catalogue (graph ML, legality and colour-identity rules, Karsten land maths) | In design |

## 📦 Public repositories

- **[Terminal-Scrapper](https://github.com/OatruDev/Terminal-Scrapper)** —
  MTG sealed-price terminal for EU shops: Node.js scraper (JSON-LD +
  per-shop strategies) with price per pack, shipping rules, EV via
  Scryfall, daily GitHub Actions runs and a static terminal dashboard.
- **[sauron-engine](https://github.com/OatruDev/sauron-engine)** — the
  SAURON prototype: computer vision that identifies MTG cards from a
  camera (OpenCV, CLIP ViT-B/32, FAISS, EasyOCR), with a multilingual
  card-name translator and an RLHF refiner UI.
- **[muse-hard-lessons-skills](https://github.com/OatruDev/muse-hard-lessons-skills)** —
  MIT-licensed Muse skills born from real AI-agent failures: tool-claim
  audits, credit guardrails, coupon eligibility, honest email sweeps,
  cross-model checks and scoped trip planning. Copy-paste Markdown,
  no code, no installers, no auto-install.

## 🛠️ Technologies & tools

- **Languages:** Python, JavaScript (Vanilla JS / ES6)
- **Web & data:** PWAs, web scraping (JSON-LD, Cheerio), Scryfall API,
  GitHub Actions, Vercel serverless
- **AI & vision:** CLIP, FAISS, EasyOCR, SentenceTransformers, generative
  AI workflows (image, video and music), LoRA experimentation
- **Content & CLI:** ffmpeg, yt-dlp, OBS Studio, DaVinci Resolve

## 🎴 Interests

- Tooling for trading card games: market analysis, price tracking,
  collection management and deckbuilding engines
- Applied AI, from enterprise adoption to local, creative experimentation
- Workflow automation and technical content creation
  ([@ZugarDani](https://www.youtube.com/@ZugarDani) on YouTube)

---

*Most of my code is proprietary and shared for reference only — check each
repository's LICENSE. The exception is `muse-hard-lessons-skills`, which is
MIT and open to the community.*
