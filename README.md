# AI SDLC Metrics & KPIs Map

**Live site: https://vishalkhondre.github.io/ai-sdlc-kpis-map/**

A vendor-neutral reference for measuring the AI SDLC: which metrics show whether AI is improving
software delivery, how each is defined and measured, and what each cannot tell you. One overview map
of five dimensions is the front door; every metric on it leads to its own page.

Sister site: [The AI SDLC Map](https://vishalkhondre.github.io/ai-sdlc-map/).

## Build

```bash
pip install -r scripts/requirements.txt
python site/generate.py --preview     # review build into _site/, open _site/index.html
python site/generate.py               # release build (refuses provisional content)
python -m unittest discover -s scripts/tests -v
python scripts/check_browser.py
```

| Path | Holds |
|---|---|
| `content/map.yml` | The topic inventory: dimensions, groups, metrics, stable IDs |
| `content/site.yml` | Site identity and purpose routes |
| `content/metrics/` | The 49 metrics as YAML, one file per dimension |
| `content/references.yml` | Every cited source and the claims it was checked for |
| `content/glossary.yml` | Glossary terms |
| `content/pages/` | Supporting pages: frameworks, measuring impact, what changed |
| `content/diagrams/` | Systems-view figures as SVG source |
| `templates/pages/` | Page-type templates |
| `site/` | Generator, styles and scripts (design system v1.0) |
| `scripts/` | Tests and browser checks |
| `project/` | Goal, ground rules, status, decisions: start at `CLAUDE.md` |

## Licence

Prose, diagrams and data in `content/` are CC BY 4.0. Tooling (`site/`, `scripts/`, `.github/`) is
MIT. See `LICENSE`. By Vishal Khondre.

## Cite

<p align="center">
<em>AI SDLC Metrics &amp; KPIs Map: What to measure when AI joins software delivery</em>, 2026.<br><br>
<img src="https://visitor-badge.laobi.icu/badge?page_id=vishalkhondre.github.io.ai-sdlc-kpis-map&left_text=visitors&left_color=%2371717A&right_color=%233F3F46" alt="Visitor count">
<a href="https://vishalkhondre.github.io/ai-sdlc-kpis-map/"><img src="https://img.shields.io/badge/site-live-4C66E6" alt="Site: live"></a>
<img src="https://img.shields.io/badge/topic-AI%20SDLC%20metrics-4C66E6" alt="Topic: AI SDLC metrics">
<img src="https://img.shields.io/badge/metrics-49-2B3A99" alt="49 metrics">
<a href="https://creativecommons.org/licenses/by/4.0/"><img src="https://img.shields.io/badge/content-CC%20BY%204.0-0B4F63" alt="Content: CC BY 4.0"></a>
<a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/code-MIT-0B4F63" alt="Code: MIT"></a>
<br><sub>© 2026 Vishal Khondre · <a href="https://www.linkedin.com/in/vishal-khondre-3a5980a/">LinkedIn</a> · <a href="https://github.com/vishalkhondre">GitHub</a> · Content CC BY 4.0, code MIT. GitHub's "Cite this repository" button reads <code>CITATION.cff</code>.</sub>
</p>
