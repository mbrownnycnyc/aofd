# AOF Defense Program &mdash; architecture site

A static site capturing the architecture and reasoning behind the AOF defense program and its
three cooperating systems: **ANTEX** (inline deception), **GTFO** (out-of-band containment) and
**ARTREKHA** (governed adversary emulation driving the **ARTEX** agent).

The site is built around the four-pronged premise: external attack surface control, vulnerability
management, incident management, and deception &mdash; four elevations of one defensive lifecycle.

## Pages

| File | Contents |
|------|----------|
| `index.html` | High-level intro, elevator pitch, the four-prong premise at a glance |
| `four-prongs.html` | The *what* &mdash; the full four-pronged framework and how the prongs relate |
| `architecture.html` | The *how* &mdash; components of each system, topology, one attack end to end |
| `dependencies.html` | External dependencies, trust boundaries and failure modes |
| `attacker-governance.html` | The governed model layer, and the decision record rejecting an abliterated model |

No build step and no framework &mdash; plain HTML + one stylesheet (`css/site.css`) and inline SVG
diagrams, so it serves as-is from any static host.

## Publishing to GitHub Pages

This is a public-facing site. **It deliberately contains no internal IPs, hostnames, or credentials**
&mdash; concrete addressing stays in the internal runbook. Keep it that way before publishing.

**Option A &mdash; project repo, Pages from root:**

```
git init
git add .
git commit -m "AOF defense program architecture site"
git branch -M main
git remote add origin git@github.com:<you>/<repo>.git
git push -u origin main
```

Then in the repo: **Settings &rarr; Pages &rarr; Source: Deploy from a branch &rarr; `main` / `/ (root)`**.
It will serve at `https://<you>.github.io/<repo>/`.

**Option B &mdash; user site:** push to a repo named `<you>.github.io` to serve at the domain root.

The `.nojekyll` file is included so GitHub Pages serves every file verbatim without running Jekyll.

## Local preview

```
python3 -m http.server -d . 8000
# open http://localhost:8000
```
