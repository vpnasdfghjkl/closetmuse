# ClosetMuse

**Your AI Wardrobe Muse** — See yourself in any outfit, dress mindfully, and shop smarter.

ClosetMuse is a proactive AI Styling Agent that bridges the gap between digital inspiration (Pinterest, social media, e-commerce) and your physical wardrobe. It lets you virtually try on clothes, intelligently manage your closet, and make smarter shopping decisions.

---

## Features

### Me-in-Style: Virtual Try-On & Identity Synthesis

- **Photo-to-Self Synthesis** — Screenshot any outfit from Pinterest, Instagram, or e-commerce sites and see it on *you* using your uploaded portrait
- **Identity Consistency** — Generated images preserve your actual facial features and body proportions
- **Mix & Match Preview** — Combine a new item from the web with an existing piece from your digital closet in one visualization

### Mindful Closet: Intelligent Wardrobe Management

- **Context-Aware Outfit Suggestions** — Get recommendations based on weather (temp, humidity, wind), calendar events (meeting, date, gym), and mood (low energy vs. high confidence)
- **Thermal & Material Logic** — Items are tagged by insulation level (Heat Tech, Wool, Breathable Linen) for functional comfort
- **Usage Analytics** — Track cost-per-wear, spot "forgotten" items, and discover new ways to style what you already own

### Shopping Hunter: Visual Sourcing & Smart Commerce

- **Outfit Decomposition** — Auto-detect and crop individual items (top, bottom, shoes, accessories) from any full-body inspiration image
- **Cross-Platform Search** — Generate direct search links across e-commerce platforms (Google Shopping, Amazon, ASOS, Shopee, and more)
- **Smart Gatekeeper** — Before you buy, the agent evaluates whether a new piece complements your wardrobe or is a redundant purchase

---

## Architecture

Inspired by [OpenClaw](https://github.com/openclaw/openclaw)'s agent architecture — modular skills, on-demand loading, and provider-agnostic LLM integration.

```
closetmuse/
├── gateway/                  # Message routing & session management
│   ├── api/                  # FastAPI REST endpoints
│   └── web/                  # Next.js frontend
│
├── agents/                   # AI Agent core (OpenClaw-inspired agent loop)
│   ├── stylist.py            # Outfit suggestion agent
│   ├── tryon.py              # Virtual try-on agent
│   └── shopper.py            # Shopping advisor agent
│
├── skills/                   # On-demand loaded skill modules
│   ├── wardrobe/             # Closet CRUD, tagging, analytics
│   ├── tryon/                # Image synthesis pipeline
│   ├── weather/              # Weather context integration
│   ├── calendar/             # Calendar event integration
│   └── commerce/             # E-commerce search & evaluation
│
├── ml/                       # ML model integrations
│   ├── segmentation/         # Clothing detection (Grounded-SAM)
│   ├── embeddings/           # Visual similarity (CLIP)
│   ├── tryon/                # Virtual try-on (IDM-VTON / CatVTON)
│   └── classifier/           # Fabric, color, style classification
│
├── memory/                   # User preference & history storage
│   ├── wardrobe_store.py     # Digital closet database
│   ├── preference_log.jsonl  # Style preference history
│   └── usage_tracker.py      # Cost-per-wear analytics
│
├── providers/                # LLM & API provider abstraction
│   ├── llm.py                # Claude / Gemini / Qwen switching
│   ├── vision.py             # Vision model abstraction
│   └── commerce_api.py       # E-commerce platform adapters
│
└── infra/
    ├── docker-compose.yml
    ├── .env.example
    └── gpu-worker/           # Async GPU inference service
```

## Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Backend | Python + FastAPI | API server, agent orchestration |
| Frontend | Next.js + React | User interface |
| Database | PostgreSQL + pgvector | Wardrobe data + embedding search |
| Task Queue | Celery + Redis | Async ML inference |
| Object Storage | S3 / MinIO | User photos & wardrobe images |
| LLM Providers | Claude, Gemini, Qwen-VL | Reasoning, vision, tagging |
| ML Models | Grounded-SAM, CLIP, IDM-VTON | Segmentation, similarity, try-on |
| Commerce | Serpapi, Amazon API, Shopee API | Cross-platform product search |
| Weather | OpenWeatherMap | Context-aware suggestions |

## LLM Provider Strategy

ClosetMuse is **provider-agnostic** — swap between AI backends without changing application logic:

| Task | Recommended Provider |
|------|---------------------|
| Garment detection & tagging | Qwen-VL / Gemini Vision |
| Outfit reasoning & suggestions | Claude API |
| Image embeddings & similarity | Google Vertex AI |
| Virtual try-on inference | Replicate (Kolors / IDM-VTON) |

## Roadmap

- [x] Project architecture design
- [ ] **P0** — Wardrobe upload + auto-tagging + basic outfit suggestions
- [ ] **P1** — Virtual try-on with identity preservation
- [ ] **P2** — Weather & calendar integration + cost-per-wear analytics
- [ ] **P3** — Outfit decomposition + cross-platform shopping search + purchase advisor
- [ ] **P4** — Travel packing engine, style evolution learning, maintenance alerts

## Getting Started

> Coming soon — P0 is under active development.

```bash
# Clone the repo
git clone https://github.com/vpnasdfghjkl/closetmuse.git
cd closetmuse

# Set up environment
cp .env.example .env
# Add your API keys (Claude, Gemini, etc.)

# Run with Docker
docker-compose up
```

## Contributing

Contributions are welcome! Please open an issue first to discuss what you'd like to change.

## License

MIT
