# CLAUDE.md

Guidance for Claude Code (or any coding agent) working in this repository.

## What this repository is

`civel-adv-os-marketplace` is a **Claude Code plugin marketplace** — a catalog repo that
Claude Desktop/Code reads via `.claude-plugin/marketplace.json` to discover and install
plugins. It currently publishes exactly one plugin: **`civel-adv-os`** ("Civil Litigation
Master"), a Brazilian civil-litigation ("contencioso cível") legal-practice plugin built
entirely out of Markdown skill/command definitions plus large reference-law text files.

There is no application code (no JS/TS/Python source, no package manager, no build system,
no test suite, no CI config). The repository *is* the product: a structured set of
Markdown files and JSON manifests that Claude reads at runtime to behave like a Brazilian
civil-litigation practice assistant.

Everything user-facing — descriptions, skill content, commands, legal commentary, commit
messages — is written in **Brazilian Portuguese**. Keep new content in Portuguese to match
the existing corpus unless explicitly asked otherwise.

## Repository layout

```
.
├── .claude-plugin/
│   └── marketplace.json        # Marketplace manifest — lists the plugin(s) this repo publishes
├── LICENSE                      # MIT, (c) Sbroggio Advocacia & IA Combativa
├── README.md                    # Marketplace-level install instructions (pt-BR)
└── civel-adv-os/                # The single published plugin
    ├── .claude-plugin/
    │   └── plugin.json          # Plugin manifest (name, version, description, author)
    ├── CLAUDE.md                 # Plugin-local rules — extends this file, see below
    ├── LICENSE                   # MIT (same owner)
    ├── README.md                 # Plugin-level overview (pt-BR)
    ├── commands/                 # 16 slash commands (`/civel-master`, `/inicial`, ...)
    │   └── *.md                  # Each has YAML frontmatter + a protocol body
    ├── context/                  # Reference/knowledge base consulted by skills
    │   ├── cpc-13105-15.md              # CPC/2015 consolidated (~845 KB)
    │   ├── cc-10406-02.md               # CC/2002 consolidated (~750 KB)
    │   ├── cpc-cc-alteracoes-recentes.md  # Recent reforms / legal-currency notes
    │   ├── jurisprudencia-civel.md       # Vetted case-law corpus (✅/🟡/❌ tags)
    │   ├── metodologia-civel.md          # The map: layers, skills, workflow, golden rules
    │   └── recursos-tutelas-civel.md     # Appeals/injunctive-relief reference
    ├── hooks/
    │   └── hooks.json             # SessionStart hook — prints an activation banner
    └── skills/                    # 64 skill directories, one per legal task
        └── <skill-name>/SKILL.md  # YAML frontmatter (name, description) + skill body
```

## Marketplace vs. plugin manifests

- **`.claude-plugin/marketplace.json`** (repo root) — the marketplace manifest. Schema:
  `$schema`, `name`, `description`, `owner`, and a `plugins[]` array. Each entry has
  `name`, `source` (relative path to the plugin's directory), `description`, `author`.
  To publish an additional plugin from this marketplace, add a new top-level directory
  (mirroring `civel-adv-os/`'s shape) and append an entry here pointing at it via `source`.
- **`civel-adv-os/.claude-plugin/plugin.json`** — the plugin manifest: `name`, `version`
  (semver, currently `1.0.0`), `description`, `author`. Bump `version` when the plugin's
  skill set or behavior changes meaningfully (the two existing commits show this pattern:
  `v0.1` initial marketplace → `v1.0.0` for the full 64-skill plugin).

Keep the long `description` fields in both manifests in sync with the plugin's actual
coverage (they currently both enumerate the 9 skill layers) — outdated descriptions are
what a user browsing the marketplace sees before installing.

## Skills (`civel-adv-os/skills/*/SKILL.md`)

64 skills organized into 9 layers ("camadas"), documented in
`civel-adv-os/context/metodologia-civel.md`:

- **Camada 0 — Orquestração/QA:** `civel-master`, `civel-onboarding`, `triagem-civel`,
  `memoria-de-caso-civel`, `estilo-civel`, `suprema-corte-civel`.
- **Camada 1 — Fundação:** `base-legal-cpc`, `base-legal-cc`, `jurisprudencia-civel`,
  `validador-civel`.
- **Camada 2 — Gestão processual transversal:** `tempestividade-civel`,
  `gratuidade-e-impugnacao`, `competencia-e-foro`, `preliminares-civel`, `valor-da-causa`,
  `estrategia-processual`, `cronologia-e-providencias`.
- **Camada 3 — Tutelas:** `tutela-urgencia`, `tutela-evidencia`.
- **Camada 4 — Conhecimento/1º grau:** `peticao-inicial-civel`, `emenda-inicial`,
  `contestacao-civel`, `reconvencao`, `replica-civel`, `revelia`, `saneamento`,
  `producao-de-provas`, `audiencia-conciliacao-mediacao`, `audiencia-instrucao`,
  `razoes-finais-memoriais`, `resumo-de-ata`.
- **Camada 5 — Ações cíveis:** `acao-indenizatoria`, `obrigacao-fazer-nao-fazer`,
  `resolucao-rescisao-contratual`, `revisional-contratual`, `cobranca-e-monitoria`,
  `consignacao-em-pagamento`, `acao-declaratoria`, `anulatoria-negocio-juridico`,
  `possessorias`, `usucapiao-judicial`, `reivindicatoria-petitoria`, `exigir-contas`,
  `embargos-de-terceiro`, `acao-rescisoria`, `producao-antecipada-de-provas`.
- **Camada 6 — Recursos:** `embargos-de-declaracao`, `agravo-de-instrumento`,
  `agravo-interno`, `apelacao-civel`, `recursos-excepcionais`,
  `agravo-em-recurso-excepcional`, `admissibilidade-e-tempestividade-recursal`,
  `contrarrazoes`.
- **Camada 7 — Cumprimento & Execução:** `cumprimento-de-sentenca`,
  `impugnacao-ao-cumprimento`, `penhora-e-expropriacao`, `defesa-do-executado`,
  `idpj-e-fraude-a-execucao`, `medidas-executivas-atipicas`.
- **Camada 8 — Incidentes:** `suspeicao-impedimento`, `conflito-de-competencia`,
  `irdr-iac`, `incidentes-probatorios-e-exibicao`.

Each `SKILL.md` follows the same shape:
- YAML frontmatter with `name` and a long `description` written to trigger on natural
  Portuguese phrasing (mentions the situations/keywords that should activate the skill).
- A body with: which `context/` attachments are required, the skill's objective, its
  step-by-step methodology, its mandatory final deliverable, and a "Guard" section
  describing safety/quality constraints.
- Directory name == the `name` field == kebab-case, matching the concept it covers
  (e.g. `agravo-de-instrumento/SKILL.md`).

`civel-master` is the single entry-point orchestrator ("porta única"): it reads
`context/metodologia-civel.md`, routes through `triagem-civel` for classification, loads
`memoria-de-caso-civel` for case state, always forces the transversal skills (Camada 2)
before any drafting, and gates every deliverable through `suprema-corte-civel` (an R1–R4
quality/anti-hallucination check) before it's considered done.

## Commands (`civel-adv-os/commands/*.md`)

16 slash commands (`acao`, `audiencia`, `civel-master`, `contestacao`, `cumprimento`,
`execucao`, `gratuidade`, `incidente`, `inicial`, `recurso`, `revisao-final`,
`start-civel`, `status-civel`, `tempestividade`, `triagem-civel`, `tutela`). Each file has:
- Frontmatter: `description`, `allowed-tools` (typically `Read, Write, Edit, Bash, Glob,
  Grep`), `argument-hint`.
- A body stating which skill the command hands off to and the protocol it follows,
  referencing `$ARGUMENTS` for user input.

Commands are thin dispatchers — they document intent and delegate to a named skill; they
don't contain legal logic themselves.

## `context/` reference files — read carefully, don't dump

`context/cpc-13105-15.md` (CPC/2015, ~845 KB) and `context/cc-10406-02.md` (CC/2002,
~750 KB) are full consolidated statute texts. The explicit, repeated convention across
`civel-adv-os/CLAUDE.md` and every skill that cites law is:

> **Locate the article by grep, then read only that range — never dump the whole file
> into context.**

The smaller `context/` files (`cpc-cc-alteracoes-recentes.md`, `jurisprudencia-civel.md`,
`metodologia-civel.md`, `recursos-tutelas-civel.md`) are normal-sized and can be read in
full when relevant.

## Legal-currency notes (do not get these wrong)

The plugin encodes specific, date-sensitive legal facts that any agent touching legal
content must respect:
- **CC/2002 is currently in force.** The "Reforma do CC" is **PL 4/2025**, still in
  congressional process — never cite it as enacted law.
- **Lei 14.879/2024** changed forum-selection clauses (CPC art. 63 §§1º/5º).
- **Lei 14.939/2024** changed local-holiday handling in appeal admissibility (CPC art.
  1.003 §6º), per STJ Corte Especial AREsp 2.638.376 (2025).
- **EC 136/2025** concerns precatórios (CF arts. 100/165) and does **not** alter the CPC.
- Procedural deadlines run in business days (CPC art. 219); default 15 days, embargos de
  declaração 5 days, doubled for Fazenda Pública (183)/MP (180)/Defensoria (186)/multiple
  co-litigants (229, not in fully-electronic proceedings).

These facts live in `civel-adv-os/context/cpc-cc-alteracoes-recentes.md` and are
cross-checked by the `validador-civel` skill. If you edit any legal content, verify against
that file rather than relying on general knowledge, and never present a bill (PL) as if it
were already enacted law.

## Anti-hallucination design

The plugin has a deliberate "gate" architecture:
- `validador-civel` — checks every individual legal citation (statute article, súmula,
  thesis, case) against `context/` before it may appear in a piece; defaults to
  **BLOQUEADO** (blocked) when uncertain, and requires a live web check for anything not
  already verified in `jurisprudencia-civel.md`.
- `suprema-corte-civel` — final gate on every complete deliverable (R1 facts/venue,
  R2 current law, R3 real case law, R4 form/deadlines/value/gratuidade).

If you add or edit skill content that produces legal drafting, preserve this two-gate
pattern rather than letting a skill "self-certify" its own citations.

## Scope boundaries

The plugin is explicitly scoped to civil litigation only. Consumer law (CDC), family law,
and succession law are **out of scope by design** (cross-link, don't duplicate). Several
sibling plugins are referenced by name in the content (`execucao-adv-os`,
`bancario-adv-os`, `calculosjudiciais-adv-os`, `direito-familia-adv-os`) — these are
**not part of this repository**; they're other plugins in the same product family that
this plugin cross-links to instead of re-implementing their functionality.

## The nested `civel-adv-os/CLAUDE.md`

That file is plugin-scoped guidance and explicitly says it "extends the global/workspace
CLAUDE.md" (i.e., this file). It restates the inviolable rules: always consult `context/`
via grep before drafting, always route through `civel-master`, always close with
`suprema-corte-civel`, never let a citation skip `validador-civel`, and keep the
legal-currency facts above correct. Treat that file as the authoritative, more detailed
version of the legal/behavioral rules summarized here.

## Development workflow

There is no build, lint, or test tooling in this repository — no `package.json`, no CI
config, no scripts of any kind. "Development" here means editing Markdown/JSON directly.
Practical guidance:

- **Adding/editing a skill:** create or edit `civel-adv-os/skills/<kebab-case-name>/SKILL.md`
  with the same frontmatter + body shape as existing skills (see above). If it's a new
  skill, also add it to the appropriate layer in
  `civel-adv-os/context/metodologia-civel.md`'s architecture list and flow diagram, and
  wire it into `triagem-civel`'s decision tree and/or `civel-master`'s orchestration steps
  so it's actually reachable.
- **Adding/editing a command:** create or edit `civel-adv-os/commands/<name>.md` with
  frontmatter (`description`, `allowed-tools`, `argument-hint`) and a protocol body naming
  the skill it triggers.
- **Adding legal/jurisprudence content:** update the relevant `context/*.md` file rather
  than hardcoding facts inside individual skills, so all skills share one source of truth.
  Case law entries use the ✅ (verified)/🟡 (needs live confirmation)/❌ (rejected) tagging
  convention in `jurisprudencia-civel.md` — preserve it.
- **Publishing a new plugin from this marketplace:** add the plugin's directory at the
  repo root (mirroring `civel-adv-os/`'s internal structure) and add a corresponding entry
  to the root `.claude-plugin/marketplace.json`'s `plugins[]` array.
- **Validating changes:** since there's no linter, at minimum confirm both `.json` manifest
  files remain valid JSON (e.g. `python3 -m json.tool <file>` or `jq . <file>`) after any
  edit, and confirm any new/edited `SKILL.md`/command `.md` file still has well-formed YAML
  frontmatter (opening/closing `---`, valid `name`/`description`/other keys).

## Commit conventions

History is short (two commits) but consistent: short, Portuguese, semver/conventional-ish
prefixes, e.g. `feat: marketplace inicial civel-adv-os v0.1 — contencioso civel (CPC/CC)`
and `v1.0.0: plugin completo — 64 skills (9 camadas)`. Match this style — concise,
Portuguese, mentioning the version/scope of the change — for new commits.
