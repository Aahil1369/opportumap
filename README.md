<div align="center">

# ✈️ OpportuMap

### Find work you can actually reach.

Real roles from around the world, with pay in the local currency, plus AI tools to help you land them.<br>
Built by an immigrant kid for people who weren't born into the passport lottery.

**[opportumap.netlify.app](https://opportumap.netlify.app)**

![Next.js](https://img.shields.io/badge/Next.js_16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_4-0F172A?style=for-the-badge&logo=tailwindcss&logoColor=38BDF8)
![Supabase](https://img.shields.io/badge/Supabase-1C1C1C?style=for-the-badge&logo=supabase&logoColor=3ECF8E)
![Mapbox](https://img.shields.io/badge/Mapbox-000000?style=for-the-badge&logo=mapbox&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify-00C7B7?style=for-the-badge&logo=netlify&logoColor=white)

<br>

<img src="docs/screenshots/home.jpg" alt="OpportuMap homepage: a split-flap departures board of real roles, with pay in the local currency" width="100%">

</div>

---

## The idea

Most job boards are national, list-based, and stop at "apply". OpportuMap starts from two beliefs:

1. **Careers are global.** You should be able to *see* where the work is, anywhere on Earth, and filter for what matters when you're crossing a border: visa-friendly, remote, country, type.
2. **Finding the role is only step one.** The resume, the cover letter and the interview are where people get stuck, so the tools for those live right next to the search.

The whole site is designed as a **night-time airport**. The job search is a split-flap departures board, and every tool is a place in the terminal.

## What's inside

| | Where | What it does |
|---|---|---|
| 🛫 | **The Board**: `/jobs` | Search real roles by role, company, city or airport code. Rows clack onto a split-flap board, with filters for field, country and remote, and an AI pay estimate in the local currency. |
| 🗼 | **Control Tower**: `/map` | Every role on an interactive Mapbox map of the world. |
| 🔍 | **Resume Scanner**: `/resume` | Upload a PDF and get an honest AI grade with section scores, red flags and rewritten bullet points. |
| 🎙️ | **Interview Simulator**: `/interview` | A tailored question bank, plus a mock-interview mode that scores your answers and shows a stronger version. |
| ✉️ | **Airmail Desk**: `/cover-letter` | A cover letter written for the role from the job description, your resume and the tone you pick. |
| 🛩️ | **The Hangar**: `/startups` | Discover early-stage startups. Upvote them, express interest and message the founders. |
| 💬 | **Gate Chat**: `/messages` | Real-time chat between founders and interested people, built on Supabase Realtime. |
| 🛋️ | **The Lounge**: `/community` | Posts, comments, likes and follows. No recruiters, no pitch threads, no crypto. |
| 🧳 | **Itinerary**: `/saved` | The roles you've saved, in one place. |

<p align="center">
  <img src="docs/screenshots/resume.jpg" alt="The Resume Scanner: 'Put your resume through security'" width="85%">
</p>

## Under the hood

| Layer | Tech |
|---|---|
| Framework | Next.js 16 (App Router), React 19, plain JavaScript |
| Styling & motion | Tailwind CSS 4, Motion, Lenis smooth scroll, a canvas split-flap renderer |
| Data & auth | Supabase: Postgres with row-level security, Auth (email + Google), Realtime |
| AI | Groq (`gpt-oss-120b` for the heavy tools, `gpt-oss-20b` for fast ones like pay estimates) |
| Maps | Mapbox GL JS |
| Job feeds | Adzuna, RemoteOK, Remotive, Himalayas, Arbeitnow, refreshed by a daily Netlify scheduled function |
| Hosting | Netlify |

Built to stay smooth on a phone: only `transform` and `opacity` are animated, motion respects `prefers-reduced-motion`, and every board is server-rendered as real, readable text before the animation layers on.

## Run it locally

```bash
git clone https://github.com/Aahil1369/opportumap.git
cd opportumap
npm install
npm run dev
```

Create a `.env.local` with:

```bash
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
GROQ_API_KEY=...
NEXT_PUBLIC_MAPBOX_TOKEN=...
ADZUNA_APP_ID=...
ADZUNA_APP_KEY=...
INGEST_SECRET=...        # protects the job-ingest endpoint
```

Then open [localhost:3000](http://localhost:3000). Tests run with `npm test` (Node's built-in test runner).

## Sister project

**[Migrova](https://github.com/Aahil1369/migrova)** handles the other half of moving countries: visas, relocation guides and finding legal help. OpportuMap is the departures board overhead; Migrova is the passport in your hand.

---

<div align="center">
Made by <a href="https://github.com/Aahil1369">Aahil Akbar</a>
</div>
