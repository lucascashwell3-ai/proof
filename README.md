# Proof

A hand-built portfolio of shipped products. **[Live site](https://lucascashwell3-ai.github.io/proof/)**

| Product | What it is | Links |
|---|---|---|
| **AlphaAlign** | A commercial intelligence platform for healthcare investors and leaders, founded and built by my dad. I advise on design, technology and operations. | [site](https://alphaalign.ai/) |
| **DATproof** | The case for digital credit and digital assets, with the record and the risks, for people and AI agents. Rebuilt daily. | [site](https://datproof.com/) · [repo](https://github.com/lucascashwell3-ai/datproof) |
| **Skillproof** | A malice-checked catalog of Claude skills, plus a skill that installs the right one into your setup. | [site](https://lucascashwell3-ai.github.io/Skillproof/) · [repo](https://github.com/lucascashwell3-ai/Skillproof) |
| **Modelproof** | Which AI model should you actually use? An independent, sourced decision tool. | [site](https://lucascashwell3-ai.github.io/modelproof/) · [repo](https://github.com/lucascashwell3-ai/modelproof) |
| rls-guard | An MCP server that audits your Supabase row-level security and hands you the fix SQL. | [npm](https://www.npmjs.com/package/rls-guard-mcp) |

## Pages

- `index.html`: the home page. A WebGL sky with the word "Welcome", then AlphaAlign, DATproof, Skillproof and Modelproof,
  each in its own product window with a "How it's built" note, then rls-guard.
- `who/index.html`: who makes these, and where to find him (GitHub, LinkedIn, X, email).

Plain HTML, CSS and JS. No framework, no build step, no runtime dependencies: GitHub Pages serves the repo
root as it is. Fonts are self-hosted in `assets/fonts/`. Every word and number shows with JS off, and the sky
falls back to CSS when WebGL is missing.

## DATproof and AlphaAlign windows

Each shows its own site's live share picture (`https://datproof.com/og.png`, redrawn by DATproof's daily build, and
`https://alphaalign.ai/home/preview.png`), so they stay current without an update here. The copies in `assets/img/` show
when an address can't be reached.

## Run and check

```bash
npm install                  # dev tools only: Playwright and Lighthouse
npx playwright install chromium
npm run serve                # http://127.0.0.1:8080
npm run verify               # every check
npm run verify -- --quick    # skip Lighthouse and the sunset scan
```

`verify` prints one line per check, PASS, FAIL or SKIP, and exits non-zero on any FAIL. It covers console
errors, phone-width overflow, visibility and paint with reduced motion and with JS off, the DATproof
and AlphaAlign windows' pictures and links, the hero's GPU time and fallbacks, the back/forward cache, every outside link,
and Lighthouse. The link check uses the installed Google Chrome. LinkedIn answers every automated client
with a 999, so that one link prints SKIP and needs a check by hand.
