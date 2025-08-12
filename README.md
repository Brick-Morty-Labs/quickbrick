# quickbrick
Text-to-build LEGO®-style models &amp; printable instructions (research/education)
# Brick & Morty Labs

We prototype tools that turn simple text prompts into **buildable, LEGO®-style brick models** and printable instructions.

> **Status:** early prototype. Target output: valid LDraw (`.ldr`) models ≤ 400 parts, plus parts lists (BrickLink/Rebrickable) and instruction PDFs.

## What we’re building
- **Text → Model:** prompt to LDraw (`.ldr`)
- **Parts list:** BrickLink wanted list XML + Rebrickable mapping
- **Instructions:** PDF via BrickLink Studio (import `.ldr`, auto-generate steps, export PDF)
- **Constraints:** ≤ 400 pieces, limited color palette for simplicity

## Tech
- **Next.js** app (UI + API routes)
- **Supabase** (DB + Storage)
- **BrickLink/Rebrickable** integrations (parts mapping/pricing)
- **Model backends:**
  - *Primary (when allowed):* BrickGPT (domain model for LEGO®-style output)
  - *Fallbacks:* procedural “QuickBuild” generator and/or open-model alternatives

## Local dev (brief)
```bash
# env
cp .env.local.example .env.local
# add SUPABASE_URL, SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE
# BRICKGPT_URL=http://127.0.0.1:8000
# (optional) DEMO_MODE=true
# (optional) GEN_BACKEND=procedural|auto|brickgpt

npm install
npm run dev
