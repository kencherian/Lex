# Lex — Adversarial Legal Argument & Cross-Examination Simulator

**Lex** is an AI-powered courtroom simulation and legal argument stress-testing platform built for junior litigators, law students, and advocacy teams. It pairs a multi-persona adversarial engine (Opposing Counsel, Presiding Judge, and Sworn Witnesses) with structured evidence inspection, chronological fact auditing, and post-hearing IRAC/motion generation.

---

## Core Capabilities

- **Three Hearing Simulation Modes**
  - **Trial Cross-Examination (`cross_exam`):** Balances live witness questioning on the stand with real-time evidentiary objections and rebuttals from Opposing Counsel.
  - **Witness Deposition (`witness_deposition`):** Tests sworn deponents with distinct behavioral profiles (`evasive`, `hostile`, `expert_technical`, `whistleblower`), dynamic credibility scoring, and prior-affidavit impeachment alerts.
  - **Oral Argument (`oral_argument`):** Direct appellate-style questioning before the Bench under configurable judicial temperaments (`textualist`, `proceduralist`, `impatient`, `debate_oriented`) and evaluator standards (`strict_bench` vs. `jury_simulation`).
- **Structured Legal Analysis Workspace**
  - **Evidence & Metadata Audit Carousel:** Inspect exhibits, verify chain-of-custody headers (`DKIM`, `IP`, `MD5`), cite records directly into arguments, or extract facts to the timeline.
  - **Chronological Fact Timeline:** Filter case events by evidentiary status (`Admitted`, `Disputed`, `Critical`) and cite timeline milestones in real time.
  - **Legal Claim & Burden Matrix:** Side-by-side comparison of Petitioner stances, Respondent defenses, evidential weights, and governing statutory rules (UCC, FRE, Restatement).
  - **Guided Strategy Sequence:** Step-by-step hearing preparation checklist with one-click rebuttal execution.
  - **Hearing Intelligence & Exporter Modal:** Generates formatted courtroom transcripts, judicial post-mortem analytics, Motion for Summary Judgment / Motion in Limine drafts, and IRAC briefs.

---

## Tech Stack & Architecture

- **Frontend:** React 19, TypeScript, Vite 6, Tailwind CSS, Lucide Icons, Web Speech API (`speechSynthesis`)
- **Backend:** Node.js, Express, `esbuild` production server bundle
- **AI Engine:** Google GenAI SDK (`@google/genai`) powering structured persona responses and credibility scoring via `/api/simulate-cross-exam`
- **CI / Governance:** GitHub Actions (`typecheck-and-build`), conventional commits, Issue-Driven Development (IDD), and strict branch protection

```text
Lex/
├── .github/                  # PR & Issue templates + GitHub Actions CI gate
├── src/
│   ├── components/           # ChatMessage, Header, Sidebar, ScoreCard, InputBox,
│   │                         # Carousel, Timeline, DataTablesAndCallouts,
│   │                         # SequenceWorkflow, FollowUpChips, TranscriptModal
│   ├── data/
│   │   └── presets.ts        # Curated legal hearing scenarios & witness personas
│   ├── App.tsx               # Multi-mode simulation state & API orchestration
│   ├── main.tsx              # React 19 entry mount
│   └── types.ts              # Strict TypeScript domain contracts
├── server.ts                 # Express API server & Gemini integration
├── .env.example              # Environment variable template
├── vite.config.ts            # Vite bundler configuration
└── tsconfig.json             # Strict TypeScript compiler configuration

Local Setup & Development
Prerequisites
Node.js v20+ and npm v10+

A valid Google Gemini API Key

1. Clone & Install Dependencies
Bash
git clone [https://github.com/kencherian/Lex.git](https://github.com/kencherian/Lex.git)
cd Lex
npm install
2. Configure Environment Variables
Copy .env.example to .env (never commit .env to version control) and add your API key:

Bash
cp .env.example .env
Code snippet
GEMINI_API_KEY=your_gemini_api_key_here
PORT=3000
3. Run Locally
Bash
npm run dev
Open http://localhost:3000 (or the Vite dev URL shown in your terminal) to launch the workspace.

4. Type-Check & Production Build
Bash
npx tsc --noEmit
npm run build
License
Distributed under the MIT License. See LICENSE for details.


Stage and commit `README.md`:
```powershell
git add README.md
git commit -m "docs(readme): add Lex architecture guide, features and local setup instruction.