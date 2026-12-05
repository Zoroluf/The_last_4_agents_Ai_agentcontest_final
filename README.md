# GreenVenture — Voice AI Business & Sustainability Adviser
**AI Tech Fest 2026 · Challenge 3 ("Beyond Waste")**

GreenVenture is a voice-interactive, autonomous AI business and sustainability adviser built on **n8n Cloud**. It listens to an entrepreneur's business idea by voice, asks 2–3 targeted clarifying questions, retrieves verified Dubai/UAE utility tariffs and emission factors, computes deterministic Low/Likely/High financial and environmental models in JavaScript, proposes profitable green upgrades with honest trade-offs, and updates a live KPI dashboard in real time.

---

## Live Demo (No Account or Setup Required)
Judges and reviewers can test the live agent immediately with zero login:

1. **Voice & Chat App (Recommended for Chrome Mic):**  
   Download and open [`greenventure.html`](https://mohammadrehanh.app.n8n.cloud/webhook/greenventure?download=1) in **Google Chrome**, click **Speak** (allow microphone access), or type your business idea.  
   *(Or open the hosted page directly: `https://mohammadrehanh.app.n8n.cloud/webhook/greenventure`)*
2. **Live Auto-Refreshing KPI Scorecard:**  
   Open `https://mohammadrehanh.app.n8n.cloud/webhook/greenventure-dashboard` in a second tab to watch financial and environmental KPIs update automatically every 4 seconds as the conversation progresses.

---

## Repository Contents
- `GreenVenture_Workflow.json` — Complete exportable n8n workflow (`xg3eBVHnPHfqmZSG`) containing webhooks, STT/TTS pipeline, AI Agent, JavaScript calculation/fact-sheet tools, and live HTML dashboard generator.
- `GreenVenture_Challenge3_DesignDoc.pdf` — 1-page architectural and agentic design specification.
- `GreenVenture_Challenge3_Prompts.md` — Exact production system prompt, structured JSON output schema, and 6-step execution chain.
- `GreenVenture_Challenge3_AI_Use_Declaration.md` — Complete AI use declaration (numbered prompts, models/tools, media statement, and human engineering decisions).
- `README.md` — Setup, live demo, and reproducibility guide.

---

## Quick API Test (cURL — No Account Required)
```bash
curl -X POST "[https://mohammadrehanh.app.n8n.cloud/webhook/greenventure](https://mohammadrehanh.app.n8n.cloud/webhook/greenventure)" \
  -H "Content-Type: application/json" \
  -d '{
    "sessionId": "demo-dso-01",
    "message": "I want to build a takeaway coffee shop in Dubai Silicon Oasis with a budget of 100,000 AED for university students."
  }'
