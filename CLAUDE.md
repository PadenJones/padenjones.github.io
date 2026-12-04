# Resume Workspace

This repo is a springboard for creating tailored resumes for specific job postings. It holds
Paden's complete, verified career history in a form Claude can select from and reframe. When
Paden shares a posting, use this repo to produce a resume (or cover letter) whose bullets are
high-impact, keyword-matched, and fully truthful.

## Repo map

| Path | Purpose |
|---|---|
| `README.md` | Profile overview: header, skills, an index of every job, education |
| `experience/YYYY-MM-<company-slug>/README.md` | Full detail for one job: the source of truth for bullets |
| `methodologies/` | Bullet-writing frameworks: `xyz.md`, `par.md`, `star.md` |
| `templates/Resume - Paden Jones.docx` | Layout template for designed resumes: formatting only |
| `index.html` | Public resume page on GitHub Pages (padenjones.github.io), mirroring the current Word resume |
| `.secrets.md` | Private details (email, phone, other secrets) for resume headers; gitignored, never commit or publish |
| `.secrets.md.bak` | Redacted, tracked copy of `.secrets.md` showing its fields; update both together |
| `_config.yml` | GitHub Pages config; excludes Claude's working files from the published site |
| `output/<company>/<job-id>/` | Tailored output per posting: resume, cover letter, saved posting (created by `/tailor`) |
| `.claude/skills/tailor/` | The `/tailor` skill: job URL in, tailored resume and cover letter out |

## Remotes

This repo is mirrored to two GitHub repos, and every push must go to both:

- `PadenJones/resume`: the main archive (and the only fetch source)
- `PadenJones/padenjones.github.io`: serves `index.html` at https://padenjones.github.io/

`origin` has both as push URLs, so a plain `git push` updates both. Don't remove either push
URL or push to only one; if a push to one fails, re-push so they stay in sync. Make changes
locally, not through GitHub's web editor, since web edits land in only one repo. Commit and
push only when Paden asks.

## Creating a tailored resume

1. **Analyze the posting.** Pull out the required and preferred skills, the seniority, the
   domain, and the language the posting repeats. These are the keywords and priorities the
   resume must answer.
2. **Read the source.** Read `README.md` and every `experience/*/README.md` in full. Do not
   work from memory or from earlier resumes.
3. **Map requirements to evidence.** For each priority in the posting, find the accomplishments
   that prove it. List any requirement with no supporting evidence as a gap.
4. **Select and order.** Choose the most relevant bullets for each role (typically 3–5 for
   recent roles, 1–2 for older ones; internships may be dropped for senior postings). Lead each
   role with the bullet that best matches the posting's top priority.
5. **Write the bullets with the methodologies.**
   - Resume bullets use **X-Y-Z** (`methodologies/xyz.md`): result first (X), measured by a
     metric (Y), achieved by a specific action (Z). Example: "Cut dashboard build time by 70% by
     building a real-time, event-driven dashboard platform (WebSockets, Redis caching)."
   - Cover letters and narrative writing use **PAR/CAR** (`methodologies/par.md`).
   - Interview prep uses **STAR** (`methodologies/star.md`).
   - Reframe toward the posting's language (e.g. "observability" vs. "monitoring") only where
     the underlying fact is identical. Never change a metric, scope, or technology.
6. **Ask about format.** Ask Paden whether he wants plain Markdown or a designed resume before
   generating. Don't assume. For a designed resume, build from
   `templates/Resume - Paden Jones.docx`: keep its layout, fonts, spacing, and section order,
   and replace all of its text with the tailored content. The template is for formatting only;
   never take content from it, since `experience/` is the source of truth. Its email and phone
   are `[email]` and `[phone]` placeholders; fill them from `.secrets.md`.
7. **Save and report.** Save to `output/<company>/<job-id>/` as `resume.md` or
   `resume.docx` (and `cover-letter.md` if written). Then tell Paden which priorities the resume covers, which
   gaps you found, and any bullets you reframed.

### Truthfulness

Every line in a tailored resume must trace back to something in `experience/`. Never invent
experience, metrics, technologies, titles, or dates. If the posting asks for something the repo
doesn't cover, flag it as a gap and ask Paden; don't fill it.

## Bullet quality checklist

Apply this to every bullet, both in `experience/` and in tailored output:

- **X-Y-Z, result first.** Lead with the impact and metric; one or two lines; no setup or
  implementation detail.
- **Quantify.** Use numerals ("5 engineers", "$200K/year", "20M users") and phrase changes with
  "by" ("cut costs by 30%", "accelerated releases by 4x").
- **Name the technology** where it's confirmed for that job (e.g. "core .NET/C# warehouse
  system", "Redis caching"). Never add one that isn't.
- **Write for recruiters.** No internal system names, site codes, or company-only jargon (say
  "four disconnected warehouse systems", not their names).
- **Strong verbs.** Start with an action verb (Led, Built, Cut, Increased); avoid "Responsible
  for" or "Helped with" unless the contribution truly was partial.
- **No duplication.** Each piece of work appears in one bullet; merge related results into it.
- **No other people's names** or personal information; describe people by role ("a peer
  engineer").

## Maintaining the source files

### `README.md`

- Header: Name, Role, Experience (years), Education, LinkedIn.
- Skills, then an Experience index (newest first), then Education.
- Each index entry lists Role, Company, Location, Dates, Stack (major frameworks only), and
  Details (a link to its experience README). Keep it in sync with `experience/`.
- Formatting: bold `**Label:**` fields, one per line; every line in a block except the last ends
  in two spaces (Markdown line break). Horizontal rules separate sections and jobs.

### `experience/<dir>/README.md`

- Directory name: `YYYY-MM-<company-slug>`, using the start date.
- A `# Company` title, then bold one-per-line fields (two-space line breaks): **Role**,
  **Company**, **Industry**, **Location**, **Dates** (`Month YYYY - Month YYYY`). No YAML
  frontmatter. Internships are marked "(Intern)" in the Role.
- Sections, in order:
  - **Summary:** 2–3 plain-language sentences, no internal jargon.
  - **Tech Stack:** Languages, Frameworks, Data, Tooling, Integrations (omit empty categories).
  - **Accomplishments:** the master list of bullets for the job, following the checklist above,
    ordered from most to least impressive (dollar impact, scale, and leadership first; routine
    duties last). Paden sometimes orders or words bullets himself; keep his order and wording,
    and add technology names only when asked.
  - **Team & Scope:** bold-labeled bullets in this order, omitting any with no known data:
    **Scale**, **Team**, **Leadership**, **Collaboration**. Cover only Paden's immediate team
    (peers, people he led or mentored); leave out executives (CTO, VP, owner).

### Updating history

When Paden shares new experience, add it to the matching experience README following the rules
above. For a new job, create its directory and README and add an entry to the top-level
`README.md`. Never remove an accomplishment unless Paden asks; capture everything, since a
future posting may care about it. When sources disagree on a number, ask Paden rather than
guessing.
