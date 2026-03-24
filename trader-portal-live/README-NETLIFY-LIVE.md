# Trader Portal — Netlify Live Update Plan

This folder describes the recommended path for turning the current snapshot portal into a true live-update portal on Netlify.

## Recommended architecture

### Frontend
- Netlify-hosted static site (the current dashboard UI)

### Live data endpoint
- A hosted JSON file at a stable URL, for example:
  - `/live/trader.json`

### Update flow
1. Trader updates `TRADE_STATE.md`
2. Local sync script generates fresh `trader.json`
3. Updated `trader.json` is pushed to the hosted Netlify site
4. Dashboard fetches that JSON periodically (e.g. every 15–30 seconds)

## Easiest practical Netlify approach

### Option A — Manual/semiautomatic deploys (simplest)
- Keep the portal on Netlify
- Rebuild `live/trader.json`
- Re-upload the site / redeploy after changes

### Option B — Deploy hook (better)
- Create a Netlify site linked to a Git repo or deploy hook
- Update portal files locally
- Trigger a Netlify rebuild automatically when `trader.json` changes

### Option C — Real API/backend (best)
- Use a separate hosted endpoint / function to serve live trader JSON
- Netlify frontend fetches that endpoint directly
- No full site redeploy needed

## What the assistant prepared
- `live/index.html` — live-fetching dashboard shell
- `live/trader.json` — current sample trader snapshot
- `live/rebuild_live_json.py` — rebuilds `trader.json` from `../TRADE_STATE.md`

## What the user needs to do next on Netlify
1. Create or reuse a Netlify site
2. Upload/deploy the `portal/live/` folder contents
3. If wanting real live updates, choose one of:
   - keep redeploying updated `trader.json`
   - connect repo + deploy hook
   - add a separate live JSON/API publisher

## Honest limitation
Netlify static hosting alone does not magically make trader state live. It needs either:
- repeated redeploys of updated JSON, or
- a separate hosted live JSON/API endpoint.
