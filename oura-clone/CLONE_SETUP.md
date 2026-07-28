# Oura Ring clone — setup & run guide

Target: **https://ouraring.com/**

This project is the [AI Website Cloner Template](https://github.com/JCodesMore/ai-website-cloner-template)
(MIT, © JCodesMore — see `LICENSE`), scaffolded and pre-verified so the clone runs
on your machine without setup surprises.

---

## Status: what is already done

| Step | State |
| --- | --- |
| Template scaffolded into `oura-clone/` | Done |
| `npm install` (236 packages) | Done, clean |
| `npm run build` on the base scaffold | **Passes** — Next.js 16.2.1, 4 static pages |
| `/clone-website` skill installed at `.claude/skills/clone-website/` | Done |
| Output dirs (`docs/research/components/`, `docs/design-references/`) | Created |
| Reconnaissance pass against ouraring.com | **Not done — see below** |

### Why recon was not run here

This project was prepared in a sandboxed cloud container whose egress policy
returns `403` on `CONNECT ouraring.com:443`. Confirmed two ways:

```
curl https://ouraring.com/   -> 000 (no connection)
WebFetch https://ouraring.com/ -> 403 Forbidden
```

Reachable hosts in the same container (github.com, fonts.googleapis.com) respond
normally, so this is a host-level policy denial, not a broken proxy.

The clone pipeline is built on live inspection — full-page screenshots,
`getComputedStyle()` values, asset downloads, scroll/click/hover sweeps. None of
that is possible without reaching the site, and the skill is explicit that
approximating values instead of extracting them produces a clone that looks
plausible and is wrong. So the recon and build phases are left for your machine,
which has unrestricted access.

---

## Run it on your Mac

**1. Get this project**

```bash
git clone https://github.com/lucasdvsf02626/agent-browser.git
cd agent-browser
git checkout claude/website-cloner-setup-qq6iju
cd oura-clone
```

**2. Install dependencies**

```bash
npm install
```

**3. Start Claude Code with Chrome control**

```bash
claude --chrome
```

`--chrome` is what satisfies the skill's pre-flight requirement for browser
automation. Without it the skill will stop and ask you to connect a browser tool.

Pick the most capable Opus model your plan offers when prompted.

**4. Run the clone**

```
/clone-website https://ouraring.com/
```

Start with the homepage alone. Once it looks right, add more pages:

```
/clone-website https://ouraring.com/ https://ouraring.com/product/rings
```

**5. Preview**

In a second terminal tab, leaving Claude Code running:

```bash
cd agent-browser/oura-clone
npm run dev
```

Then open http://localhost:3000

---

## Corrections to the walkthrough guide

Points where the guide differs from what this project actually needs:

- **Run from `oura-clone/`, not the repo root.** The `/clone-website` skill lives in
  `oura-clone/.claude/skills/`. Launching `claude` from the repo root will not find it.
- **Node 22 is sufficient.** `package.json` declares `engines: node >=24` and the
  build was verified passing on Node 22.22.2. Node 24 only silences the
  `EBADENGINE` warning. Do not let that warning stop you.
- **No `git clone` of the template needed.** The guide's Step 2 clones the template
  into `my-clone/`; that is already done here as `oura-clone/`. The template's own
  README also asks people to use GitHub's *Use this template* button rather than
  cloning it directly.
- **Model naming.** The guide says "Opus 4.6"; take whichever current Opus your plan
  exposes — the guide's own fallback advice is to pick the most capable available.

## If the run stops partway

Re-running is the intended recovery, exactly as the guide says:

```
/clone-website https://ouraring.com/
```

Extraction artifacts persist in `docs/research/`, so a re-run does not start over.

## Scope note

ouraring.com is a live commercial site with trademarked branding. The template's
license covers this workflow for learning, migration, and recovering lost source —
not for republishing the result as Oura or passing the design off as your own. Swap
the branding in `public/` and `src/app/globals.css` before the clone goes anywhere
public.
