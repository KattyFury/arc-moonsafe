# HANDOFF: MoonSafe

State as of 2026-12-09. **Hieu decided to rebuild MoonSafe from scratch.** Decisions below are agreed in chat but NOT yet written into `docs/CORE.md` or a spec. No code changed.
Previous state (V1/V2, Vault V2, Privy): [docs/archive/handoff-through-2026-12-09.md](docs/archive/handoff-through-2026-12-09.md).

## Next

1. **Latch access:** ask Hieu to approve sending the beta access request (POST `https://latch-beta.rialo.io/access-requests`, `{email, note}`) and which email. Proposed note: "MoonSafe: personal finance agent on Arc; route Claude API calls through Latch with spend limits."
2. Write the rebuild spec + update `docs/CORE.md` (sections 2, 3, 7 change: no vault, declared fund) for Hieu to approve.
3. Only after approval: Arc Studio scaffolds the app (costs credits, ask first), pull into this repo over the old code.

**Agent model for the rebuild (2026-12-15): `gpt-5.6-luna` looks good to Hieu.** Scan: [docs/evals/model-scan-2026-12-15](docs/evals/model-scan-2026-12-15/README.md), 39/39, 4.8 s, $0.22 per 1,000 short replies on the MOI gateway. This would replace Claude Haiku (CORE section 12); CORE and app code not changed yet.

Before building on it: retest multi-turn with the full rebuild rules; decide where to call it (MOI keys expire weekly, so not for the live app; OpenAI direct price and data terms not checked); Latch decision assumed Claude.

## Rebuild decisions (Hieu, 2026-12-08/09)

- **Keep:** chat agent (Claude Haiku, 20 msgs/day); path per CORE section 11; sinking funds, lessons, knowledge page; 5-tab Figma UI; all CORE agent rules, 4 buckets, age split, crypto max 50% of rest, high-interest debt first, no investing talk until fund full, English-only app, 18+.
- **Onboarding:** agent asks a few things at a time in chat; never a dry table/form.
- **Money:** emergency fund and bank cash are **self-declared, trusted**. No vault, no bank verification (Primus, zkPDF, Reclaim all dropped).
- **Wallet:** Circle User-Controlled Wallets, **PIN only** (3 wrong = 30 min lock; recover with 2 security questions; lose both = wallet lost). Circle OTP/SSO accounts cannot have a PIN.
- **Login:** own email 6-digit OTP, copy ezwallet (`/api/auth`, `/api/session`, see `arc-ezwallet/SECURITY.md`). Privy removed.
- **Data:** stored on Cloudflare, gated/encrypted by a Circle PIN signature (ezwallet `/api/sync` pattern). Open: ezwallet only gates access; real encryption needs a deterministic signature, unverified. Chat content still goes to Claude in plain text.
- **Invest:** buy/sell in-app, **Arc only** (coins like cirBTC now; leave room for tokenized stocks later).
- **Agent security:** **Rialo Latch** in front of the Claude API (key held in Latch, `lat_` token, daily spend ceiling, endpoint allowlist). Latch tx signing uses Privy server wallets, not Circle, Arc not mentioned: use Latch for Claude calls only. Docs: https://onlatch.com/docs. Private beta, invite only; no pricing or retention policy published.
- **Build:** Arc Studio scaffolds, overwrite `arc-moonsafe` (old code stays in git). Hieu wants Arc Studio for tech questions. CLI 1.2.2 installed, `arc-studio whoami` OK; `skills install` failed (no Claude Code CLI on this PC).
- **Host:** Cloudflare Pages. New app replaces moonsafe.app directly.
- **V1 users:** factory `0xA9A5…E10A` on Arc mainnet created **1 vault** (2026-10-29, owner `0xEb2D…52F6` = Hieu), balance 0. No real vault users, so no withdraw page or notice needed.
- No deadline.

## Live (unchanged until rebuild ships)

| Site | Pages project | Deploy |
|---|---|---|
| moonsafe.app + www | `moonsafe` | `bun run cf:deploy` with `VITE_NETWORK=mainnet VITE_FACTORY_ADDRESS=0xA9A5447a1Dd9874c25238d69E285249Fa1c9E10A`. Ask Hieu first. |
| test.moonsafe.app + v2.moonsafe.app | `moonsafe-v2` | `node scripts/deploy-v2.mjs` |

## Notes

- Project `CLAUDE.md` still says local path / keys at `D:\Files\Claude\`; real root is `D:\Codes`. Not fixed.
- Hieu chats in Vietnamese during this rebuild Q&A, one question at a time.
