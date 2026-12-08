# AquaGrid — AI-Powered Water Security & Resource Management Platform

> **"Every Drop Counts. Every Decision Matters."**  
> Hackathon MVP designed for **Jabalpur, Madhya Pradesh, India**.

---

## 1. Overview & Problem Addressed

Jabalpur experiences periodic water supply pressure drops, localized feeder disruptions, distribution leakages, and seasonal supply-demand stress. **AquaGrid** connects citizens, communities, and water planners in one interactive platform covering all five official challenge pillars:

1. **Water Supply Monitoring** — Zone-wise schedules, pressure indicators, expected disruptions, supply history, and admin updates for 8 Jabalpur zones (`Civil Lines`, `Vijay Nagar`, `Wright Town`, `Gorakhpur`, `Napier Town`, `Adhartal`, `Garha`, `Ranjhi`).
2. **Usage Pattern Analysis** — Daily, weekly, and monthly consumption charts, zone comparisons, transparent statistical anomaly detection, and demand estimation.
3. **Leakage Reporting** — Citizen reporting form (optional reporter name, zone, location, type, severity, description, optional photo upload), unique tracking IDs (`AQG-JBP-XXXX`), persistence, and admin status triage (`Submitted` → `Under Review` → `Assigned` → `Resolved`).
4. **AI Conservation Advisor** — Personalised household, community, and rainwater conservation guidance powered by server-side AI APIs (`GEMINI_API_KEY` or `OPENAI_API_KEY`) with a transparent rule-based fallback engine.
5. **Rainwater Harvesting Planner** — Interactive calculator using `Roof area (m²) × Annual rainfall (mm) × Runoff coefficient × Collection efficiency`, monthly Jabalpur yield breakdown, savings estimate, and recommended tank capacity.

> **Transparency & Demo Disclaimer:** All seeded city, reservoir, and consumption data is clearly labelled **DEMO DATA**. AquaGrid is not connected to live Jabalpur Municipal Corporation (JMC) SCADA or sensors.

---

## 2. Project Architecture

```text
AquaGrid/
├── api/
│   └── index.js                # Vercel serverless adapter wrapping Express app
├── server/
│   ├── app.js                  # REST API routes (/api/state, /api/zones, /api/leaks, /api/usage, /api/announcements, /api/ai/advise)
│   ├── index.js                # Local Node.js server entrypoint (port 3001)
│   ├── store.js                # JSON file persistence (server/data/aquagrid-db.json) with in-memory fallback
│   ├── aiAdvisor.js            # Server-side AI advisor (Gemini/OpenAI via env vars + rule-based fallback)
│   └── seedData.js             # Clearly labelled Jabalpur DEMO DATA
├── src/
│   ├── components/
│   │   ├── landing/            # Landing page & 5-pillar entry
│   │   ├── dashboard/          # Central KPIs, reservoir levels, disruptions, community attention
│   │   ├── supply/             # Jabalpur zone monitoring & inline admin schedule updates
│   │   ├── analytics/          # Daily/Weekly/Monthly charts, anomaly alerts & demand projection
│   │   ├── leakage/            # Citizen leak form + photo upload + report tracker
│   │   ├── advisor/            # AI Conservation Advisor chat & personalisation profile
│   │   ├── rainwater/          # Interactive Rainwater Harvesting Planner
│   │   └── admin/              # Demo Admin Control Centre
│   ├── services/api.ts         # Frontend API client + localStorage mirror
│   └── utils/
│       ├── analyticsEngine.ts  # Statistical anomaly detection, demand WMA, community priority index
│       └── rwhCalculator.ts    # Rainwater harvesting math & monthly distribution
├── scripts/dev.mjs             # Runs Express API + Vite frontend concurrently
└── vercel.json                 # Vercel build & /api rewrite config
```

---

## 3. Intelligence & Innovation Explained

AquaGrid prioritizes **explainable intelligence** over black-box claims:

- **Water Anomaly Detection (`src/utils/analyticsEngine.ts`)**: Compares each day's sample consumption against the trailing 7-day baseline mean and standard deviation ($\sigma$). Flags readings $\ge 20\%$ above baseline or with $Z$-score $\ge 1.5$, printing the exact percentage and $Z$-score explanation.
- **Demand Estimation**: Computes a 7-day linearly weighted moving average ($1\times$ to $7\times$ weights on recent days) for next-day household projection, plus a $+3\%$ distribution buffer on city-zone MLD demand.
- **Community Intelligence**: Scores each Jabalpur zone by combining supply disruption status, unresolved citizen leak severity weights, and allocation-vs-consumption deficit.
- **Rainwater Intelligence (`src/utils/rwhCalculator.ts`)**: Applies the physical volumetric equation ($1\text{ mm}$ rain on $1\text{ m}^2 = 1\text{ L}$) scaled across Jabalpur's seasonal monsoon profile to size storage tanks.
- **AI Conservation Advisor (`server/aiAdvisor.js`)**: Runs strictly on the server side. When `GEMINI_API_KEY` or `OPENAI_API_KEY` is configured in `.env`, it calls the respective API with live demo zone context; otherwise, it runs a transparent **Rule-Based Fallback Assistant** and clearly labels its mode in the UI.

---

## 4. Running Locally

```bash
npm install
npm run dev
```

- Frontend: `http://localhost:5173`
- Backend API: `http://localhost:3001/api/health`

To enable optional server-side AI APIs, copy `.env.example` to `.env` and add `GEMINI_API_KEY` or `OPENAI_API_KEY`.

---

## 5. Hackathon Demonstration Flow

1. **Landing Page** — Introduce Jabalpur's water management challenge and AquaGrid's 5 modules.
2. **Overview Dashboard** — Show Bargi/Lalpur/Ranjhi/Bhatauli demo reservoir levels, active disruptions, and Community Intelligence priorities.
3. **Supply Monitoring** — Inspect `Adhartal` (Disrupted) vs `Civil Lines` (Normal), then toggle **Demo Admin** to update a zone schedule live.
4. **Usage & Anomalies** — Switch Daily/Weekly/Monthly charts, inspect the explained spike alert, and log a test reading (e.g. `850 L`) to trigger live anomaly detection.
5. **Leakage Reporting** — Submit a new citizen leak report, note the generated `AQG-JBP-XXXX` ticket ID, and transition its status in the tracker/Admin Centre.
6. **Rainwater Planner** — Adjust roof area (`120 m²`) and Jabalpur rainfall (`1,358 mm`) to show instant annual yield (`110,813 L`) and tank sizing.
7. **AI Conservation Advisor** — Select a Jabalpur zone & household size and ask for personalised water-saving advice.
