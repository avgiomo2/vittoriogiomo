# Vittorio Giomo + TESSUTECA

One repository, two independent static websites and shared colour/trend research.

- `sites/vittoriogiomo/` — V09 editorial site with animated six-colour palette.
- `sites/tessuteca/` — experimental archive demonstration with sample filters (CSS placeholders, not real catalogued records).
- `research/COLOUR_TRENDS_REFERENCES.md` — cumulative forecasting, textile design, trend intelligence, digitisation and archive directory.
- `research/VITTORIO_PUBLIC_RECORD_2026-12-30.md` — sourced public biography, press, institutional evidence, initiatives, social channels and verification register.\n- `research/VITTORIO_BIOGRAPHY_AND_CHRONOLOGY.md` — working short/medium biography, career timeline, speaking and publication record, evidence status and priority document requests.

## Vittorio Giomo — positioning note

LinkedIn positioning phrase supplied by Vittorio: **“Sustainable Thinker Community”**. Treat this as an important messaging reference for the biography and editorial positioning. Before publishing it as a formal title or affiliation, verify the exact LinkedIn profile URL and the phrase's context (headline, community affiliation or descriptive wording).

The editorial direction should connect colour forecasting, textile culture, sustainability and material evidence through Vittorio's own experience and original research. Historical roles and institutional affiliations must be supported by dated primary sources before publication.

## Netlify configuration

Connect this repository twice, creating two **independent** Netlify projects from `main`:

| Project | Base directory | Build command | Publish directory |
| --- | --- | --- | --- |
| Vittorio Giomo | `sites/vittoriogiomo` | none | `.` |
| TESSUTECA test | `sites/tessuteca` | none | `.` |

If Netlify wants a repository-relative publish directory and no base directory, use `sites/vittoriogiomo` or `sites/tessuteca` respectively. Do not set both the base and the repository-relative publish directory.

Both sites are prototypes. Cross-site links will be enabled after actual deployment URLs are assigned. Do not claim official Pantone matching for RGB palette studies. Biographical details and archive counts require verification before publication.
