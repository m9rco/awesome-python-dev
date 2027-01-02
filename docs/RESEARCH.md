# Research and provenance

Research date: **2026-11-21**. Repository metadata was fetched with `gh api repos/<owner>/<repo>`; package versions came from the npm and PyPI registries. The manifest records the snapshot date, repository stars, latest push timestamp, license, and source links. Stars belong to whole repositories: the 24 skill entries come from six upstream repositories, and the six ECC rule packs share the ECC repository snapshot. A high star count is not an independent quality score for every skill or rule.

## Patterns adopted

| Reference | What this project adopts |
| --- | --- |
| [Awesome manifesto](https://github.com/sindresorhus/awesome/blob/main/awesome.md) | A narrow scope, short explanations of why an item belongs, and selection criteria. Popularity alone does not qualify a tool. |
| [Awesome Python](https://github.com/vinta/awesome-python) | Organize by developer tasks so readers can find a suitable tool quickly. Keep Python tooling adjacent to the agent workflows it supports. |
| [Awesome MCP Servers](https://github.com/punkpeye/awesome-mcp-servers) | Group MCP capabilities and provide direct upstream links. This project adds explicit installable/reference-only states. |
| [OpenSpec supported tools](https://github.com/Fission-AI/OpenSpec/blob/main/docs/supported-tools.md) and [installation](https://github.com/Fission-AI/OpenSpec/blob/main/docs/installation.md) | A project initialization command, explicit agent selection, repeatable updates, and native agent configuration paths. OpenSpec remains an upstream tool with its own workflow rather than copied templates. |
| [Agent Skills specification](https://agentskills.io/specification) | Keep each selected skill's `SKILL.md` and supporting directory together, retaining the native name and description. |

## Version 0.2 catalog expansion

Catalog schema 2 contains **75 entries** and **11 profiles**. Thirty-nine entries have an installation recipe: **22 skills, 6 rule packs, 9 MCP servers, and 2 MCP-to-LSP bridges**. The remaining 36 are references, including two further LSP bridges, nine native language servers, and five security scanners.

The expansion adds a reviewed subset of ECC for engineering standards, security review, Python/FastAPI/Django, TypeScript/React/Next.js, Spring Boot, Go, API design, migrations, and deployment guidance. Rule packs use explicit source-file allowlists, native language scopes, and shared-rule dependencies. They preserve upstream originals while activating a disclosed portable adaptation. See [ECC source selection and migration boundaries](ECC-MIGRATION.md).

Serena changes from a discovery-only reference in the initial catalog to a pinned, project-aware MCP launch recipe. Native language servers remain separate reference entries; security scanners remain project/CI tooling references. [LSP and security-tool documentation](LSP.md) describes setup, prerequisites, protocol boundaries, and the recorded Serena smoke result.

`starter` now includes common rules. The Python and web profiles add the appropriate language rules and selected practices; dependencies include the common layer automatically. Framework profiles narrow the loaded guidance to the selected stack. `apd profiles`, `apd list --kind rules`, `apd list --kind lsp`, `--category`, and `--installable` expose these distinctions in the CLI.

## Candidate review on 2026-10-28

A search pass over GitHub for recently active coding-agent skills, MCP servers, LSP bridges, and Python development tooling added five entries after de-duplication against the previous 54: two pinned skills from `addyosmani/agent-skills` (`code-review-and-quality`, `observability-and-instrumentation`) and three references (`astral-sh/ty`, `blackwell-systems/agent-lsp`, `HypothesisWorks/hypothesis`). Rejected candidates were either duplicative (another Python type checker, further Python LSP bridges already covered by Serena's backends, skill collections without a stable pin or clear license) or outside the coding-toolkit scope.

Both new skills are single-directory skills whose `SKILL.md` is self-contained; the collection's plugin manifests, hooks, and commands are not installed, and the two entries share one archive digest. The three new references record repository metadata, upstream documentation, and license files only. No package install, language-server startup, client configuration, or MCP session was run for `ty`, `agent-lsp`, or `hypothesis` in this pass, so they stay reference-only until verified.

## Candidate review on 2026-10-29

A second search pass over recently active coding-agent skills, MCP servers, LSP bridges, and Python development tooling added four entries after de-duplication against the previous 59: two installable MCP servers (`tirth8205/code-review-graph`, `MarcusJellinghaus/mcp-tools-py`) and two reference-only entries (`DeusData/codebase-memory-mcp`, `bug-ops/mcpls`).

`code-review-graph` serves a Tree-sitter graph of the configured project for review context and change impact, and `mcp-tools-py` exposes Python checks (pylint, pytest, mypy, Ruff, Bandit, import/vulture/tach checks, formatting) and symbol refactors behind an explicit project directory. Both are published on PyPI, so they could be pinned as stdio services and launched with the repository's smoke script; both recipes were verified that way before admission. `codebase-memory-mcp` and `mcpls` remain references because they ship native binaries through their own installers rather than a pinnable registry launch command.

Rejected candidates in this pass were either duplicative (further Python type checkers, additional Python LSP bridges next to Serena's backends, and a second generic Cypher-backed code-graph server of the same shape as `codebase-memory-mcp`) or insufficiently specific: skill collections without a stable pin, clear license, or Python relevance to this catalog.

Only the two new MCP servers were executed. Their startup commands were run from this repository's smoke script with a temporary one-file project, so no user repository was indexed and no project check was executed.

## Candidate review on 2026-10-30

A third search pass over recently active coding-agent skills, rules, MCP servers, LSP bridges, and Python development tooling added three entries after de-duplication against the previous 63: one installable MCP server (`fallow-rs/fallow`) and two reference-only entries (`github/awesome-copilot`, `NVIDIA/SkillEvaluator`).

`fallow` reports TypeScript and JavaScript codebase health — complexity, duplication, architecture boundaries, styling drift, and dead code — over MCP. Its launcher is published on npm, so it could be pinned and launched with the repository's smoke script, and the recipe was verified that way before admission. `awesome-copilot` is a very large community collection of Copilot instructions, chat modes, custom agents, skills, and prompts contributed file by file rather than shipped as one pinnable artifact; `SkillEvaluator` scores skill quality and measures a skill's effect on live runs, but publishes only a zero-version placeholder on PyPI and documents a source-checkout quickstart. Neither has a pinnable artifact to install, so both are recorded as references and no selection is copied.

`chunkhound/chunkhound` was reviewed in the same pass and rejected for an installation recipe. The project is current, MIT-licensed, and documents `chunkhound mcp [path]` as its stdio server, but the pinned command never answered an MCP `initialize` request in a fresh project inside a 300-second window on this host: uvx first resolved Python 3.10, whose scipy build does not load on arm64 macOS, and after pinning Python 3.12 the server stalled for minutes on an outbound HTTPS request at startup, with and without `--no-daemon` and `--no-embeddings`. `--read-only` avoids that startup path but needs an index built beforehand, which a fresh project does not have. It stays a reference with that boundary recorded instead of an unverified recipe.

Only `fallow` was executed in this pass, through this repository's smoke script with a temporary project. No user repository was analysed and no project check was executed.

## Candidate review on 2026-11-01

A fourth search pass over recently active coding-agent skills, rules, MCP servers, LSP bridges, and Python development tooling added four entries after de-duplication against the previous 67: one installable MCP server (`yamadashy/repomix`) and three reference-only entries (`meta/pyrefly`, `google/osv-scanner`, `osprey-oss/deptry`).

`repomix` packs a repository into a single AI-oriented file and exposes packing, reading, and grepping of that output over MCP. Its launcher is published on npm, so it could be pinned and launched through this repository's smoke script, and the recipe was verified that way before admission. Without `--sandbox` the server may read any path the host user can and loads `repomix.config.*` from whatever directory it packs, which upstream describes as running code; this records the documented default with that boundary stated rather than silently switching to sandbox mode, which also removes remote packing and skill generation.

`pyrefly` is a third Rust-based Python type checker and language server next to `pyright` and `ty`, a category the catalog deliberately keeps reference-only. `osv-scanner` fills the dependency-vulnerability role that `pip-audit` covers for Python alone while adding other ecosystems, SBOMs, and container images. `deptry` compares declared dependencies against the imports actually used and, like `pytest` or `pre-commit`, belongs in a project's own environment. All three record repository metadata, upstream documentation, and license files only: no package install, language-server startup, client configuration, or scan was run in this pass. Upstream identity was also checked because `deptry` moved from `fpgmaas/deptry` to the `osprey-oss` organisation; the current canonical repository is recorded.

Rejected candidates in this pass were either already covered (further Python type checkers and type-checker forks, additional LSP-to-MCP wrappers next to Serena, and more index/knowledge-graph servers of the same shape as `code-graph` entries), not pinnable (tools distributed only as native binaries through their own installers, and skill or rule collections without a stable revision, clear license, or Python relevance), or outside the coding-toolkit scope (general-purpose vulnerability databases, benchmarks, and hosted services without a published launcher).

## Candidate review on 2026-11-02

A daily search pass over recently active coding-agent skills, MCP servers, LSP bridges, and Python/Web development tooling added four entries after de-duplication against the previous 71: three installable integrations (`Cranot/roam-code`, `FROWNINGdev/orm-lens`, `ProfessioneIT/lsp-mcp-server`) and one reference (`Goldziher/ai-rulez`).

`roam-code` serves a local codebase index over MCP — symbol search, dependency and coupling maps, dead code, taint paths, file metrics, and change-impact answers — with no account or API key for local analysis. `orm-lens` answers Django model questions (relations, ER diagrams, migration risk, N+1 candidates, schema drift) from static parsing alone, without a database, a settings module, or `manage.py`; SQLAlchemy, Alembic, FastAPI, and Flask support is documented as preview. Both publish PyPI releases that can be pinned, so they launch as stdio services and were checked with this repository's smoke script before admission. `lsp-mcp-server` is the second bridge the catalog can write: it pins an npm release and drives whichever language server a project configures, so a project still has to install that server and, for anything beyond the defaults, describe it in `.lsp-mcp.json`.

`ai-rulez` compiles one rules, skills, and MCP source into native instruction files for dozens of agent targets, with `ai-rulez.lock` pins, Sigstore signing, SBOM output, approvals, and an organization policy layer. It stays a reference because its npm and PyPI packages of the same name are installers for a native release binary rather than pinnable launch commands; the wrapper's own download did not complete inside the smoke window, so no MCP session was attempted.

Rejected candidates in this pass were duplicative or out of scope: further agent-skill collections and cross-harness configuration dashboards next to `skills-cli`, `awesome-copilot`, and this project's own installer; another SQLAlchemy/FastAPI-aware code-graph server of the same shape as `code-review-graph`; a skill-safety evaluator that expects an external Modal/Supabase deployment before it can score anything; and Django or FastAPI MCP frameworks that are libraries for building a server rather than a server a project can register.

Only the three installable entries were executed: their pinned commands ran from a temporary project through the repository's smoke script, so no user repository was indexed, no real Django or SQLAlchemy project was parsed, and no language server was started.

## Candidate review on 2026-11-03

A daily search pass over recently active coding-agent skills, MCP servers, and Python/Web development tooling added four entries after de-duplication against the previous 75: one installable integration (`headroomlabs-ai/headroom`) and three references (`alibaba/open-code-review`, `modelcontextprotocol/inspector`, `googleapis/mcp-toolbox`).

`headroom` compresses tool output, logs, files, and RAG chunks locally before they reach the model and serves the compressed results over MCP, so it publishes a pinnable PyPI release and was checked with this repository's smoke script before admission; it is the first entry here whose main effect is on what the agent reads rather than on what it can reach. `open-code-review` is an agent-driven review CLI with its own skills and agent plugins, and it stays a reference because the reviewer is a global npm CLI that needs a configured LLM provider before it can review anything. `mcp-inspector` is the reference client for debugging MCP servers, published by the organization that maintains the protocol, and it stays a reference because it is a client rather than a registerable server. `mcp-toolbox` is Google's database MCP server with prebuilt PostgreSQL, MySQL, SQLite, SQL Server, and BigQuery tools, and it stays a reference because every useful launch needs database credentials and, for custom tools, a `tools.yaml` — the same reason GitHub's MCP server is reference-only.

Rejected candidates in this pass were duplicative or out of scope: another Python type-checking language server (`DetachHead/basedpyright`, a pyright fork) next to the existing `pyright`, `pyrefly`, `ty`, and Ruff entries; further Tree-sitter- or graph-backed code-index servers of the same shape as `codebase-memory-mcp`, `code-review-graph`, and `roam-code`; MCP frameworks that are libraries for building a server (`ArcadeAI/arcade-mcp`) next to `fastmcp` and the Python SDK; a destructive-command guard whose license adds provider-specific riders to MIT rather than a plain permissive license; and general-purpose search, scraping, and vulnerability-database tools outside the coding-toolkit scope.

Only the one installable entry was executed: its pinned command ran from a temporary project through the repository's smoke script, so nothing was indexed, no real tool output was compressed, and no provider tokens were spent.

## Candidate review on 2026-11-04

A daily search pass over recently active coding-agent skills, MCP servers, and Python/Web development tooling added four entries after de-duplication against the previous 79: two installable integrations (`kitfunso/hippo-memory`, `reticlehq/reticle`) and two references (`redhat-et/ripwire`, `tombi-toml/tombi`).

`hippo-memory` gives a coding agent long-term memory over MCP from a local store, strengthening memories that are recalled and letting stale ones decay; it publishes a pinnable npm release, so it was checked with this repository's smoke script before admission, and it is the first entry here whose subject is what an agent remembers across sessions rather than what it can reach or how much it reads. `reticle` answers a different question — not what the code says but whether the running app actually works — by driving the project's own dev server in a real browser and returning a verdict with the `file:line` behind it; it publishes a pinnable npm release and passed the same check. `ripwire` is a ranked call-graph CLI with an optional MCP mode, and it stays a reference because its one-line installer is a curl-piped script that downloads a release binary, stages seventeen agent skills, and can add a commit hook, with no npm or PyPI package to pin. `tombi` is a schema-driven TOML formatter, linter, and language server for project configuration such as `pyproject.toml`, and it stays a reference next to the other standalone language servers because it is a raw LSP binary rather than an MCP service.

Rejected candidates in this pass were duplicative or out of scope: another MCP debugging client (`MCPJam/inspector`) next to `mcp-inspector`; Robot Framework tooling (`robotcodedev/robotcode`) whose LSP, debugger, and editor plugins serve that framework rather than coding-agent workflows generally; Sentry's agent tooling (`getsentry/toolkit`, 953 stars), whose hosted service needs an account and whose license is source-available rather than plainly permissive; a Django MCP framework (`adamchainz/django-mcpz`, 60 stars) that is a library for building a server, next to `fastmcp` and the MCP Python SDK; and further AI code-review and agent-skill collections of the same shape as entries already recorded.

Both installable entries were executed: their pinned commands ran from a temporary project through the repository's smoke script, so no real project memory was written, no app was served, no browser was opened, and no MCP tool was called.
## Candidate review on 2026-11-05

A daily search pass over recently active coding-agent skills, MCP servers, and Python/Web development tooling added four entries after de-duplication against the previous 83: four reference-only entries (`Graphify-Labs/graphify`, `CodeBoarding/CodeBoarding`, `IBM/mcp-context-forge`, `intellectronica/ruler`).

`graphify` builds a queryable knowledge graph of a repository, its documentation, SQL schemas, configuration and PDFs from local deterministic AST parsing, with every edge explained and no vector store, and delivers it as a coding-agent skill registered by the `graphify` CLI after `uv tool install graphifyy` or `pipx install graphifyy`. It stays a reference for the reason recorded for `open-code-review` and `ripwire`: the skill is the entry point to a CLI-owned graph, and registration writes agent configuration rather than copying one reviewed directory, so copying the skill alone would leave a project with instructions and no engine.

`codeboarding` renders a codebase as interactive architecture maps and Markdown, HTML, MDX or reStructuredText documentation, and it is the first entry here whose product is architecture documentation rather than code context behind a tool call. It stays a reference because the packaged CLI (`pipx install codeboarding`, Python 3.12) needs a configured model provider and sends code excerpts to it, and because only an analysis that already exists can be re-rendered without credentials. `mcp-context-forge` is IBM's gateway, registry and proxy in front of MCP, A2A and REST/gRPC servers, with virtual servers, plugins, auth, rate limiting, metrics and an admin UI; it stays a reference because every useful launch is a long-running gateway that refuses to start without generated `JWT_SECRET_KEY` and `AUTH_ENCRYPTION_SECRET` values, the same boundary recorded for `mcp-toolbox` and the GitHub MCP server. `ruler` applies one `.ruler/` instruction and MCP source to the native rule, skill, subagent and MCP files of more than thirty coding agents, with nested `.ruler/` directories, a global fallback configuration and `.gitignore` automation; it stays a reference because one run rewrites many native files across a project rather than writing one launch configuration or copying one reviewed skill directory, and it is recorded next to `ai-rulez`, which authors and governs the source this one distributes.

Rejected candidates in this pass were duplicative or out of scope: further code-index and knowledge-graph servers of the same shape as `code-review-graph`, `roam-code`, `codebase-memory-mcp` and `repomix`; another cross-agent instruction and MCP file generator next to `ruler` and `ai-rulez`; an agent-context and memory server whose license adds provider-specific riders rather than a plain permissive license (`mksglu/context-mode`); a design-feedback MCP service that creates its own hosted key through an interactive installer; and agent-skill collections, harness dashboards and agentic operating-system projects without a stable pin, a clear license, or a Python/Web development purpose.

No entry was executed in this pass: nothing was installed, no graph, analysis, gateway or rule file was produced, no provider credentials or API keys were used, and no MCP session was started.

## Candidate review on 2026-11-06

A daily search pass over recently active coding-agent skills, MCP servers, and Python/Web development tooling added four entries after de-duplication against the previous 87: one installable integration (`rasinmuhammed/misata`) and three references (`agent-sh/agnix`, `NVIDIA/SkillSpector`, `hyhmrright/brooks-lint`).

`misata` answers a different question from the schema and query tools already recorded — what data the fixtures should contain — by compiling a declaration of the facts a dataset must hold (monthly revenue, channel shares, balanced ledgers, foreign keys, state machines) into multi-table rows as CSV, Parquet, JSONL, DuckDB, or Postgres, with a certificate a DuckDB run can re-check. It publishes a pinnable PyPI release with an `mcp` extra, so it was checked with this repository's smoke script before admission. `agnix` is the first entry whose subject is the agent's own configuration rather than the project: 758 rules validate `CLAUDE.md`, `AGENTS.md`, `SKILL.md`, `.claude/rules/*.md`, hooks, plugin manifests, and MCP configuration, several hundred of them scoped per client (Claude Code 170, Codex CLI 89, Cursor 40), with `--fix`, `--fix-safe`, and `--fix-unsafe` modes. It stays a reference next to the other standalone language servers: it is a raw LSP binary (`agnix-lsp`) plus a CLI and an optional `agnix-mcp` server, and its command depends on the client across npm, Homebrew, PyPI, cargo, and four editor integrations. `skillspector` scans the agent tooling instead of the project — a skill directory, an MCP server, a Git URL, an archive, or an MCP registry snapshot — for prompt injection, exfiltration, credential access, obfuscation, and supply-chain risk, and it stays a reference because the documented installs are a `uv tool install git+https://…` form this catalog cannot pin, a container image, or a source checkout, with no PyPI distribution, while its LLM stages need a provider key and network access (the static stages run offline). It is the companion to the `skillevaluator` reference already recorded, and NVIDIA states it backs the Verified Skills pipeline that gates their published skill catalogue. `brooks-lint` packages six review modes — architecture audit, technical debt, health scoring, review, sweep, and test weakness — with book-derived risk codes and a 0-100 score. It stays a reference because the delivered unit is not one reviewed directory: the documented installers copy `skills/*` flat into a client's skills directory, and the six skills load a shared `skills/_shared/` directory, so this catalog's recipe — which pins exactly one subtree and requires a `SKILL.md` at its root — could only install a directory whose `../_shared/*.md` references dangle.

Rejected candidates in this pass were duplicative or out of scope: a second MCP debugging client with a custom rather than plainly permissive license (`MCPJam/inspector`) next to `mcp-inspector`; a portable session-context and token-efficiency toolkit under Elastic License 2.0 (`mksglu/context-mode`); a cross-agent rule and MCP file generator (`dyoshikawa/rulesync`) next to `ruler` and `ai-rulez`; `getsentry/toolkit`, a source-available agent toolkit whose hosted service needs an account; a rule collection whose last upstream push predates this pass by weeks (`ciembor/agent-rules-books`); and further agent-skill collections, MCP gateways, and marketplace dashboards of the same shape as entries already recorded.

One entry was executed in this pass: the pinned `misata` command ran from a temporary project through the repository's smoke script, so no dataset was generated, no certificate was re-verified, no sandbox was created, no database was seeded, and no MCP tool was called. The three references were recorded from repository metadata, upstream documentation, package metadata, and license files only: no lint run, no scan, no installer, and no editor or MCP session was started.

## Candidate review on 2026-11-07

A daily search pass over recently active coding-agent skills, MCP servers, browser and database tooling, and Python development tooling added four entries after de-duplication against the previous 91: two installable MCP servers (`SeleniumBase/SeleniumBase`, `bytebase/dbhub`) and two reference-only entries (`spec-kitty/spec-kitty`, `mcpware/cross-code-organizer`).

`SeleniumBase` is the first browser driver admitted here that is also a Python test framework: the MCP server ships inside the same PyPI distribution as the Selenium/UC `BaseCase` API, so the recipe pins the published release with its `mcp` extra rather than a separate server package, and it drives Chrome through pure CDP Mode with no WebDriver and no chromedriver. `dbhub` covers the database side with the opposite shape from `mcp-toolbox`, which is reference-only because every useful launch needs credentials: a two-tool server that works from a bundled sample SQLite database, so the exact stored command can answer a handshake, and a real database is a `--dsn` swap the user performs with the guardrail flags upstream documents. Both were executed through this repository's smoke script before admission.

`spec-kitty` keeps specifications, work packages, acceptance criteria, review and merge state in the repository and gives each work package an isolated git worktree, with lanes from `planned` to `done`, so several agents can implement in parallel while the acceptance trail stays in the tree. It is reference-only because `spec-kitty init` installs slash commands and skills into every harness it detects — a machine-level change this catalog's four install types do not model — and because there is no single artifact to pin: the README's Team Kitty 4.x prerelease installs `4.0.0rc2` and states that stable launch acceptance is pending, while the stable PyPI release is `3.2.7`. `cross-code-organizer` is the first entry whose subject is the harness inventory itself: it reports what each of Claude Code, Codex, OpenCode and DSH will actually load per project, edits memory and skill markdown in place, repairs duplicates reversibly, and scans MCP tool descriptions for poisoning. It stays a reference because it is an interactive local application (`npx @mcpware/cross-code-organizer`, Node.js 20+) rather than a skill, rule pack, MCP launch configuration, or LSP bridge, and because its npm `latest` tag (`0.19.3`) trails the `0.20.0` its own README documents.

Rejected candidates in this pass were duplicative or out of scope: further database MCP servers that need project credentials before they answer (`mongodb-js/mongodb-mcp-server`, `redis/mcp-redis`, `neo4j-contrib/mcp-neo4j`) next to `mcp-toolbox` and the new `dbhub`; a second Tree-sitter code-graph server whose own index database is part of the setup (`CodeGraphContext/CodeGraphContext`) next to `code-review-graph`, `codebase-memory-mcp`, and `ripwire`; another generic MCP-to-LSP wrapper (`isaacphi/mcp-language-server`, whose last upstream push predates this pass by about eight months) next to the installable `lsp-mcp-server` and Serena; skill collections and registries with no single revision or artifact to pin (`benjitaylor/skills`, `coleam00/skills`, `VoltAgent/official-mcp-servers`, `punkpeye/awesome-remote-mcp-servers`); a single-harness skill pack (`waybarrios/opencode-power-pack`) and a stack template (`t3dotgg/tstack`) that the existing skill and rule entries already cover; a repository-inspection tool aimed at one vendor's deployment (`Synvoya/codeinspectus`); and `Leonxlnx/earshot`, which gives agents audio perception for generated media rather than serving Python or Web development work.

Two entries were executed in this pass: the pinned `seleniumbase` and `dbhub` commands ran from a temporary project through the repository's smoke script, so no browser was launched, no page was visited, no database was queried, and no MCP tool was called. The two references were recorded from repository metadata, upstream documentation, package metadata, and license files only: nothing was installed, no configuration was audited, and no specification was created.

## Candidate review on 2026-11-08

A daily search pass over recently active coding-agent skills, MCP servers, and Python development tooling added four entries after de-duplication against the previous 95: one installable MCP server (`mustel-py/mustel`) and three reference-only entries (`stbenjam/skillsaw`, `wdm0006/python-skills`, `google/agents-cli`).

`mustel` is the Python static-analysis orchestrator this catalog was missing next to `mcp-tools-py`: the same MCP surface for a checker, with a second lane. Ruff, Oxlint and local YAML patterns run locally with a stat-based (`mtime` + `size`) cache in dev mode, while `CI`, `GITHUB_ACTIONS` or `PRE_COMMIT` switches on Bandit and pip-audit for dependency vulnerabilities, and `get_code_map` returns a compressed AST/regex skeleton of classes, functions and docstrings instead of whole files. It publishes a pinnable PyPI release with the documented `mustel serve` stdio entry point, so it was executed through this repository's smoke script before admission; because published `0.3.4` imports `mcp.server.fastmcp` without capping `mcp` and the package requires Python 3.10 or newer on a host whose system Python is 3.9, the recipe pins both `--python 3.12` and `--with mcp<2`. Its `bootstrap` tool rewrites IDE and hook configuration machine-wide, which is exactly the part this catalog does not perform.

`skillsaw` is the second entry whose subject is the agent's own files, next to `agnix`, and the reason both are recorded is the different delivery shape: agnix is a Rust LSP binary with per-client rule packs, while skillsaw is a Python linter on PyPI that runs from `uvx`, validates skills, plugin manifests, hooks, instruction files, MCP server maps and registry metadata across ecosystems, applies content and token-economy rules plus supply-chain checks, and offers deterministic autofixes, a baseline mode and a pre-commit hook. `wdm0006/python-skills` is a Claude Code plugin marketplace whose Python bundles are the most complete Python lifecycle set found in this pass (packaging, testing, API design, security audit, performance, release management, MCP servers, FastAPI/Postgres web apps, plus twenty shared skills), recorded as a reference because bundles share `skills/common/*` files rather than one pinnable subtree and the repository is scheduled to be renamed. `agents-cli` is Google's seven-skill ADK lifecycle bundle plus the `google-agents-cli` CLI; it is reference-only because the delivered unit is a skill bundle and a generator CLI rather than one subtree or launch command, and because deployment, publishing and hosted evaluation need the user's own Google Cloud project.

Rejected candidates in this pass were duplicative, stale, or uninstallable: `00200200/usagetrim`, a test and build output compactor whose distribution is an `mcpb` bundle with no PyPI or npm package and whose channel the recorded `headroom` entry already covers; `fallow-rs/fallow-skills`, agent skills for the `fallow` server already recorded here; `Goldziher/poly`, a polyglot linter whose `polylint` package installs a prebuilt native binary and whose scope the `ruff` and `fallow` entries already cover; `semgrep/mcp`, archived upstream since 2025-10-28 while the Semgrep CLI is already a reference entry; and further skill collections, MCP gateways and code-context servers of the same shape as entries already recorded.

One entry was executed in this pass: the pinned `mustel` command ran from a temporary project through the repository's smoke script, so no project was analysed, no code map was generated, no IDE or hook configuration was written, and no MCP tool was called. The three references were recorded from repository metadata, upstream documentation, package metadata and license files only: nothing was installed, no repository was linted, no skill bundle was activated, and no agent was scaffolded or deployed.

## Candidate review on 2026-11-09

A second daily pass over recently active coding-agent skills, MCP servers and Python and web tooling added four entries after de-duplication against the previous 99: one installable MCP server (`squirrelscan/squirrelscan`) and three reference-only entries (`google/elephant-goldfish-model`, `pipelab-org/pipelock`, `iyazerski/lspyx`).

`squirrelscan` fills the website-audit lane this catalog did not have: `playwright`, `reticle` and `seleniumbase` drive or inspect a page under development, while this one audits a deployed site and returns findings written for an agent to act on, each linking the rule that produced it across SEO, accessibility, performance, content and links. It publishes a pinnable npm package whose `mcp` subcommand runs the local stdio server, so the pinned command was executed through this repository's smoke script before admission (see the protocol check below); the hosted endpoint (`https://mcp.squirrelscan.com/mcp`, HTTP transport) and the plugin-marketplace route stay upstream setup, and the report, publish and comment scopes need the user's own account.

`elephant-goldfish` is recorded in `spec-driven-development` next to `openspec`, `spec-kit` and `spec-kitty` with a different lever: it does not generate and gate specification documents, it runs an agent ensemble that drafts a design and then attacks it, and reports drift afterwards. Ten reviewer prompts live in `agents/`, and the shipped skills walk `egm-bootstrap`, `egm-brainstorm`, `egm-draft`, `egm-review`/`egm-review-loop`, `egm-resolve` and `egm-drift-report`. Per-harness manifests cover Claude Code, Codex, Cursor, Copilot, Antigravity/Gemini and a generic plugin layout, with setup documented per client in `docs/`; it stays reference-only because upstream states the skills read repository-level reviewer prompts and standards, so a pinned skill subtree would ship half the product.

`pipelock` is the runtime counterpart to the scanners already recorded here: `gitleaks`, `SkillSpector`, `semgrep` and `osv-scanner` find secrets, unsafe content and vulnerable dependencies at rest, while `pipelock` sits inline between the agent and the network (including the MCP path), scans outbound requests and inbound responses, and mediates egress against a policy file. Detection is layered - an ordered URL scanner pipeline, 65 built-in DLP patterns with checksum validation running before DNS resolution, and 34 prompt-injection and state/control-poisoning response patterns with six-pass normalization - and every decision can be exported as a signed receipt with mediation metadata, with OWASP Agentic Top-15 and LLM Top-10 mappings in `docs/`. It stays reference-only because it is a Go binary distributed through source builds, release archives, containers, an attested Helm chart and a GitHub Action rather than one of the four install types.

`lspyx` answers the remaining gap in the LSP group: the other bridges reach Python only through a general language-server client, and none reports through `ty`. `lspyx mcp serve` answers definition, references, outline, diagnostics and rename-preview queries from `ty` plus Ruff with a per-workspace daemon, and the CLI exposes the same answers. It is a Rust binary (Homebrew tap, `cargo install`, install script) that expects `ty` and Ruff in the project environment, so like `mcpls` and `agent-lsp` there is no registry package the installer can own. Its 0-star count on 2026-11-09 makes it the least-adopted entry in this catalog; it is recorded for the Python semantic-navigation lane and should be re-checked or dropped at the next review if the lane stays unserved.

One entry was executed in this pass - the pinned `squirrelscan` launcher, through the repository smoke script - and only to protocol negotiation, so no site was audited, no report was written and no MCP tool was called. The three references were recorded from repository metadata, upstream documentation, package metadata and license files only: nothing was installed, no plugin, agent or skill was activated, no proxy or policy was loaded, no traffic was intercepted and no MCP session was started.


## Candidate review on 2026-11-10

A third daily pass over recently active coding-agent skills, MCP servers and Python/web tooling added four entries after de-duplication against the previous 103: one installable skill (`OthmanAdi/planning-with-files`) and three reference-only entries (`nextlevelbuilder/ui-ux-pro-max-skill`, `agentskills/agentskills`, `ArcadeAI/arcade-mcp`).

`planning-with-files` is the first installable skill here whose state lives in files rather than in context: `.planning/<date>-<slug>/` holds the plan, its progress and its findings, the active plan is re-injected every turn so it survives context rot, the skill rebuilds the plan after `/clear` or compaction, and `scripts/check-complete.sh` gates completion with a SHA-256 attestation of the plan text it injected. It is also the only candidate in this pass whose delivered unit is a single self-contained subtree, so it takes a commit-pinned archive recipe: the archive was downloaded from `codeload.github.com` at `2362ca385ad74f061aa0e7b73f56543a4b7e6df2` (24,950,981 bytes, SHA-256 `cf60990c520c8f5d6fff876524450ce67172ad8ce785213a9bc50dbb06ac2227`, 37 files under the subtree), but it was not installed and no agent session was started, so no hook registration, plan re-injection or completion gate was exercised.

`ui-ux-pro-max` covers the Web half of this catalog's remit from the design side: it answers style, palette, typography, icon, motion and UX-guideline questions from a local data set of 39 CSV/JSON files (3,103,749 bytes) under `.claude/skills/ui-ux-pro-max/data/`, spanning 22 stacks, through `scripts/search.py` and `design_system.py`, which need only a Python 3 standard library and make no network calls. It stays reference-only because upstream delivers it through a per-client generator (`npm install -g ui-ux-pro-max-cli`, then `uipro init --ai <client>`, with `update`, `uninstall`, `--dry-run`, an `npx` route and a Claude Code marketplace route) and its README says to always use that CLI, so the repository tree is the generator's source template rather than the installed layout; the commands inside `SKILL.md` are anchored to `${CLAUDE_PLUGIN_ROOT}/.claude/skills/ui-ux-pro-max/scripts/search.py`, which a bare archive copy would not reproduce. MIT license; `skill.json` declares version 2.15.0 and the tree read here was commit `4f2dbb67e64969a9a30ab00742f2d55d66ddec2b`.

`agent-skills-spec` is the normative document behind the `skill` kind used throughout this catalog: `docs/specification.mdx` defines the `SKILL.md` frontmatter (`name`, `description`, optional `license`, `allowed-tools`, `metadata`), the directory layout and the progressive-disclosure rules the recipes here follow, and `skills-ref/` is the Python reference implementation (`skills-ref validate <dir>`, `read-properties`, `to-prompt`; importable API under `src/`, tests alongside, PyPI release 0.1.1, Python >=3.11). It is recorded next to `anthropics/skills` and `agents-cli` as what a skill is checked against rather than as something to install, with the upstream caveat that `skills-ref` is demonstration-only rather than production tooling.

`arcade-mcp` joins `fastmcp` and `mcp-python-sdk` in `build-mcp` as the third Python MCP framework, and the most widely deployed of the three (its README attributes 7,500+ tools across 81 hosted MCP servers to it): a decorator API covering tools, resources, prompts, sampling, elicitation, progress and logging, `requires_auth=` declarations that let the framework own OAuth and token refresh, and an `arcade-mcp` CLI for scaffolding, running and deploying servers. It is reference-only for the same reason as `fastmcp` — it is a Python library (monorepo with `libs/arcade-core`, `libs/arcade-mcp-server`, `libs/arcade-cli`, `libs/arcade-evals`, `libs/arcade-serve`, plus `examples/mcp_servers/`) installed inside a server project (`pip install arcade-mcp`, PyPI 1.17.6, Python >=3.10; the server package publishes separately as `arcade-mcp-server` 1.33.0) rather than an agent-side server this installer can register.

Rejected candidates in this pass were unpublished, unlicensed, or below the adoption bar: `DadBodgeOff/drift` (793 stars, MIT, TypeScript, last pushed 2026-11-01) detects repository conventions for agents but says in its own README that nothing is published to npm yet and that the beta route is a Rust build from source; `bobnewton87/pro-debugger` (0 stars, no license file detected, last pushed 2026-02-24) and `bugounet/pdb-mcp` (0 stars, MIT, last pushed 2026-06-29) are Python debugger MCP servers below the adoption bar for a lane already served by the harness's own debugger; and `yzhao062/agent-style` (740 stars, no SPDX license detectable from repository metadata, last pushed 2026-10-27) is a writing-style rule pack whose license clarity does not meet the admission criteria.

No entry was executed in this pass. The one installable addition was verified by downloading and hashing its pinned archive, and the three references were recorded from repository metadata, upstream documentation, package metadata and license files only: nothing was installed, no skill was validated, no client files were generated, and no MCP server was started.

## Candidate review on 2026-11-10 (evening pass)

A second pass on the same date, run after the third daily review had already been merged, added four reference-only entries after de-duplication against the previous 107: two cross-cutting references (`trailofbits/skills` and `oceanbase/powercontext`) and two standalone language servers (`DetachHead/basedpyright` and `bellini666/pytest-language-server`). No installable recipe was added, so this pass needed no package smoke check and none was run.

`trailofbits-skills` is the most complete security-workflow skill collection found here, from an upstream that publishes security research and audits: 47 plugins in `.claude-plugin/marketplace.json`, covering audit-context-building, differential-review, variant-analysis, patching-bugs, post-patch-validation, semgrep-rule-creator and semgrep-rule-variant-creator, cvss-scoring, sharp-edges, insecure-defaults and supply-chain-risk-auditor, plus adjacent domains this catalog does not cover (smart contracts, malware/YARA, proofs) and a development group that does serve Python and Web work (`modern-python`, `code-improver`, `review-walkthrough`, `second-opinion`, `regression-hunt`, `property-based-testing`, `mutation-testing`, `static-analysis`, `gh-cli`, `devcontainer-setup`). It does not duplicate `security-review`, `open-code-review`, or the scanner references: this is the workflow layer that decides what to audit, how to reproduce a finding and how to verify a patch, and upstream keeps a public trophy case of bugs found with it. It stays reference-only because upstream delivers it as a plugin marketplace (`/plugin marketplace add trailofbits/skills`) and as per-plugin skill directories whose scripts and references differ, so there is no single subtree this catalog can pin and verify - the same reason recorded for `anthropics/skills` and `vercel-labs/agent-skills`. Its content is CC-BY-SA-4.0 with a share-alike term rather than a plain permissive license, which is a second reason not to copy text into this repository.

`basedpyright` and `pytest-language-server` extend the standalone language-server group in different directions. `basedpyright` is a maintained fork of Pyright, recorded as a third Python type checker next to `pyright`, `ty` and `pyrefly` because it ships the parts upstream Pyright does not open-source: Pylance-style inlay hints, semantic highlighting and import organization, the `recommended` and `all` checking modes, a baseline file that lets a project adopt strict typing incrementally, and an `--outputjson` CLI report; it launches as `basedpyright-langserver --stdio` (the command in the project's own Zed configuration), is published on PyPI as `basedpyright` 1.40.2 (Python >=3.10, bundling a Node.js runtime) with Homebrew and editor integrations, and its `LICENSE.txt` carries the MIT text inherited from Pyright while the GitHub API reports `NOASSERTION` for the modified header. `pytest-language-server` is the one server here whose subject is tests: fixture definitions across `conftest.py` and plugin fixtures with pytest's shadowing rules, `yield` and teardown navigation, incoming and outgoing fixture call hierarchy, hierarchy-aware completion, references, rename and diagnostics, launched as `pytest-language-server` and distributed through PyPI 0.26.0, a Homebrew tap, crates.io and release binaries. It is young and single-maintainer (first release November 2025, 124 stars) and states in its README that it was built with AI coding agents and reviewed afterwards, so it is recorded as a companion to a navigation and type server rather than a replacement.

`powercontext` joins the memory lane that already holds `hippo-memory` and `codebase-memory-mcp` with a server-shaped delivery: memory, handoff, experience and skill are server-side artifacts behind an HTTP contract, and the Python client, CLI, dashboard, in-process Core SDK and MCP endpoint are views over that one server. Install is `uv tool install --force "powercontext[cli,server]==1.5.1"` (PyPI 1.5.1, Apache-2.0) followed by creating Scopes and binding the returned `scope_id`, and automatic capture needs the client-side integration enabled - in Codex that includes trusting the hooks, where the `UserPromptSubmit` hook is what makes prompt capture and recall run. Because every useful path is a long-running server plus per-host configuration and plugins rather than one launch entry, no install type in this catalog fits and nothing was executed.

Rejected candidates in this pass were duplicative, archived, or unverifiable: `HoangNguyen0403/agent-skills-standard` (584 stars, MIT, pushed the same day), a cross-agent instruction and skill distribution CLI with an npm MCP companion in the same lane as the recorded `ruler` and `ai-rulez`; `e2b-dev/mcp-server` (archived, last push 2026-04-16) and `pydantic/mcp-run-python` (archived, last push 2026-01-30); `tox-dev/pyproject-fmt` (223 stars, MIT), which is a mirror repository for pre-commit whose real source is the `tox-dev/toml-fmt` monorepo and whose TOML lane the recorded `tombi` already serves; `getsentry/toolkit`, re-checked and rejected again for the reason recorded on 2026-11-06 (source-available toolkit whose hosted service needs an account); `Innei/ryugi` (399 stars) with no detectable license; and aggregator-only skill lists with no single revision or artifact to pin - `sickn33/antigravity-awesome-skills` (49,475 stars), `VoltAgent/awesome-agent-skills` (37,039 stars), `devohmycode/Skills-Atlas` (41 stars) and `travisvn/awesome-claude-skills` (15,762 stars, no license detected, last pushed 2026-04-28).

No entry was executed in this pass. All four were recorded from repository metadata, upstream documentation, package metadata and license files: nothing was installed, no language-server or MCP session was started, no plugin was activated, no hook was trusted, and no server or scope was created.

## Candidate review on 2026-11-11

A fourth daily pass over recently active coding-agent skills, MCP servers and Python/web tooling added five entries after de-duplication against the previous 111: one installable skill (`retentioneering/retentioneering-tools`) and four reference-only entries (`ast-grep/ast-grep`, `anthropics/claude-plugins-official`, `google/mantis`, `aoci-spec/aoci-code`).

`retentioneering` is the only candidate in this pass whose delivered unit is a single self-contained skill directory, so it takes a commit-pinned archive recipe: `.agents/skills/retentioneering-product-analytics/` holds `SKILL.md` (frontmatter `license: Apache-2.0`, `compatibility: Requires Python >= 3.11 and Retentioneering 5.x`), three references (`analysis-recipes.md`, `api-map.md`, `gotchas-and-validation.md`) and `scripts/inspect_event_log.py`, and every path the skill names resolves inside that directory. The archive was downloaded from `codeload.github.com` at `68f699f67674375c59ea26c6a719e91e83905f51` (5,951,483 bytes, SHA-256 `c0fe070c7ad635c57b69f4d24ce394b6f21664c234ccdcf24db49af554568781`, 5 files under the subtree), but it was not installed and no dataset was analysed. The same repository publishes the `retentioneering` Python package (PyPI 5.3.0, Python >=3.11) and an MCP server that the skill calls; the recipe installs only the skill, so an environment without the library can follow the instructions but not run the analysis.

`claude-plugins-official` is the second marketplace recorded here after `trailofbits/skills`, and the first first-party one: `.claude-plugin/marketplace.json` lists 317 plugins, 14 partner entries live under `external_plugins/`, and `plugins/` groups the Anthropic-maintained ones. It is reference-only for the structural reason — each entry resolves to its own repository, subdirectory or tag through the marketplace file, so there is no single revision this catalog can pin and hash — and its README states the trust boundary explicitly: Anthropic does not control the MCP servers, files or software inside third-party plugins and cannot verify they behave as intended. Choosing a plugin from it does not activate one, and the MCP servers this catalog already configures (`serena`, `context7`, `playwright`, `github`) appear there as well.

`ast-grep` is the structural rewrite layer next to the Python toolchain entries: tree-sitter patterns such as `def $F($$$ARGS)` match code by shape, which is what lets an agent apply one change across a repository instead of approximating it with `sed`. Python is one of the grammars it parses (`crates/language/src/python.rs`), the published Python route is `pip install ast-grep-cli` (root `pyproject.toml`, maturin build over `crates/pyo3`), and the CLI carries an `lsp` subcommand (`crates/cli/src/lsp.rs`) that reports ast-grep rule diagnostics to an editor — an integration this catalog does not record in the LSP lane, which documents Python language servers. It stays reference-only because the unit is a CLI installed into a project environment rather than a skill, rule pack, MCP server or bridge, and no registry launch command exists to pin.

`mantis` is the agentic security-review method, from the same upstream as `osv-scanner` and `google/agents-cli`: 19 skills in `skills/` and a Google ADK harness in `reference/` with `install.sh`, two harness-internal skills, a documented run mode (`python3 scripts/configure.py`, `./run.sh <repo>`) and an `action/` variant for pull requests. It is reference-only because the useful unit is a collection plus a harness that needs a model provider and a target checkout, and because upstream records its own limits: findings and patches must be verified by a security expert before being reported, and the pull-request scan is untested end to end and should not gate merges. Recorded in `security` as the orchestration layer in front of `semgrep`, `bandit`, `gitleaks` and `osv-scanner`, not as a replacement for them.

`aoci-code` joins the code-index lane (`code-review-graph`, `codebase-memory-mcp`, `chunkhound`) with the opposite mechanism: instead of an embedding index built by a tool, the agent writes the map, one line per file, into `aoci.txt` plus `aoci.code.txt` and `aoci.meta.txt`, commits it with the code, and serves nine MCP tools over a local Go binary that re-verifies the map against the tree. It is reference-only because delivery is a release binary a project registers itself, and because the license is the Functional Source License 1.1 with an MIT future license (`LICENSE`; the GitHub API reports `NOASSERTION` for the adapted header) — source-available rather than OSI-approved today. Nothing from its `spec/`, `docs/` or `AGENTS.md` text is copied into this repository.

Rejected candidates in this pass fell into three groups. Duplicative or aggregator-shaped, with no reviewed selection to pin: `aovestdipaperino/tokensave` (702 stars, MIT, pushed the same day), a code-intelligence MCP server whose lane is already served by the four recorded above and by `code-review-graph`; `davepoon/buildwithclaude` (3,741 stars, MIT), a hub to browse skills, agents, commands, hooks and plugins, in the same discovery lane as `skills-cli`, `ai-rulez` and the new marketplace entry; `Mindrally/skills` (302 stars, Apache-2.0) and `coco-research/coco` (630 stars, Apache-2.0) with the latter's skill and subagent collections; and `HoangNguyen0403/agent-skills-standard` (584 stars, MIT), rejected again for the reason recorded on 2026-11-10. Below the activity bar while the daily pass looks for recently active projects: `ciembor/agent-rules-books` (3,251 stars, MIT, last pushed 2026-09-10), `hoangnb24/repository-harness` (1,266 stars, MIT, last pushed 2026-10-04) in the agent-configuration generator lane already held by `ruler` and `ai-rulez`, and `PatrickJS/awesome-cursorrules` (41,145 stars, CC0-1.0, last pushed 2026-05-30). Failed the admission criteria on license or remit: `mksglu/context-mode` (33,873 stars, pushed the same day) with no detectable SPDX license (`NOASSERTION`), `Piebald-AI/claude-code-lsps` (521 stars, pushed 2026-11-08) with no license detected at all for an LSP-plugin marketplace in a lane that already holds 18 entries, `modem-dev/hunk` (9,816 stars, MIT), a terminal diff viewer for agentic coders rather than a skill, rule pack, MCP server, LSP or reference this catalog records, and `obsidianmd/obsidian-skills` (51,653 stars, MIT), official agent skills for a note-taking application rather than software development.

No entry was executed in this pass. The installable addition was verified by downloading and hashing its pinned archive; the four references were recorded from repository metadata, upstream documentation, package metadata and license files only. Nothing was installed, no search or rewrite was run, no plugin was activated, no security campaign was started, and no index was built.

## Candidate review on 2026-11-12

A further daily pass over recently active coding-agent skills, MCP servers and Python/web tooling added three entries after de-duplication against the previous 116: two configurable MCP servers (`MinishLab/semble`, `hslee16/Archy`) and one reference-only entry (`scverse/acumen`).

`semble` is a code-search server whose mechanism differs from every index already recorded: the index is built by static embeddings on CPU with no GPU and no external service, so it can be rebuilt per session instead of being kept in the project the way `chunkhound` and `codebase-memory-mcp` keep theirs, and it answers with ranked snippets rather than the tree-sitter graph `code-review-graph` builds, the single packed file `repomix` produces, or the agent-written map `aoci-code` maintains. Delivery is a stdio MCP server behind the documented `semble[mcp]` extra, and upstream's installer offers four modes — MCP configuration, `AGENTS.md`/`CLAUDE.md` instructions, a `semble-search` sub-agent, or a `semble` skill plus a one-line pointer; the recipe records only the MCP launch. The retrieval-quality, index-speed and token-count figures on the project page are upstream's own measurements and were not reproduced. The smoke check completed `initialize` (server `semble`, version `0.7.3`, protocol `2025-11-25`) and listed 2 tools (`search`, `find_related`).

`archy` covers the Python architecture question the other checkers in this catalog leave open: what an edit reaches transitively, which tests it affects, where the cycles are, how coupled the modules are and whether the import graph still agrees with the layers a project declared. It answers over an MCP server (14 tools) and over a CLI whose `check` exits non-zero, so an agent can ask before committing and CI can gate on the same graph. Upstream is explicit that it is not a code-navigation tool and publishes its own negative results in `docs/WHAT_DIDNT_WORK.md`: across 25 unaided agent runs on the riskiest SWE-bench tasks no run introduced a cycle or a declared-layer violation (95% upper bound 12%) and 0.5% of 1,072 human commits did, which is why the README retracts the "agents will rot your import graph" premise instead of selling it. It was recorded from a young repository (8 stars, last pushed 2026-11-12) whose CI, install end-to-end workflow, `docs/SCORING.md`, `server.json` MCP-registry metadata, bundled `skills/archy` skill and GitHub Action were read rather than audited. The smoke check completed `initialize` (server `archy`, version `0.55.1`, protocol `2025-11-25`) and listed 14 tools, none of which was called.

`acumen` is the generating counterpart of the auditing tools already recorded (`skillevaluator`, `skillsaw`, `skillspector`): it scaffolds a configuration and task set for one Python package, runs coding agents against the training split, rewrites that package's `SKILL.md` from the failures measured, and scores each version on held-out validation tasks. It is reference-only because the delivered unit is that harness rather than one skill directory, rule pack, MCP server or bridge — using it means owning a driver model, an agent CLI, task data and throwaway environments for the target project — and because the package is young (PyPI `0.0.2`, Python >=3.12) with the method, configuration and validation split documented on Read the Docs. It comes from the same upstream as the Python scientific tooling this catalog already references.

Rejected candidates in this pass fell into three groups. Duplicative lanes, where a second entry would add an entry point without adding a mechanism: `colbymchenry/codegraph` (77,476 stars, MIT, TypeScript, last pushed 2026-11-01), a pre-indexed code knowledge graph against the recorded `code-review-graph`, `codebase-memory-mcp` and `aoci-code`; `xerj-org/xerj` (18,943 stars, Apache-2.0, Rust), whose MCP surface is a client over a search-engine product the recorded code-search entries already cover; `wlsdks/ontology-atlas` (154 stars, MIT, pushed the same day), an agent-maintained Markdown ontology committed to Git, which is the mechanism `aoci-code` was recorded for yesterday; `Qiuner/birdview` (687 stars, MIT, pushed the same day), an architecture map before every change with no CLI exit contract or MCP server a project can pin; `dyoshikawa/rulesync` (1,600 stars, MIT, pushed the same day) in the agent-configuration lane already held by `ruler` and `ai-rulez`; `feder-cr/invisible_playwright_mcp` (879 stars, MIT, last pushed 2026-10-21), a third browser server after `playwright` and `seleniumbase`, where anti-bot evasion is a policy decision rather than a missing capability; `athola/claude-night-market` (350 stars, MIT, Python, pushed 2026-11-11), a third plugin marketplace after `claude-plugins-official` and `trailofbits/skills` with no single revision to pin; and `gts360/django-mcp-server` (387 stars, MIT, last pushed 2026-03-10), a library an application adds to expose its own Django models, in the ORM lane already held by `orm-lens`. Below the activity bar while the daily pass looks for recently active projects: `giuseppe-trisciuoglio/developer-kit` (370 stars, MIT, last pushed 2026-09-10), a plugin marketplace. Failed the admission criteria on license or remit: `KnockOutEZ/wigolo` (5,540 stars, pushed the same day) with no detectable SPDX license (`NOASSERTION`) for a local-first search/fetch/crawl server, and `EverMind-AI/SkillCorpus` (703 stars, Apache-2.0, Python, pushed the same day), skill-corpus and retrieval infrastructure whose useful product is a hosted service plus model checkpoints rather than a unit a project configures, in the discovery lane already covered by `skills-cli` and the two marketplaces.

Both MCP servers were exercised with the repository's own smoke script against a one-file temporary project; nothing was queried, no repository beyond it was indexed, no graph or layer configuration was written, no test or check was run, and nothing was installed into any project. `acumen` was recorded from repository and package metadata, its documentation and license only; no harness was created and no agent was run.

## Candidate review on 2026-11-13

A further daily pass over recently active coding-agent skills, MCP servers and Python/web tooling added four reference-only entries after de-duplication against the previous 119: `schemathesis/schemathesis` and `inducer/pudb` in the Python project toolchain, `miqdadbadjuber/anti-slop` in engineering skills, and `modem-dev/hunk` in delivery workflows. Nothing installable came out of this pass: every candidate that would have added a second MCP server or skill pack either repeated a mechanism already recorded or could not be pinned faithfully, so the installable set stays at 51 and the reference count moves from 68 to 72.

`schemathesis` is the first entry here that tests a live service against its own schema. `pytest` runs the tests a project wrote, `hypothesis` generates inputs for the code under test, `misata` generates synthetic rows over MCP and `orm-lens` answers schema questions; this one derives requests from an OpenAPI, GraphQL or gRPC schema, shrinks the failures and reports them through a CLI that exits non-zero or through pytest, which makes it a pytest plugin and CLI to install inside the project environment rather than a unit this catalog configures. Recorded from repository metadata, README, `ARCHITECTURE.md`, the `docs/` tree and the PyPI release `4.33.4` (Python >=3.11, tag v4.33.4 dated 2026-11-12).

`pudb` covers the debugging lane the catalog named but never filled: the recorded checkers and servers report or navigate code, and this is where a failing frame is read. The urwid-based full-screen UI, watch expressions, remote debugging and the bundled pytest integration are documented in `README.rst` and on the project's Read the Docs site, and upstream publishes PyPI `2026.1` (Python ~=3.10, released 2026-10-13). The license caveat is recorded on purpose: the API reports `NOASSERTION` because the `LICENSE` file carries the MIT/X Consortium text with a differently worded preamble, so the SPDX value in the catalog comes from reading the file — a repository with no license file at all still fails admission, as `wigolo` did yesterday.

`anti-slop` is the negative filter against generic AI output (six Agent Skills, numbered `R-xx` rules, a Delivery Gate and an audit mode), and it is recorded as a reference for the same reason as `brooks-lint`: the six sibling skill directories are installed flat by `npx antislop-ai` (npm 3.2.30), `npx skills add`, or seven per-agent plugin routes, and the core skill references its siblings by repository path, so no single pinned subtree is faithful. `hunk` is the terminal review surface for an agent's change — multi-file review stream, inline agent annotations, watch mode, Git/jj/Sapling backends — and has no installable unit at all: it ships as a standalone binary through `hunk.dev/install.sh`, `npm i -g hunkdiff` (0.25.0, Node.js >=22) or Homebrew.

Rejected candidates fell into three groups. Duplicative lanes, where a second entry would add an entry point without adding a mechanism: `mksglu/context-mode` (34,029 stars, pushed the same day), whose context-window tooling repeats the recorded `headroom` lane and which the API reports as `NOASSERTION` for licensing; `repowise-dev/repowise` (8,130 stars, AGPL-3.0, Python, pushed the same day) in the code-intelligence lane already held by `code-review-graph`, `codebase-memory-mcp`, `roam-code` and `graphify`; `taverntesting/tavern` (1,166 stars, MIT, Python, pushed the same day), a second API-testing tool whose pytest-driven request/response flows are the case this pass already covers with a schema-driven tool; `shibing624/memhub` (14 stars, Apache-2.0, Python, pushed the same day) in the memory lane already held by `hippo-memory`, `powercontext` and `codebase-memory-mcp`; `KbWen/agentic-os` (234 stars, MIT, Python, pushed the same day), another drop-in rules and skills governance pack next to the ECC packs, `ruler` and `ai-rulez`; and `sno-ai/sno-station-skills` (864 stars, Apache-2.0, last pushed 2026-11-12), a third multi-agent collaboration skill collection with no single revision to pin. Below the activity bar while this pass looks for recently active projects: `qompassai/theodolite` (0 stars, Apache-2.0, Rust, last pushed 2026-11-09), a young LSP bridge with no adoption, and `grimoire-rs/grimoire` (15 stars, Apache-2.0, Rust, pushed the same day) plus `Chemaclass/agnostic-ai` (27 stars, MIT, Go, pushed the same day), both too young to review against this catalog's criteria. `syrupy-project/syrupy` (905 stars, MIT, Python, last pushed 2026-11-11) was held rather than rejected: snapshot testing for pytest is a real gap, but the entry would need its own review of the snapshot-update workflow before being recorded alongside `pytest` and `hypothesis`.

All four entries were recorded from repository and package metadata, documentation trees, license files and registry metadata. Nothing was installed, no API was tested, no session was debugged, no interface was reviewed and no diff was reviewed.

## Candidate review on 2026-11-14

A further daily pass added one installable MCP server and two reference-only entries after de-duplication against the previous 123: `Ataraxy-Labs/sem` in delivery workflows, `syrupy-project/syrupy` in the Python project toolchain, and `level09/enferno` in framework practices. The installable set moves from 51 to 52 (a twentieth MCP server) and the reference count from 72 to 74.

`sem` is the machine-readable layer over a change rather than another index of a codebase. Everything it answers is about entities instead of lines - tree-sitter extraction over 32 languages, so `sem diff` lists the functions and classes a commit touched, `sem impact` walks callers and tests forward from one entity, `sem history` follows an entity across renames, `sem certify` turns a commit range into what a human should review, and `sem check` evaluates `.sem/promises/*.json` laws and exits non-zero on a violation. The recorded neighbours answer about the codebase an agent has to index first (`code-review-graph`, `ripwire`, `graphify`, `semble`, `archy`) or render a diff for a person (`hunk`); this is what an agent asks while editing, and it is the first `delivery-workflows` entry that installs, through the documented stdio server that `server.json` also declares for the MCP registry. The pin is the npm wrapper while the executable comes from GitHub Releases, so a cold launch downloads both: the recorded smoke check completed `initialize` (server `rmcp` 1.6.0, protocol `2025-11-25`) and listed 8 tools, and the run that populated the cache took about nine minutes behind a local proxy.

`syrupy` was held by the previous pass and is recorded now that its update workflow has been read. The plugin writes the first result of an assertion to a `.ambr` file under `__snapshots__/`, compares later runs against it, and fails on an unmatched snapshot rather than writing it silently; `--snapshot-update` rewrites stored values to whatever the code now produces and deletes unused ones, which is the flag that can bless a regression as easily as accept an intended change, and `--snapshot-update-new-only`, `--snapshot-no-cleanup`, a `-m syrupy_snapshot` marker and the `--snapshot-details`/`--snapshot-warn-unused`/`--snapshot-disable-unused` reporting flags scope that decision further, with an exclusive lock under `pytest-xdist`. The unit is a pytest plugin and CLI inside a project environment (PyPI `7.0.0`, published 2026-11-11, Python >=3.11; the README still labels 6.x.x as latest), recorded next to `pytest`, `hypothesis`, `deptry` and `schemathesis`.

`enferno` is the first entry whose subject is a framework rather than tooling around a project, and it is recorded for the agent-facing material that ships with it: a root `AGENTS.md` of about 100 lines covering stack, layout, commands, routes and hard rules; a framework skill at `.agents/skills/enferno-dev/SKILL.md` with `.claude/skills` linking it for Claude Code; an opt-in read-only `flask mcp` server over live routes, schema with row counts, migration revision and the audit log; `/llms.txt`; and a test suite that fails when a protected route accepts an anonymous user, when a model and its migration disagree, or when CSRF is not enforced. It stays reference-only because the useful unit is a scaffold a project clones and the skill documents paths inside the framework repository, so the skill alone would leave dangling references - the boundary already recorded for `open-code-review` and `graphify`. An unrelated `enferno` package occupies the PyPI name (0.2, 2020), so a version read there is not this framework.

Rejected candidates fell into three groups. Duplicative lanes, where a second entry would add an entry point without adding a mechanism: `sourcebot-dev/sourcebot` (4,030 stars, MIT, Python, last pushed 2026-11-10), `study8677/repobrain` (1,362 stars, MIT, Python, pushed the same day), `bartolli/codanna` (760 stars, Apache-2.0, Rust, last pushed 2026-10-11), `CodeBendKit/codeseek` (762 stars, MIT, Rust, last pushed 2026-11-11) and `manojmallick/sigmap` (648 stars, MIT, JavaScript, pushed the same day) in the code-intelligence lane already held by `code-review-graph`, `codebase-memory-mcp`, `roam-code`, `graphify`, `semble` and `archy`, joined by `jgravelle/jcodemunch-mcp` (2,850 stars, Python, pushed the same day, which the API also reports as `NOASSERTION` for licensing); `snyk/agent-scan` (3,241 stars, Apache-2.0, Python, last pushed 2026-11-13), `cisco-ai-defense/mcp-scanner` (1,118 stars, Apache-2.0, Python, last pushed 2026-11-12) and `affaan-m/agentshield` (1,403 stars, MIT, TypeScript, last pushed 2026-10-18) in the lane that scans the agent tooling rather than the project, already held by `skillspector`; `coco-research/coco` (631 stars, Apache-2.0, Python, last pushed 2026-11-11) and `mxyhi/ok-skills` (516 stars, Apache-2.0, last pushed 2026-11-08) as further multi-agent skill collections next to the ECC packs and `ruler`; and `hoangnb24/repository-harness` (1,268 stars, MIT, Rust, last pushed 2026-10-04), a stale variant of that same lane. The same-lane duplicate to leave for a later pass: `Ataraxy-Labs/weave` (1,358 stars, Apache-2.0, Rust, pushed the same day), the entity-level merge driver from the upstream this pass already added `sem` from. Below the activity bar while this pass looks for recently active projects: `blackwell-systems/mcp-assert` (26 stars, MIT, Go, pushed the same day), a young test harness for MCP servers.

All three entries were recorded from repository and package metadata, documentation trees, license files and registry metadata. The single installable addition was started once through `scripts/smoke_mcp.py`, which performs `initialize` and `tools/list` only. Nothing was installed into a project, no repository was analysed with `sem`, no snapshot was recorded with `syrupy` and no application was scaffolded with `enferno`.

## Installable upstream evidence

| Item | Evidence checked | Result |
| --- | --- | --- |
| Superpowers skills | [Pinned source tree](https://github.com/obra/superpowers/tree/2ce8aa15d05bd57213e6f746f953aafb7ded7a8b/skills), repository metadata, root `LICENSE`, complete archive | Three selected skill directories exist with their native frontmatter. The debugging skill links to TDD and verification, so presets include all three. |
| Python skills | [Pinned Python development skills](https://github.com/wshobson/agents/tree/0874a27b17a22e2b7c2e2bcd725768e0803cad06/plugins/python-development/skills), [upstream skill installation guidance](https://github.com/wshobson/agents/blob/main/docs/harnesses.md), complete archive | Testing and packaging each include `references/details.md` and `references/advanced-patterns.md`. These files must be copied with `SKILL.md`. |
| ECC skills and rules | [Pinned source tree](https://github.com/affaan-m/ECC/tree/25278e7d7b6cf6e6a4e7a6c8e10f14ff22f0eb5b), repository metadata, MIT license, downloaded archive | Fifteen native skill directories and six explicit rule selections were checked. Selected paths are regular files/directories; skill frontmatter names match their IDs. Archive SHA-256 and size limits were verified. See [migration evidence](ECC-MIGRATION.md). |
| agent-skills | [Pinned source tree](https://github.com/addyosmani/agent-skills/tree/aeac41d4d005999432bb7312f7ff06383a91d59d/skills), repository metadata, root `LICENSE` (MIT), complete downloaded archive | Both selected directories exist at the pin and contain a single `SKILL.md`; the skill directories hold no scripts or auxiliary files to copy. Archive SHA-256 `0211a580aab7…` recorded in the manifest. The collection's plugin manifests and hooks are out of scope for this installation. |
| planning-with-files skill | [Pinned source tree](https://github.com/OthmanAdi/planning-with-files/tree/2362ca385ad74f061aa0e7b73f56543a4b7e6df2/skills/planning-with-files), repository metadata, root `LICENSE` (MIT), complete downloaded archive | The selected directory exists at the pin with 37 entries (`SKILL.md`, `scripts/`, `templates/`, `evals/`, `examples.md`, `plan-inventory.md`, `reference.md`), and every path `SKILL.md` refers to resolves inside that directory. Archive SHA-256 `cf60990c520c…` recorded in the manifest. Nothing was installed and no agent session was started. |
| Serena | [v2.1.0 release](https://github.com/oraios/serena/releases/tag/v2.1.0), [pinned package metadata](https://github.com/oraios/serena/blob/5e4f5cd173c7ff3eed37ee3f1de6c266b937c5dc/pyproject.toml), [component licensing](https://github.com/oraios/serena/blob/5e4f5cd173c7ff3eed37ee3f1de6c266b937c5dc/LICENSE), [server configuration](https://oraios.github.io/serena/02-usage/020_running.html) | v2.1.0 pinned to full commit; Python 3.13 selected explicitly. Generic project context, LSP backend, individual tool interface; dashboard/browser/GUI opening disabled. MCP startup and discovery of 22 tools verified; symbol calls were not exercised. |
| Context7 | [MCP package README](https://github.com/upstash/context7/blob/master/packages/mcp/README.md), [client configuration](https://context7.com/docs/resources/all-clients), [npm version metadata](https://registry.npmjs.org/@upstash%2fcontext7-mcp/4.4.4) | Published stdio package `4.4.4`; Node.js `>=20.18.1`. The package README describes optional API keys for higher limits/private repositories. Hosted service behavior can change independently of the package pin. |
| Playwright MCP | [Official README](https://github.com/microsoft/playwright-mcp), [npm version metadata](https://registry.npmjs.org/@playwright%2fmcp/0.0.83) | Published stdio package `0.0.83`; Node.js `>=18`. Browser installation is a separate prerequisite. |
| Fetch MCP | [Official README](https://github.com/modelcontextprotocol/servers/tree/main/src/fetch), [PyPI version metadata](https://pypi.org/pypi/mcp-server-fetch/2026.10.24/json), [licensing](https://github.com/modelcontextprotocol/servers/blob/main/LICENSE) | Published `2026.10.24`; Python `>=3.10`; supports `uvx`. The repository is transitioning from MIT to Apache-2.0, with separate documentation licensing. |
| code-review-graph MCP | [Upstream `.mcp.json`](https://github.com/tirth8205/code-review-graph/blob/main/.mcp.json), [usage documentation](https://github.com/tirth8205/code-review-graph/blob/main/docs/USAGE.md), [PyPI version metadata](https://pypi.org/pypi/code-review-graph/2.3.9/json), [license](https://github.com/tirth8205/code-review-graph/blob/main/LICENSE) | Published `2.3.9`; Python `>=3.10`; the graph is stored inside the project. Upstream launches `uvx code-review-graph serve`; the recipe adds the documented `--repo` flag so the configured project is always indexed. A one-file temporary project built a 5-node/5-edge graph before the protocol check. |
| Fallow MCP | [MCP integration documentation](https://fallow.tools/docs/integrations/mcp/), [npm version metadata](https://www.npmjs.com/package/fallow/v/3.37.0), [installation guide](https://github.com/fallow-rs/fallow/blob/main/README.md), [license](https://github.com/fallow-rs/fallow/blob/main/LICENSE) | Published launcher `3.37.0`; Node.js `>=22`. The npm package vendors a pinned per-platform binary, so no separate install step is needed, and the documented `npx --yes --package fallow fallow-mcp` form is recorded because a `node_modules/.bin` copy is not on `PATH`. The server analyses the directory it starts in and has no project argument, so no `{project}` placeholder is used. Upstream `fallow agent install` additionally writes an `AGENTS.md` task map, installs skills, registers the server, and adds git commit and push gates; this recipe writes only the launch configuration. |
| MCP Tools Py | [Client configuration](https://github.com/MarcusJellinghaus/mcp-tools-py#mcp-client-configuration), [installation guide](https://github.com/MarcusJellinghaus/mcp-tools-py/blob/main/INSTALL.md), [PyPI version metadata](https://pypi.org/pypi/mcp-tools-py/0.1.10/json), [license](https://github.com/MarcusJellinghaus/mcp-tools-py/blob/main/LICENSE) | Published `0.1.10`; Python `>=3.11`. The server needs pylint, pytest, and mypy in its own environment. The package does not cap `mcp`, so the pin adds `--with mcp<2`; without it the default mcp 2.x resolution fails at import. |
| Repomix MCP | [MCP server documentation](https://github.com/yamadashy/repomix/blob/main/website/client/src/en/guide/mcp-server.md), [npm version metadata](https://registry.npmjs.org/repomix/1.18.1), [repository README](https://github.com/yamadashy/repomix/blob/main/README.md), [license](https://github.com/yamadashy/repomix/blob/main/LICENSE) | Published `1.18.1`; the package declares Node.js `>=22`. Upstream documents `repomix --mcp` as the stdio server and the `npx -y repomix --mcp` form as the client configuration; the pin records the published version in that form. Documented tools are `pack_codebase`, `read_repomix_output`, `grep_repomix_output`, `pack_remote_repository`, `generate_skill`, and `attach_packed_output`, which matches what the smoke check discovered. Upstream also documents `--sandbox <path>` for a confined, config-free server, plus a Claude Code plugin, an agent-skill generator, and a GitHub Action that this recipe does not configure. |
| roam-code MCP | [MCP tools documentation](https://github.com/Cranot/roam-code/blob/main/docs/mcp-tools.md), [network boundary](https://github.com/Cranot/roam-code/blob/main/docs/network-boundary.md), [PyPI version metadata](https://pypi.org/project/roam-code/14.1.0/), [license](https://github.com/Cranot/roam-code/blob/main/LICENSE) | Published `14.1.0` with the `mcp` extra, which pins its own `mcp` and `fastmcp` dependencies. Upstream documents `roam mcp` as the stdio server, `roam init`/`roam index` for the SQLite index in `.roam/`, `ROAM_DB_DIR`, and `ROAM_NO_AUTO_INDEX=1`; `docs/network-boundary.md` lists every built-in outbound trigger and payload class. The launcher pins `--python 3.12` because an unpinned `uvx` resolution on this host chose Python 3.9 and exited before the handshake. Apache-2.0 CLI and MCP server; the paid review and planned cloud layers are not part of this recipe. |
| ORM Lens MCP | [README](https://github.com/FROWNINGdev/orm-lens/blob/main/README.md), [published launcher entry point](https://github.com/FROWNINGdev/orm-lens/blob/main/cli/pyproject.toml), [PyPI version metadata](https://pypi.org/project/orm-lens/1.16.0/), [license](https://github.com/FROWNINGdev/orm-lens/blob/main/LICENSE) | Published `1.16.0` under the renamed distribution (`django-orm-lens` still installs it). The base package allows Python `>=3.9`, but the `mcp` extra requires `>=3.10`, so the launcher pins `--python 3.12`. Upstream states the server parses models and migrations statically and needs no database, no settings module, and no `manage.py`, reporting every app and model from a cold clone; Django and its migrations are the main target and SQLAlchemy, Alembic, FastAPI, and Flask are documented as preview. The same repository also ships a VS Code/Open VSX extension, a CLI, a pre-commit shim, and an agent skill directory that this recipe does not install. |
| lsp-mcp-server | [Repository README](https://github.com/ProfessioneIT/lsp-mcp-server/blob/main/README.md), [npm version metadata](https://www.npmjs.com/package/lsp-mcp-server/v/1.1.27), [bundled agent skill](https://github.com/ProfessioneIT/lsp-mcp-server/blob/main/SKILL.md), [license](https://github.com/ProfessioneIT/lsp-mcp-server/blob/main/LICENSE) | Published `1.1.27`, the release tagged `v1.1.27` (commit `2b9005387fbf5ebd101ec84cfc34a8196bf9d347`); Node.js `>=18`. It is a TypeScript bridge that drives whichever language server the project configures, so `pyright`, `python-lsp-server`, or another LSP binary has to be installed separately, and a project `.lsp-mcp.json` is needed for anything beyond the defaults. The npm package also bundles a `SKILL.md` that explains tool selection and warns that it should be re-copied when the server version changes; only the MCP launch configuration is recorded here. |
| Hippo memory MCP | [Client configuration](https://github.com/kitfunso/hippo-memory/blob/master/README.md), [agent install guide](https://github.com/kitfunso/hippo-memory/blob/master/llms-install.md), [npm version metadata](https://registry.npmjs.org/hippo-memory/3.2.2), [license](https://github.com/kitfunso/hippo-memory/blob/master/LICENSE) | Published `3.2.2`; npm declares Node.js `>=22.16.0` and the `hippo` binary. Upstream documents `hippo mcp` as the stdio server and `npx -y hippo-memory mcp` as the equivalent client configuration; the pin records the published version in that form. `hippo init` is a separate step that writes instruction-file blocks, a scheduled daily run, and commit learning, none of which this recipe performs. The store is local (`~/.hippo`, or `.hippo/` per project). |
| SeleniumBase MCP | [MCP server documentation](https://github.com/SeleniumBase/SeleniumBase/blob/master/mcp_servers/README.md), [CDP Mode documentation](https://github.com/SeleniumBase/SeleniumBase/blob/master/help_docs/cdp_mode_methods.md), [PyPI version metadata](https://pypi.org/project/seleniumbase/4.57.1/), [license](https://github.com/SeleniumBase/SeleniumBase/blob/master/LICENSE) | Published `4.57.1`; the `mcp` extra requires Python `>=3.10` and caps `mcp[cli]<3`, so the launcher pins `--python 3.13`. The server (`seleniumbase-mcp`) is part of the same distribution as the test framework, and upstream's `mcp_servers/` directory documents pure CDP Mode driving Chrome with no WebDriver and no chromedriver. `solve_captcha` interacts with several challenge types over CDP (Cloudflare Turnstile, reCAPTCHA, hCaptcha, DataDome Slider, FriendlyCaptcha) and upstream does not claim it always succeeds. |
| DBHub MCP | [Repository README](https://github.com/bytebase/dbhub/blob/main/README.md), [installation guide](https://dbhub.ai/installation), [npm version metadata](https://registry.npmjs.org/@bytebase%2fdbhub/1.5.1), [license](https://github.com/bytebase/dbhub/blob/main/LICENSE) | Published `1.5.1`; Node.js `>=22.5.0` because the SQLite path uses the built-in `node:sqlite` module. Upstream documents `npx @bytebase/dbhub` with `--transport stdio`, `--dsn`, `--readonly`, `--max-rows`, `--query-timeout`, and `--demo` (a bundled sample SQLite database), plus a TOML configuration for several databases and a launch example in the Claude Code documentation. The README is the source for the supported engines: PostgreSQL, MySQL, MariaDB, SQL Server, Oracle, and SQLite. |
| Reticle MCP | [Client configuration](https://github.com/reticlehq/reticle/blob/main/README.md), [installer](https://github.com/reticlehq/reticle/blob/main/install/install.sh), [framework guides](https://github.com/reticlehq/reticle/blob/main/docs/frameworks.mdx), [npm version metadata](https://registry.npmjs.org/@reticlehq%2fserver/3.9.0), [license](https://github.com/reticlehq/reticle/blob/main/LICENSE) | Published `3.9.0`; npm declares Node.js `>=20.11`, the `reticle` binary, and an optional Playwright peer. Upstream documents `npx @reticlehq/server@<version> mcp` for a client that already exists, and a one-line installer or `reticle setup mcp` for a machine-level setup that also appends instruction blocks and a prompt hook. Verdicts are computed locally; anonymous usage counts are on by default, and prompt upload requires linking the project. |
| Mustel MCP | [Repository README](https://github.com/mustel-py/mustel/blob/main/README.md), [package metadata](https://github.com/mustel-py/mustel/blob/main/pyproject.toml), [PyPI version metadata](https://pypi.org/project/mustel/0.3.4/), [license](https://github.com/mustel-py/mustel/blob/main/LICENSE) | Published `0.3.4`; `pyproject.toml` declares Python `>=3.10` and leaves `mcp` uncapped (`mcp>=1.0.0`), so the launcher pins `--python 3.12` and `--with mcp<2`. Upstream documents `mustel serve` as the stdio server and lists five MCP tools (`review`, `review_file`, `get_code_map`, `env`, `bootstrap`), which matches what the smoke check discovered. The README is the source for the dual dev/audit mode switch (`CI`, `GITHUB_ACTIONS`, `PRE_COMMIT`), the stat-based cache, the 1,500-token `get_code_map` claim, Jupyter `.ipynb` parsing, and the `bootstrap` behaviour that rewrites IDE configuration, `.cursorrules`/`.windsurfrules` and git pre-commit hooks - none of which this recipe performs. |

The six skill/rule source archives were downloaded from `codeload.github.com` at full 40-character commits. Their SHA-256 values in the manifest were computed from the downloaded bytes. Serena instead uses an explicit Git source revision through uvx. Skill and original rule contents are upstream third-party material; catalog descriptions, selection notes, and disclosed rule adaptations are authored for this project. No upstream archive is vendored into this repository.

| Squirrelscan MCP | [Repository README](https://github.com/squirrelscan/squirrelscan/blob/main/README.md), [CLI `mcp` command](https://github.com/squirrelscan/squirrelscan/blob/main/apps/cli/src/cli/commands/mcp.ts), [npm package](https://www.npmjs.com/package/squirrelscan/v/0.0.173), [license](https://github.com/squirrelscan/squirrelscan/blob/main/LICENSE) | Published `0.0.173`; the package declares Node.js `>=18` and one `squirrel` binary whose `mcp` subcommand starts the local stdio server, which is exactly what the smoke check launched. Upstream also documents a hosted HTTP endpoint (`https://mcp.squirrelscan.com/mcp`) and a plugin-marketplace route, both outside this recipe, and report, publish and comment scopes need the user's own account. Nothing was audited: no site was fetched, no report was written and no MCP tool was called. |
| Retentioneering skill | [Pinned skill tree](https://github.com/retentioneering/retentioneering-tools/tree/68f699f67674375c59ea26c6a719e91e83905f51/.agents/skills/retentioneering-product-analytics), repository metadata, root `LICENSE` (Apache-2.0), complete downloaded archive | The selected directory exists at the pin with five entries (`SKILL.md`, `references/api-map.md`, `references/analysis-recipes.md`, `references/gotchas-and-validation.md`, `scripts/inspect_event_log.py`), and every path `SKILL.md` refers to resolves inside that directory, including the bundled-reference table. The skill's own frontmatter carries `license: Apache-2.0` and states it needs Python >=3.11 with Retentioneering 5.x, which matches the repository's `pyproject.toml` (version 5.3.0). Archive SHA-256 `c0fe070c7ad6…` recorded in the manifest. Nothing was installed and no dataset was analysed. |
| Semble MCP | [Repository README](https://github.com/MinishLab/semble/blob/main/README.md), [installation guide](https://github.com/MinishLab/semble/blob/main/docs/installation.md), [package metadata and extras](https://github.com/MinishLab/semble/blob/main/pyproject.toml), [PyPI version metadata](https://pypi.org/project/semble/0.7.3/), [license](https://github.com/MinishLab/semble/blob/main/LICENSE) | Published `0.7.3`; `pyproject.toml` declares Python `>=3.10` and the `mcp` extra requires `mcp>=2.0,<3.0`, so the launcher pins `--python 3.12` (an unpinned `uvx` resolution on this host picks Python 3.9). Upstream documents `uvx --from "semble[mcp]" semble` as the stdio server and the corresponding `claude mcp add semble …` form for the client configuration; the smoke check discovered 2 tools (`search`, `find_related`). Upstream's installer additionally writes instruction-file blocks, a `semble-search` sub-agent and a `semble` skill, and the first run downloads the embedding model and tree-sitter grammars; this recipe performs none of that and no query was run. |
| Archy MCP | [Repository README](https://github.com/hslee16/Archy/blob/main/README.md), [MCP registry metadata](https://github.com/hslee16/Archy/blob/main/server.json), [PyPI version metadata](https://pypi.org/project/archy/0.55.1/), [published results and retractions](https://github.com/hslee16/Archy/blob/main/docs/WHAT_DIDNT_WORK.md), [license](https://github.com/hslee16/Archy/blob/main/LICENSE) | Published `0.55.1`; the package declares Python `>=3.10` and carries `mcp>=1.28.1,<3` as a base dependency, so the launcher pins `--python 3.12` and needs no `--with` override. Upstream documents `archy mcp` as the stdio server, which `server.json` also records for the package registry, and the CLI's `check` as the CI entry point. Analysis is static over the directory the server starts in, writes no state and needs no interpreter run or test execution; the smoke check discovered 14 tools and called none of them, so no project other than the temporary one was analysed. |
| Sem MCP | [Repository README](https://github.com/Ataraxy-Labs/sem/blob/main/README.md), [MCP registry metadata](https://github.com/Ataraxy-Labs/sem/blob/main/server.json), [npm version metadata](https://www.npmjs.com/package/@ataraxy-labs/sem/v/0.30.1), [bundled agent skill](https://github.com/Ataraxy-Labs/sem/blob/main/skills/sem/SKILL.md), [MIT and Apache-2.0 licenses](https://github.com/Ataraxy-Labs/sem/blob/main/LICENSE-MIT), [release assets](https://github.com/Ataraxy-Labs/sem/releases/tag/v0.30.1) | Published `0.30.1`; the package declares Node.js `>=20`, `server.json` registers it with packageArguments `mcp`, and the smoke check launched the pinned `npx -y @ataraxy-labs/sem@0.30.1 mcp`, completed `initialize` (server `rmcp` 1.6.0, protocol `2025-11-25`) and listed 8 tools (`sem_find`, `sem_grep`, `sem_impact`, `sem_check`, `sem_certify`, `sem_diff`, `sem_graph`, `sem_history`). The npm package is a wrapper that downloads the matching release binary on first run (v0.30.1 darwin-arm64 tarball, 16.8 MB; about nine minutes with a cold cache here), and the server answers about the git repository it starts in without building an index in the working tree. Upstream also documents `install.sh`, Homebrew, winget and cargo routes plus a preview Streamable HTTP transport, none of which this recipe uses. No tool was called: no repository was diffed, no `.sem` promise was written and no cloud or telemetry state changed. |

## Why some tools are reference-only

- [GitHub MCP Server](https://github.com/github/github-mcp-server) needs an authentication and tool-permission decision. Its official setup remains the entry point.
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) has browser environment assumptions beyond writing a configuration entry.
- [Sequential Thinking](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking) currently publishes `2.0.0` with Node.js `>=24`, verified through [npm metadata](https://registry.npmjs.org/@modelcontextprotocol%2fserver-sequential-thinking/2.0.0). It is not part of the starter runtime.
- [Anthropic Skills](https://github.com/anthropics/skills) and [Vercel Agent Skills](https://github.com/vercel-labs/agent-skills) are collections whose individual skills have different capabilities and license considerations. They are discovery sources, not bulk-install defaults.
- [uv](https://github.com/astral-sh/uv), [pytest](https://github.com/pytest-dev/pytest), [hypothesis](https://github.com/HypothesisWorks/hypothesis), [deptry](https://github.com/osprey-oss/deptry), and [pre-commit](https://github.com/pre-commit/pre-commit) belong in a project's development toolchain. They are not ready-to-register MCP servers. `deptry` in particular has to run inside the project environment to compare declared dependencies with actual imports.
- The twelve native LSP references — [Pyright](https://github.com/microsoft/pyright), [basedpyright](https://docs.basedpyright.com), [Pyrefly](https://github.com/meta/pyrefly), [Python LSP Server](https://github.com/python-lsp/python-lsp-server), [Ruff](https://docs.astral.sh/ruff/editors/), [ty](https://docs.astral.sh/ty/), [pytest-language-server](https://github.com/bellini666/pytest-language-server), [TypeScript Language Server](https://github.com/typescript-language-server/typescript-language-server), [gopls](https://go.dev/gopls/), [rust-analyzer](https://rust-analyzer.github.io/), [clangd](https://clangd.llvm.org/), and [Tombi](https://github.com/tombi-toml/tombi) — require compatible toolchains and an LSP client. Their raw launch commands do not speak MCP. Ruff also remains useful as a Python lint/format CLI, and `pyright`, `pyrefly`, and `ty` are mutually overlapping Python type checkers, so a project picks one.
- [Tombi](https://github.com/tombi-toml/tombi) is the only configuration-file server in that list: a schema-driven TOML formatter, linter, and language server for `pyproject.toml`, uv, Ruff, and pytest settings. It speaks LSP, not MCP, and one Rust binary is distributed through the curl installer, Homebrew, winget, `uvx`/`uv tool install`, npm, and the VS Code, Open VSX, Zed, JetBrains, Helix, Neovim, and Emacs integrations, so the launch command depends on the client a project already has. Completion and validation come from the JSON Schema Store; nvim-lspconfig registers it for `toml` files and roots it at `pyproject.toml`. Nothing was installed and no editor session was run for this entry.
- [agent-lsp](https://github.com/blackwell-systems/agent-lsp) does speak MCP, but it is distributed as a Go binary built by its own install script or release archive. There is no registry version or dependency revision to pin here, and it needs the individual language servers installed separately, so it stays a reference next to Serena rather than a configured bridge.
- [chunkhound](https://github.com/chunkhound/chunkhound) is published on PyPI and documents a stdio MCP launch, but its server did not answer `initialize` in a fresh project within the smoke window on this host: uvx first resolved Python 3.10, whose scipy build does not load on arm64 macOS, and after pinning Python 3.12 it stalled on an outbound HTTPS request during startup. Indexing is also an explicit separate step, the database is created inside the project, and semantic search or deep research needs an embedding or LLM provider. It stays a reference until the launch check passes.
- [ripwire](https://github.com/redhat-et/ripwire) is ranked call-graph CLI and context tooling whose one-line install downloads a SHA-256-verified release binary, stages seventeen agent skills for every agent it detects, and can add a commit hook; its MCP server is a flag on that same binary rather than a registry package, and no npm or PyPI package of this name exists, so there is no launch command to pin and no handshake was attempted. It is recorded next to `code-review-graph`, `repomix`, and `codebase-memory-mcp` as code-context tooling with a CLI-first, offline, single-binary shape.
- [mcpls](https://bug-ops.github.io/mcpls/) speaks MCP over LSP in the same way, with `rust-analyzer`, `pyright`, `gopls`, and other servers in one session. It is distributed as a Rust binary through cargo, its install script, release archives, or a container image, and needs those servers separately, so it stays reference-only as well.
- [lspyx](https://github.com/iyazerski/lspyx) is Python-only and speaks MCP over its own semantic layer instead of over a language server: `lspyx mcp serve` answers definition, references, outline, diagnostics and rename-preview queries from `ty` plus Ruff, with a per-workspace daemon and a CLI that exposes the same answers. It is distributed as a Rust binary through a Homebrew tap, `cargo install lspyx --locked` and `install.sh`, and it expects `ty` and Ruff in the project `.venv` or on `PATH` (`lspyx doctor` checks), so - like `mcpls` and `agent-lsp` - there is no registry package the installer could own and no handshake was attempted. Its 0-star count on 2026-11-09 makes it the least-adopted entry recorded here; it exists to cover the Python semantic-navigation lane that the other bridges reach only through other languages or other servers.
- [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) ships a native pure-C binary through its own install script, a Homebrew formula, and a Nix flake, with npm, PyPI, and Go packages that only verify and cache that runtime for the host. The documented MCP entry points at the installed executable, so no registry launch command is recorded and the wrapper path was not exercised as a launcher. Its installer also writes rules, skills, hooks, and agent configuration, which is a broader change than writing one launch configuration.
- [Semgrep](https://github.com/semgrep/semgrep), [Bandit](https://github.com/PyCQA/bandit), [pip-audit](https://github.com/pypa/pip-audit), [OSV-Scanner](https://github.com/google/osv-scanner), and [Gitleaks](https://github.com/gitleaks/gitleaks) need project-specific inputs, scan scope, reviewed policies/rules, and CI decisions. Their official metadata, licensing, and setup links are recorded in the manifest. Installing security guidance does not execute a scanner or imply a clean result. OSV-Scanner and pip-audit overlap on Python dependencies; OSV-Scanner additionally covers other ecosystems, SBOMs, and container images, and its advisory lookups reach the OSV database over the network.
- [Pipelock](https://github.com/pipelab-org/pipelock) is the runtime counterpart to the scanners in the previous bullet: it sits inline between the agent and the network (including the MCP path) and mediates egress against a policy file instead of auditing a repository after the fact. Its README describes scanning HTTP/HTTPS/WebSocket, MCP and A2A traffic plus CONNECT tunnel contents (when TLS interception is enabled) for secret exfiltration, prompt injection, SSRF, tool poisoning and risky tool-call chains, and emitting mediator-signed action receipts so a decision can be verified outside the agent runtime; `docs/attacks-blocked.md`, `docs/bypass-resistance.md`, `docs/policy-spec-v0.1.md`, `docs/mediation-envelope.md`, `docs/receipts/versioning.md` and the OWASP mapping documents carry the rules, the policy schema and the receipt format, and `pipelock demo --receipts-dir ./out` produces receipts offline with no account or server. It stays reference-only because it is a Go binary distributed through source builds, release archives, containers, an attested Helm chart and a GitHub Action (`action.yml`) rather than one of the four install types, and because running it means writing a policy and wiring a proxy for each client. Nothing was installed: no proxy was started, no policy was loaded and no traffic was intercepted.
- [FastMCP](https://github.com/jlowin/fastmcp) and the [MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk) help build integrations; they are not preconfigured MCP services.

- [ai-rulez](https://github.com/Goldziher/ai-rulez) does speak MCP for configuration reports and skill serving, but its npm and PyPI packages are Go installer wrappers that fetch a native release binary, so there is no registry launch command to pin; on this host the wrapper's own download of the v5.10.0 archive timed out and retried before any handshake. It also generates files across dozens of agent targets, which the catalog's skill and rule-pack recipes do not model. It is recorded next to `skills-cli` and `awesome-copilot` as authoring and governance tooling, and [its lock file](https://github.com/Goldziher/ai-rulez/blob/main/docs/lockfile.md) is evidence for the folder layout rather than a recipe this project installs.

- [graphify](https://github.com/Graphify-Labs/graphify) is delivered as a coding-agent skill, but the engine behind it is the `graphifyy` package and the `/graphify` skill is registered by `graphify install`, which detects the assistants on the machine and writes their configuration. Copying the skill directory alone would leave graph input and query instructions with no graph engine, which is the same boundary as Open Code Review, and its local deterministic AST parsing with explained edges and no vector store is the property worth evaluating rather than a recipe this catalog can pin. Nothing was installed and no graph was built.
- [codeboarding](https://github.com/CodeBoarding/CodeBoarding) publishes a pinnable PyPI CLI (`pipx install codeboarding`, Python 3.12), but the analysis needs a configured model provider and sends code excerpts to it, so a project would depend on credentials and provider policy before the first diagram exists; `codeboarding-render` only re-renders an analysis that already exists. It is recorded as the entry that turns a codebase into architecture documentation and diagrams for review and agent context, next to the code-context tools rather than as an installable recipe. Nothing was installed and no analysis was generated.
- [MCP Context Forge](https://github.com/IBM/mcp-context-forge) does publish a uvx-launchable package, but it is a gateway that refuses to start without generated `JWT_SECRET_KEY` and `AUTH_ENCRYPTION_SECRET` values, and its stdio transport is documented for server-side use only, so a registered configuration would not answer a first call. This is the same reasoning that keeps the GitHub and database MCP servers reference-only; what it adds is federation, registry and governance in front of many servers rather than one more tool.
- [Ruler](https://github.com/intellectronica/ruler) speaks no protocol at all: `ruler apply` reads a `.ruler/` directory and rewrites the native instruction, MCP, skill and subagent files of more than thirty coding agents, and also maintains `.gitignore` for them. That is a broader, project-wide change than the catalog's copy-based rule recipes model, and it is recorded next to `ai-rulez` as the applying counterpart to its authoring and governance layer. Nothing was installed and no file was generated.
- [Open Code Review](https://github.com/alibaba/open-code-review) speaks code review rather than a protocol this catalog can register: the reviewer is a global npm CLI that needs an LLM provider and API key configured through its own interactive setup, and its skills and agent plugins are only useful once that CLI exists. Copying the skill without the engine would leave a project with instructions and nothing to run.
- [MCP Inspector](https://github.com/modelcontextprotocol/inspector) is the reference debugging client for MCP servers, not a server a project registers, and upstream publishes it on the npm `latest` tag instead of pinning a version in its own instructions, so it is recorded as the tool to use when a recipe here does not answer the handshake.
- [MCP Toolbox for Databases](https://github.com/googleapis/mcp-toolbox) does publish launchable packages (`npx -y @toolbox-sdk/server --prebuilt=postgres`), but every useful launch needs database credentials the project must supply and the custom-tool path needs a `tools.yaml`; a written configuration would register a server that cannot answer its first query. This is the same reasoning that keeps GitHub's MCP server reference-only.
- [Spec Kitty](https://github.com/spec-kitty/spec-kitty) keeps specifications, work packages, acceptance criteria, review state, and merge decisions in the repository and runs each work package in an isolated git worktree under `.worktrees/`, with lanes (`planned`, `in_progress`, `for_review`, `approved`, `done`), `spec-kitty agent tasks status`, and the loop `specify -> plan -> tasks -> next -> review -> accept -> merge`. It is published on PyPI (`spec-kitty-cli`, Python 3.11+, `pipx`/`uv tool install`), but `spec-kitty init` installs the slash commands and skills into every harness it detects — Claude Code, Codex, Cursor, Gemini, Copilot, Windsurf, OpenCode, and Codex/Vibe/Pi/Letta/Antigravity as Agent Skills — which is a machine-level change the catalog's four install types do not model, and there is no single revision to pin: the README's Team Kitty 4.x prerelease installs `4.0.0rc2` and states that stable launch acceptance is pending, while the stable release is `3.2.7`. It overlaps `openspec` and `spec-kit` in intent and is recorded for its repo-native state, lanes, and worktree isolation rather than as another prompt template. Nothing was installed and no mission was created.
- [Elephant Goldfish Model](https://github.com/google/elephant-goldfish-model) is a plugin rather than one skill: ten reviewer prompts in `agents/` (`bootstrap_orchestrator`, `comprehension`, `structural`, `style`, `design_critic`, `implementation_readiness`, `inventive_catalyst`, `synthesizer`, `zoom_out`, `codebase_details`) support the shipped `egm-*` skills, and upstream states the constraint directly: "Install the complete plugin so its skills can read the reviewer prompts and document standards." Because those skills read repository-level prompts and standards, a pinned skill subtree would be incomplete, so it is recorded for its adversarial design-review loop rather than as an installable recipe. Setup is per harness (`claude plugin marketplace add google/elephant-goldfish-model` then `claude plugin install egm@egm`, plus documented Codex, Cursor, Copilot and OpenCode routes in `docs/`) and the desktop listings are distribution channels this catalog does not model. Nothing was installed and no plugin, agent or skill was activated.
- [Cross-Code Organizer](https://github.com/mcpware/cross-code-organizer) is a local dashboard over the harness inventory itself: it reports what Claude Code, Codex, OpenCode and DSH will actually load per project (the effective set, not only the files on disk), accounts for context budget, edits Memory/`CLAUDE.md`/`SKILL.md` markdown in place, repairs duplicates reversibly, copies skills between harnesses, and scans MCP tool descriptions for poisoning with findings that link back to the server entry. It stays reference-only because it is an interactive local application (`npx @mcpware/cross-code-organizer`, Node.js 20+, an HTTP server bound to `127.0.0.1:3847`) rather than a skill, rule pack, MCP server, or LSP bridge, and because its npm `latest` tag still points at `0.19.3` while its README documents `0.20.0` — the version skew to re-check before trusting an audit result. It reads `~/.claude/`, `$CODEX_HOME`, `~/.config/opencode/`, `$DSH_HOME`, and discovered project directories, uploads no configuration or content, and sends only an opt-in monthly activity signal (UTC month, a rotating pseudonymous ID, its version, and a harness ID). It is adjacent to `mcp-inspector` (protocol debugging) and `mcp-context-forge` (gateway and registry) rather than a duplicate of either. Nothing was installed or launched.

- [Trail of Bits Skills](https://github.com/trailofbits/skills) is a plugin marketplace of 47 Agent Skills for security and development workflows, not one installable unit: upstream's delivery is `/plugin marketplace add trailofbits/skills` plus per-plugin directories whose scripts and references differ, and its content is CC-BY-SA-4.0 rather than a plain permissive license, so nothing is copied here. It sits next to the `security-review` skill and the scanner references as the workflow layer around them.
- [PowerContext](https://github.com/oceanbase/powercontext) publishes an installable server (`uv tool install "powercontext[cli,server]==1.5.1"`, Apache-2.0) rather than a stdio MCP launch: memory, handoff and experience live behind an HTTP contract, the MCP endpoint is a curated projection over that server, and automatic capture needs per-host hooks and plugins trusted in the client (Codex `/hooks`, `UserPromptSubmit`). Running it means owning a server, a `scope_id` binding and client configuration, so it stays a reference next to `hippo-memory` and `codebase-memory-mcp`.

## Verification boundaries

This research verifies source identity, published package availability, manifest pins, selected skill/rule directory completeness, declared setup requirements, and the protocol checks below. Native rule generation is covered by this project's adapter tests; that does not imply every upstream guidance example was executed. It does not establish a security audit, benchmark ranking, or compatibility with every version of every agent. Installer tests and release CI cover this repository's configuration behavior; users still need the selected agent, required runtimes, network access, and any upstream service credentials.

### MCP protocol smoke results

On 2026-10-27, the three exact manifest launch commands passed `initialize` and `tools/list` through the official Python MCP SDK **2.3.0**, running Python **3.12.13** on macOS arm64 with Node.js **22.23.1** and uv **0.8.17**. All negotiated protocol **2025-11-25**.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `@upstash/context7-mcp@4.4.4` | `4.4.4` | 2 | Passed |
| `@playwright/mcp@0.0.83` | `1.64.0-alpha-1790635538000` | 25 | Passed |
| `mcp-server-fetch==2026.10.24` | `2026.10.24` | 1 | Passed |

The Playwright server reports its underlying implementation version, which differs from the published MCP wrapper version. No browser was opened, no MCP tool was invoked, and no Context7 query or Fetch request was made. These results establish process startup and tool discovery; they do not establish browser availability, API access, or end-to-end application behavior.

On **2026-10-29**, the same script checked the two MCP servers added that day with the same command line and Python/SDK versions on the same host. Both negotiated protocol **2025-11-25**.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `code-review-graph==2.3.9` | `2.3.9` | 30 | Passed |
| `mcp-tools-py==0.1.10` with `mcp<2` | `1.30.0` | 17 | Passed |

The `mcp-tools-py` pin carries an extra `--with mcp<2` requirement because published `0.1.10` imports `mcp.server.fastmcp` without capping `mcp`; its reported version is the service version inside the package. For both servers no MCP tool was invoked, no lint/test/mypy/rename operation was executed, and no repository beyond the temporary sample project was indexed.

On **2026-10-30**, the same script checked the MCP server added that day with the same command line, Python and SDK versions, and Node.js on the same host. It negotiated protocol **2025-11-25** as well.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `fallow@3.37.0` (`fallow-mcp`) | `3.37.0` | 43 | Passed |

The `fallow` server reports the version of the package that vendors its binary. No MCP tool was invoked, no project was analysed, and no fix, guard, or trace operation was executed. The `chunkhound` entry reviewed the same day was not admitted as a recipe: its pinned launch command was attempted with the same script and a fresh temporary project, and the server never completed `initialize` inside a 300-second window on this host — see the section above for the two failure modes that were observed.

On **2026-11-01**, the same script checked the MCP server added that day (Node.js `22.22.2` as resolved on `PATH` for this run, Python and SDK versions unchanged). It negotiated protocol **2025-11-25** as well.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `repomix@1.18.1` (`--mcp`) | `1.18.1` | 6 | Passed |

The `repomix` server reports `repomix-mcp-server` `1.18.1` and exposes `pack_codebase`, `read_repomix_output`, `grep_repomix_output`, `pack_remote_repository`, `generate_skill`, and `attach_packed_output`. No pack, no remote checkout, and no skill generation was run, no MCP tool was invoked, and no repository beyond the temporary one-file sample project was packed. The upstream documentation was not consulted for this entry beyond the launch form, the tool list, and the `--sandbox` boundary because no package install, configuration file, or plugin was added to the repository.

On **2026-11-02**, the same script checked the three integrations added that day (Python `3.12.13`, SDK `2.3.0`, and Node.js `22.22.2` on `PATH`). All three negotiated protocol **2025-11-25**.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `roam-code[mcp]==14.1.0` (`roam mcp`) | `14.1.0` | 17 | Passed |
| `orm-lens[mcp]==1.16.0` (`orm-lens-mcp`) | `1.16.0` | 13 | Passed |
| `lsp-mcp-server@1.1.27` | `1.1.27` | 29 | Passed |

`roam-code` and `orm-lens` launch through `uvx` with `--python 3.12`: both packages accept older interpreters at the package level, but their MCP extras require Python 3.10 or newer, and an unpinned `uvx` resolution on this host selected the system Python 3.9 and exited before the handshake. `roam-code` discovered `roam_search_symbol`, `roam_deps`, `roam_uses`, `roam_dead_code`, `roam_coupling`, `roam_taint`, `roam_grep`, `roam_metrics`, and `roam_ask` among its 17 tools; `orm-lens` discovered `list_models`, `find_relations`, `er_diagram`, `cascade_preview`, `nplusone_scan`, `blast_radius`, `drift`, and `impact` among its 13; `lsp-mcp-server` discovered `lsp_goto_definition`, `lsp_find_references`, `lsp_hover`, `lsp_diagnostics`, `lsp_completions`, `lsp_rename`, and the `lsp_start_server`/`lsp_stop_server`/`lsp_server_status` controls among its 29. No MCP tool was invoked: no codebase was indexed, no Django or SQLAlchemy project was parsed, no language server was started, and no agent client was configured. `ai-rulez` was reviewed the same day but not admitted as a recipe, and no MCP session was attempted for it.

On **2026-11-03**, the same script checked the integration added that day (Python `3.12.13`, SDK `2.3.0`). It negotiated protocol **2025-11-25**.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `headroom-ai[mcp]==0.42.0` (`headroom mcp serve`) | `1.30.0` | 3 | Passed |

The `headroom` launcher pins `--python 3.13` because the package requires Python 3.10 or newer and an unpinned `uvx` would resolve the interpreter itself. The server reports its own version (`1.30.0`) independently of the pinned PyPI release (`0.42.0`) and exposed `headroom_compress`, `headroom_retrieve`, and `headroom_stats`; no MCP tool was invoked, so no real tool output was compressed, nothing was retrieved from a cache, and the reported savings are unverified.
On **2026-11-04**, the same script checked the two integrations added that day (Python `3.12.13`, SDK `2.3.0`). They negotiated the protocol their SDK offered rather than a common one: `2024-11-05` for `hippo-memory` and `2025-11-25` for `reticle`.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `hippo-memory@3.2.2` (`mcp`) | `3.2.2` | 13 | Passed |
| `@reticlehq/server@3.9.0` (`mcp`) | `3.9.0` | 10 | Passed |

Both are `npx` launchers whose npm packages declare a Node.js floor (`>=22.16` and `>=20.11`), and both ran from a temporary directory with a temporary npm cache. `hippo-memory` discovered `hippo_recall`, `hippo_assemble`, `hippo_drill`, `hippo_remember`, `hippo_outcome`, `hippo_context`, `hippo_status`, `hippo_learn`, `hippo_conflicts`, `hippo_resolve`, `hippo_share`, `hippo_peers`, and `hippo_predict_baserate` among its 13 tools; `reticle` discovered `reticle_navigate`, `reticle_act_and_wait`, `reticle_session`, `reticle_verify`, `reticle_look`, `reticle_observe`, `reticle_assert`, `reticle_act`, `reticle_tools`, and `reticle_run` among its 10. No MCP tool was invoked: nothing was remembered or recalled, no app was served, no browser was opened, and no flow was verified.

On **2026-11-06**, the same script checked the MCP server added that day (Python `3.12.13`, SDK `2.3.0`). It negotiated protocol **2025-11-25**.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `misata[mcp]==0.9.8.1` (`misata-mcp`) | `0.9.8.1` | 15 | Passed |

The `misata` launcher pins `--python 3.12` for a deterministic resolution: the package accepts Python 3.10 or newer, while the `mcp` extra caps `mcp>=1.0.0,<2.0.0` because the server targets FastMCP as it exists in the 1.x line. It discovered `list_domains`, `preview_story`, `inspect_schema`, `generate_dataset`, `generate_from_schema`, `seed_database`, `create_sandbox`, `query_sandbox`, `validate_yaml`, `audit_dataset`, `explain_schema`, `solve_outcome`, `attest_dataset`, `check_realism`, and `validate_domain`. Upstream documents `seed_database` as the only tool that writes to a database. No MCP tool was invoked: no dataset was generated, no certificate was re-verified, no sandbox was created, and no database was seeded.

On **2026-11-07**, the same script checked the two MCP servers added that day (Python `3.12.13`, SDK `2.3.0`, Node.js `22.22.2`). Both negotiated protocol **2025-11-25**.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `seleniumbase[mcp]==4.57.1` (`seleniumbase-mcp`) | none reported | 24 | Passed |
| `@bytebase/dbhub@1.5.1` (`--transport stdio --demo`) | `1.5.1` | 2 | Passed |

The `seleniumbase` launcher pins `--python 3.13` because its `mcp` extra requires Python 3.10 or newer while the system Python on this host is 3.9; the server reports no version string of its own. It discovered `start_browser`, `close_browser`, `get_page_info`, `open_url`, `manage_history`, `find_elements`, `get_content`, `get_attributes`, `check_if_condition`, `click_element`, `hover_action`, `type_text`, `select_option`, `focus_element`, `wait_for_condition`, `assert_condition`, `manage_cookies`, `manage_storage`, `scroll_page`, `manage_window`, `manage_tabs`, `solve_captcha`, `save_page`, and `run_javascript`. `dbhub` reports `DBHub MCP Server` `1.5.1` and exposed `execute_sql` and `search_objects`. No MCP tool was invoked: no browser was launched, no page was visited, no SQL ran, and no CAPTCHA was attempted. The pinned `seleniumbase` launcher was resolved and cached by `uvx` during this pass, so the recorded result includes that download.

On **2026-11-08**, the same script checked the MCP server added that day with the same command line, Python and SDK versions, and Node.js on the same host. It negotiated protocol **2025-11-25** as well.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `mustel==0.3.4` with `mcp<2` | `1.30.0` | 5 | Passed |

The `mustel` launcher pins `--python 3.12` because the package requires Python >=3.10 while an unpinned `uvx` resolution on this host picks Python 3.9, and carries `--with mcp<2` for the same reason as `mcp-tools-py`: published `0.3.4` imports `mcp.server.fastmcp` without capping `mcp`. Its reported version is the FastMCP service version inside the package. No MCP tool was invoked, so no project was analysed, no code map was generated, no vulnerability lookup ran and no IDE or hook configuration was written.

On **2026-11-09**, the pinned `squirrelscan` launcher was checked the same way, from a temporary project so nothing else had to be installed.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `squirrelscan@0.0.173` (`mcp`) | `0.0.173` | 15 | Passed |

The package installs one `squirrel` binary (`npx -y squirrelscan@0.0.173 mcp` starts its stdio server). The negotiated protocol was 2025-11-25 and the discovered tools were `audit_website`, `quick_check`, `get_report`, `list_audits`, `list_issues`, `get_issue`, `comment_on_issue`, `list_rules`, `get_rule`, `list_entities`, `get_entity`, `get_entity_graph`, `compare_entities`, `get_entity_findings` and `send_feedback`. No tool was invoked, so no site was fetched, no audit ran, no report was written and no account was used.

On **2026-11-12**, the same script checked the two MCP servers added that day (Python `3.12.13`, SDK `2.3.0`). Both negotiated protocol **2025-11-25**.

| Package pin | Reported server version | Tools discovered | Result |
| --- | --- | ---: | --- |
| `semble[mcp]==0.7.3` (`semble`) | `0.7.3` | 2 | Passed |
| `archy==0.55.1` (`archy mcp`) | `0.55.1` | 14 | Passed |

`semble` reported itself as `semble` and exposed `search` and `find_related`; `archy` reported itself as `archy` and exposed `archy_score`, `archy_cycles`, `archy_check`, `archy_impact`, `archy_snapshot`, `archy_diff`, `archy_simulate`, `archy_graph`, `archy_what_to_refactor_next`, `archy_dsm`, `archy_duplicates`, `archy_conventions`, `archy_module_view` and `archy_brief`. Both servers analyse the directory they are started in, so this run was scoped to the one-file temporary project the script creates: no query was run, no index or graph beyond it was built, no layer configuration was written and no test or check was executed. The `semble` launcher pins `--python 3.12` (the package requires >=3.10 while an unpinned resolution on this host picks Python 3.9) and takes the documented `mcp` extra, which caps `mcp<3.0`; the first run of that server downloads the embedding model and tree-sitter grammars, which is why it is checked with a 300-second timeout rather than the script's 90-second default. The `archy` launcher pins the same Python for the same reason; `mcp>=1.28.1,<3` is a base dependency, so no `--with` override is needed.

Reproduce with `uv run --no-project --python 3.12 --with mcp==2.3.0 python scripts/smoke_mcp.py`. The optional script uses a 90-second timeout per server and a temporary npm cache. It forwards only network proxy/CA settings in addition to the SDK's default subprocess environment. Initial attempts on this host exposed missing proxy forwarding and SDK 2.x field-name changes in the smoke helper; the recorded results are from clean reruns after fixing both.

### Serena bridge smoke result

On 2026-10-27, the exact pinned Serena v2.1.0 launcher completed `initialize` and `tools/list` on macOS using Python 3.13, an isolated `SERENA_HOME`, and a temporary Python project. It exposed 22 tools, including symbol search, reference search, and file diagnostics. Startup and discovery took about 35 seconds. No `tools/call` request was made, and the check ended before language-server initialization completed. This verifies process launch and MCP discovery, not symbol correctness or operation inside every supported agent UI. See [the complete recipe and verification boundaries](LSP.md#verification-recorded-for-this-recipe).

MCP top-level package versions or Git source revisions are pinned. Their transitive dependency graphs are resolved by npm/uv at launch and are not fully locked by this catalog. Serena may download additional language-server dependencies when it activates a project. A registry version or Git revision pin should therefore not be described as a hermetic runtime. Skill/rule archives are checked against an exact recorded digest; an upstream archive byte change causes a verification failure until deliberately reviewed.

### 2026-11-15 candidate review

Five repositories were added as reference-only entries from a search over
`gh api search/repositories` (recent creation and push dates, topic filters) and
a web search for November 2026 agent-tooling releases. Stars, push timestamps,
licences and file trees come from `gh api repos/<owner>/<repo>` and the
`/contents` endpoint; homepages and documentation sites were checked for a 200
response. Candidates that were inspected and skipped: `janestreet/agent_skills`
(one non-development tutoring skill), `MiniMax-AI/mcode-stack` and
`yonatangross/orchestkit` (skill collections already covered by the recorded
ECC, Superpowers, agent-skills and wshobson entries), `D4Vinci/Scrapling`
(browser/scraping MCP overlapping the recorded `seleniumbase` and browser
entries), `qybaihe/bla` (release-obfuscation defence rather than a coding-agent
toolkit), and `posit-dev/positron` (the API reports `NOASSERTION` for its
licence). No installable recipe was added: `blackwell-systems/mcp-assert`,
`kyy-logs/code-review-gate-skill`, `mokevnin/easement`,
`matheuzgomes/gawain` and `ennajari/Snitch` are CLIs, skills or test runners
whose upstream install paths are not one of this catalog's four pinnable
types, and none was installed, started or run. Consequently no MCP smoke
result is recorded for this date and `docs/LSP.md` is untouched.

### 2026-11-16 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent creation and push dates and topic
filters (MCP, coding-agent skills, LSP bridge, Python packaging), plus web
searches for November 2026 agent-tooling releases. Stars, push timestamps, SPDX
licence identifiers and default branches come from `gh api
repos/<owner>/<repo>`; every GitHub blob URL recorded in `evidence` was
re-checked against the `/contents` endpoint on the recorded branch (35 links,
all present). Homepages and documentation sites were checked for a 200
response. Two actively pushed repositories (`wheelgap/wheelgap` and
`flisk-sh/flisk`) were refreshed to their later push timestamps immediately
before the write.

Candidates inspected and skipped: `vetcoders/mcp-server-semgrep` (a thin MCP
wrapper over `semgrep`, already recorded), `Lethe044/agentskill-kit` (skill
lint, scan and audit already covered by `agnix`, `skillsaw`, `skillspector` and
`skillevaluator`), `yriveiro/python-mcp` (0 stars, an aggregate of checkers
already in the catalog), `aws-samples/sample-apex-skills` (an AWS-specific
skill collection, and skill collections are already covered), browser and
scraping MCP servers, and the many freshly created 0-star, unlicensed or
`NOASSERTION` repositories returned by the recency queries. No installable
recipe was added: `pyscn`, `wheelgap`, `agentic-radar`, `flisk` and `Nreki`
ship through CLI, npm or plugin routes with unpinned versions rather than one
of this catalog's four pinnable types, and none was installed, started or run.
Consequently no MCP smoke result is recorded for this date, `docs/LSP.md` is
untouched and the count of `kind: lsp` entries remains 18.

### 2026-11-17 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent creation and push dates and topic
and keyword filters (coding-agent skills, MCP servers, LSP bridges, Python
testing and packaging, security scanning and runtime guardrails), plus a web
search for November 2026 agent-tooling releases. Stars, push timestamps, SPDX
licence identifiers, archive status and default branches come from
`gh api repos/<owner>/<repo>`; every GitHub blob URL recorded in `evidence`
was validated against the repository's recursive git tree on `main` and then
re-checked against the `/contents` endpoint (45 links, all present, with a
retry for transient 404s), and the five repositories were refreshed to their
final push timestamps immediately before the write.

The five entries fill lanes the catalog did not hold. `invaris-agentsec`
(`security-tooling`) sends adversarial inputs to a live agent over HTTP or MCP
rather than scanning an artefact, while `tego` (`security-tooling`) enforces a
written file, program and host contract on an agent process from outside it
through Landlock, seccomp, BPF and cgroups. `kith` (`delivery-workflows`)
coordinates several agents writing one repository at once with scoped claims,
isolated worktrees and resource mutexes. `qikly` (`python-toolchain`) scores a
Python test suite by planting faults in a throwaway copy of the code. `techne`
(`mcp-ecosystem`) is a checked-navigation MCP server whose ADR-0003 states the
evidence behind every answer, so an agent can distinguish an empty list that
proves absence from one that proves nothing.

Candidates inspected and skipped: threat-modelling skill and prompt
collections already covered by `mantis` and `trailofbits-skills`
(`jmanico/grim-prompter`); codebase-map and call-graph MCP servers overlapping
`code-review-graph`, `chunkhound`, `graphify`, `ripwire` and `roam-code`
(`aileron-tech/wingbox`, `coffeecoproject/layermap`, `xtelos/ripple`,
`aahlijia/dekko`); browser and scraping MCP servers; release-obfuscation
defence rather than a coding-agent toolkit (`qybaihe/bla`); a large
self-describing verification harness whose README opens with instructions to
an agent and reports its own contract version (`HLIntel/Headron`); and the
many freshly created 0-star, unlicensed or `NOASSERTION` repositories returned
by the recency queries. No installable recipe was added: all five ship through
CLI, PyPI, npm, Homebrew or plugin routes with unpinned versions rather than
one of this catalog's four pinnable types, and none was installed, started or
run. Consequently no MCP smoke result is recorded for this date, `docs/LSP.md`
is untouched and the count of `kind: lsp` entries remains 18.

### 2026-11-18 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent creation and push dates, topic and
keyword filters (coding-agent skills and rules, MCP servers, LSP bridges, Python
testing, packaging and debugging, agent observability and cost governance,
security scanning), plus web searches for November 2026 agent-tooling releases.
Stars, push timestamps, SPDX licence identifiers, archive status and default
branches come from `gh api repos/<owner>/<repo>`, refreshed immediately before
the write: the search API's `stargazers_count` again returned implausible values
(467,722, 79,888, 210,886) for unrelated repositories, so each candidate was
re-queried singly. Every GitHub blob URL recorded in `evidence` was validated
against the repository's recursive git tree on `main` and re-checked against the
`/contents` endpoint (56 links, all present).

The five entries fill lanes the catalog did not hold. `kikimimi`
(`delivery-workflows`) records an agent's live token cost, stuck-agent retries
and the context tax of unused MCP servers and skills into local Parquet, which
no recorded workflow entry measures. `cap-evolve` (`skill-ecosystem`) closes the
loop on skill quality by rewriting prompts, tool code and skill packages from
failed evaluation traces under a validation-only significance gate, where
`skillevaluator` scores and `skillsaw` lints but neither edits. `acr`
(`engineering-rules`) is a package manager for agent instructions with
versioned adapters and byte-identical preservation of user-owned files, rather
than a single-source compiler like `ruler` or `ai-rulez`. `backendskills`
(`framework-best-practices`) is the first entry in that category to ship a
reproducible controlled experiment over 150 agent runs with hidden checks and
published negative results. `skillware` (`skill-ecosystem`) treats a skill as a
versioned Python module with a typed contract, executable effect and an offline
assurance suite, instead of a Markdown instruction file.

Candidates inspected and skipped: another single-source rule sync tool
(`Chemaclass/agnostic-ai`, `sensetive5/tunestra`) overlapping `ruler` and
`ai-rulez`; architecture-drift plugins overlapping `easement`
(`MotleyAI/living-architecture`); agent-desktop and multi-agent orchestration
workspaces outside this catalog's toolkit scope (`SirAllap/agentglass`,
`KettuAI/Kettu`, `intent-hq/intent`); skill and MCP security scanners already
covered by `skillspector` and `skillsaw` (`YusufSizmaz/bekci`,
`famclaw/honeybadger`); codebase-map and call-graph servers overlapping
`graphify`, `chunkhound` and `code-review-graph` (`aileron-tech/wingbox`,
`namiq-ai/devkb`, `GeRiY/callgraph`); thin skill-lint wrappers
(`TheColliery/CoalMine`, `jasveerai88/skill-claims`); a version-specific
package-docs MCP server whose last push was 2025-06-19 and which overlaps
`context7` (`marckrenn/rtfmbro-mcp`); repositories with `NOASSERTION` or no
licence, and the many freshly created 0-star or self-promotional results. No
installable recipe was added: all five ship through unpinned CLI, PyPI, npm,
Homebrew, Go or plugin routes rather than one of this catalog's four pinnable
types, and none was installed, started or run. Consequently no MCP smoke result
is recorded for this date, `docs/LSP.md` is untouched and the count of
`kind: lsp` entries remains 18.

## Refresh procedure

Updates are curated and pinned. Regenerating installed instructions uses the catalog bundled with the installed CLI version; it does not watch upstream projects, follow new default-branch commits, or automatically import new rules, hooks, or skills. Changing an upstream pin is a reviewed catalog change.


1. Fetch repository metadata and check that the project remains active, documented, and suitable for its category.
2. Review upstream changes and license changes; do not automatically equate a larger star count with admission.
3. For a skill or rule pack, choose a full commit, download its archive, compute SHA-256, and check the selected directories/files and root license. For rules, review scopes, shared dependencies, relative links, portable transformations, and activated instruction size.
4. For MCP or an LSP bridge, verify the exact registry version or Git revision, binary entry point, supported runtime, and documented configuration. Test the server with a compatible client before expanding support claims. Keep native LSP servers and project scanners reference-only until a separate integration is deliberately implemented.
5. Update `catalog.json`, `CATALOG.md`, this research record, and relevant migration/setup documents in the same change, then exercise preview/install/repeat-install/update/remove in a temporary project.

### 2026-11-19 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent creation and push dates, topic and
keyword filters (coding-agent skills and rules, MCP servers, LSP bridges, Python
testing, packaging and debugging, agent trace replay and verification, skill
supply-chain signing, secret hygiene and cost governance), plus web searches for
November 2026 agent-tooling releases. Stars, push timestamps, SPDX licence
identifiers, archive status and default branches come from `gh api
repos/<owner>/<repo>`, refreshed immediately before the write; the search API's
`stargazers_count` was again treated only as a discovery signal, so every
candidate was re-queried singly. Every GitHub blob URL recorded in `evidence`
was validated against the repository's recursive git tree on `main` and
re-checked against the `/contents` endpoint (59 links, all present). No
upstream package, binary, hook or MCP server was installed, configured or run.

The five entries fill lanes the catalog did not hold. `eval-view`
(`python-toolchain`) snapshots an agent's whole tool-call trajectory as a golden
baseline and also freezes an external MCP server's tool definitions to detect
interface drift, where `syrupy` snapshots Python values and `mcp-assert` tests
wire-level handshakes. `trajectory-ir` (`delivery-workflows`) is a
runtime-independent, content-hash-verifiable IR for decisions and tool calls
with sealed plans, fail-closed effect classes and signed `.tir` packages, a
portable record rather than the process-level ledger `tego` keeps. `signet`
(`skill-ecosystem`) supplies the supply-chain lane the previous pass asked for:
signed, transparency-logged, immutable skill and agent publications with a
read-only MCP verification plane and revocation gates, where `acr` is a package
manager and `skillspector` a scanner. `agent-airlock` (`security-tooling`) puts a
Pydantic-strict contract at the in-process boundary where a model's arguments
reach a Python tool, including MCP CVE guards and shell/installer argument
sinks. `phantom-secrets` (`security-tooling`) keeps live credentials out of the
repository an agent reads at all, replacing `.env` values with placeholders and
injecting the real secret only from a loopback proxy, instead of scanning for a
leak afterwards as `gitleaks` does.

Candidates inspected and skipped: another local multi-agent telemetry collector
(`alibaba/loongsuite-pilot`) overlapping `kikimimi`'s cost and retry accounting;
a token-cost dashboard (`getagentseal/codeburn`) in the same lane; several
skill/MCP security scanners already covered by `skillspector` and `skillsaw`
(`snyk/agent-scan`, `Tencent/AI-Infra-Guard`, `Berserk-hub150/skillhawk`,
`pezhik/skilltotal`, `saurabh-yergattikar/ShieldMCP`); agent regression suites
overlapping the same snapshot lane (`srpadmanabhuni/agentest`,
`digline/digline`, `RicardoRB/ward-ai`); an agent audit database with session
replay overlapping the trajectory lane (`ZIZKA-AI-SL/ZizkaDB`); a second
sign-and-pin tool with only one star and three code files (`askalf/truecopy`);
guardrail-hook and skill-collection bundles already dense in the catalog
(`tillmeier/claude-code-guardrails`, `yonatangross/orchestkit`,
`first-fluke/oh-my-agent`, `melodic-software/claude-code-plugins`); and
`PrefectHQ/fastmcp`, which is the same repository as the recorded `jlowin/fastmcp`
entry after a transfer. Archived repositories and entries with an unlicensed or
NOASSERTION SPDX value were not considered. As in the previous pass, no
qualified recent Python coverage, debugging or packaging project and no new LSP
bridge appeared; the added value this round is in verification, signing and
credential hygiene rather than those lanes.

### 2026-11-20 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent creation and push dates, topic and
keyword filters (coding-agent skills and rules, MCP servers, LSP bridges, Python
testing, packaging and debugging, skill version distribution, rule-file quality,
agent harness loadout and dependency knowledge), plus web searches for November
2026 agent-tooling releases. Stars, push timestamps, SPDX licence identifiers,
archive status and default branches come from `gh api repos/<owner>/<repo>`,
refreshed immediately before the write; as in the previous passes the search
API's `stargazers_count` was treated only as a discovery signal and every
candidate was re-queried singly. Every GitHub blob URL recorded in `evidence`
was validated against the repository's recursive git tree on its default branch
(`main`, or `master` for `MairwunNx/ctxray`) and re-checked against the
`/contents` endpoint: 64 blob links, all present. No upstream package, binary,
hook, application, gateway or MCP server was installed, configured or run.

The five entries fill lanes the catalog did not hold. `skillcrew`
(`skill-ecosystem`) distributes one governed Git registry of Agent Skills to
every agent on a team, with per-team required/recommended/deprecated/blocked
statuses, a session-start hook and timer that sync without developer action,
and CI validation of pins - where `acr` packages a repository once, `ai-rulez`
and `ruler` compile one local source, `signet` signs publication snapshots and
`skills-cli` merely installs folders. `prod-code` (`mcp-ecosystem`) moves
language servers, builds and tests onto a remote LAN gateway and exposes them
to agents as native MCP tools and to editors as a drop-in LSP server, a fleet
and worktree-isolation angle the local MCP-to-LSP bridges (`serena`,
`agent-lsp`, `mcpls`, `lsp-mcp-server`, `lspyx`) do not cover; it is categorised
as `mcp-ecosystem` like `nreki` and `techne` so the '18 LSP entries' statement
stays accurate. `rulebook` (`engineering-rules`) is a native macOS application
that finds, classifies, compares, merges and audits the `CLAUDE.md` and
`AGENTS.md` files scattered across projects, where `agnix` lints them with
rules and `ruler`/`ai-rulez`/`acr` generate them from one source. `stalemap`
(`framework-best-practices`) derives which dependency APIs changed after a
model's training cutoff by diffing `.d.ts` files, changelogs and upgrade
guides, writes a bounded notes block into `AGENTS.md`/`CLAUDE.md`, and offers
an edit-time type-check guard and an MCP `search_changes` tool - a different
question from `deptry`, `wheelgap`, `osv-scanner`, `pip-audit` or `context7`.
`ctxray` (`delivery-workflows`) inspects the static loadout each harness loads
(rules, skills, MCP tools, system prompt, token cost and why each loaded) and
asserts it in CI with `*.ctxray.ts` tests and model-free policy layers, rather
than recording a runtime trajectory or cost as `kikimimi`, `eval-view` and
`trajectory-ir` do.

Candidates inspected and skipped: `sineframe/m3` and `pdbethke/corralai`,
whose GitHub SPDX value is `NOASSERTION` even though the m3 repository carries
Apache-2.0 licence text - this catalog excludes unrecognised SPDX values;
`afurmanov/harness-profiler` and `tokensafe-dev/tokensafe`, which overlap the
already dense runtime trace/cost lane (`kikimimi`, `eval-view`, `trajectory-ir`)
and the context-compression lane (`headroom`); a quality-ranked skill directory
(`the911fund/skill-of-skills`) overlapping `skillevaluator` and
`claude-plugins-official`; `Qsnh/skillsgist` (last pushed 2026-10-21) and
`slgobinath/java-index` in the same discovery/index lane; `x18n-dev/x18n` and
`polylint/skif`, which are i18n and general linting tools outside this
catalog's agent-toolkit scope; `0xmortuex/impact-mcp` (a single commit, no
substantive docs beyond a README); and a Selenium QA MCP for Python and Java
(`K11-Software-Solutions/k11techlab-selenium-qa-mcp`), whose locator and
story-to-test lane is already close to `seleniumbase` and the recorded Python
testing entries. Archived repositories and entries with an unlicensed or
NOASSERTION SPDX value were not considered. All five additions are
reference-only, so the 52 installable/configurable integrations, the 18
`kind: lsp` entries, the profiles and the source pins are unchanged.


### 2026-11-21 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over creation and push dates, topics and keywords
(coding-agent skills and rules, MCP servers, LSP bridges, Python coverage,
debugging and packaging, agent session continuity, test diagnosis and rule-file
quality), plus web searches for November 2026 agent-tooling releases. Stars,
push timestamps, SPDX licence identifiers, archive flags, fork status and
default branches come from `gh api repos/<owner>/<repo>`, refreshed immediately
before the write; as in every previous pass the search API's `stargazers_count`
was treated only as a discovery signal (values such as 472,360 or 98,511 for
young repositories appeared again) and every candidate was re-queried singly.
Every GitHub blob URL recorded in `evidence` was validated against the
repository's recursive git tree on `main` and re-checked against the `/contents`
endpoint: 60 blob links, all present. No upstream package, binary, application,
server, language server or MCP server was installed, configured or run.

The five entries fill lanes the catalog did not hold. `playwright-e2e`
(`python-toolchain`) runs Playwright and pytest suites over MCP, reads the page
as captured in the Playwright trace at the failure, proposes a locator proven
unique on that page, applies it, re-runs and reverts a fix that stays red, with
a heal guard that blocks an edit making the test assert less - where `snitch`
detects tampering after the fact and `seleniumbase` only drives a browser.
`testdesk` (`delivery-workflows`) is a desktop test runner that doubles as a
local stdio MCP server and keeps a separate queue, history and diagnostics for
each registered project across ten test tools, an orchestration angle none of
the single-suite or in-project checkers covers. `sessionflow`
(`delivery-workflows`) normalises nine on-disk coding-agent session formats
into one local SQLite index and builds provenance-linked handoff bundles,
distinct from `hippo-memory` (stored memory), `kikimimi` (runtime cost) and
`trajectory-ir` (a portable trajectory format). `symbolhop` (`mcp-ecosystem`)
is the read-only LSP bridge the previous passes found empty: five exact
navigation and diagnostic questions answered from language servers already on
PATH, with no dependencies, network or shell, categorised as `mcp-ecosystem`
like `nreki`, `techne` and `prod-code` so the '18 LSP entries' statement stays
accurate. `mothersauce` (`python-skills`) serves 26 typed, tested Python 3.15
production recipes, each with a runnable demo and when-not-to-use notes, over
MCP, a Claude Code plugin, a skill or the CLI, where the recorded Python
entries state conventions or check structure rather than supply executable
examples.

Candidates inspected and skipped: instruction-file compilers from one source
(`niksavis/basicly`, `hackmagic/guidance-runtime`, `jayweihung/agentkit`) and
context-loadout CI (`SatyamSingh-Git/ctxlock`), all overlapping `ruler`,
`ai-rulez`, `acr` and `ctxray`; install-time plugin and skill auditors
(`battlettt/plugin-warden`, `nabeerabaig/mcpwn`, `montbaga/agent-customs`)
already covered by `skillspector`, `skillsaw` and `agent-airlock`; code-graph
and codebase-map servers (`Revanthshalon/semantic-workbench`,
`d3vn0mi/hakutaku`, `syncable-dev/dsh-plugin-memtrace`) in the lane of
`codebase-memory-mcp`, `chunkhound` and `code-review-graph`; terminal-output
compaction (`shenald-dev/termlens`) overlapping `headroom`; time-travel and
trajectory debuggers (`test-bit-sys/agentbisect`, `soulboy06/forktape`,
`RitikPatill/mcp-trace-studio`) overlapping `eval-view`, `trajectory-ir` and
`kikimimi`; a ty-only Python LSP bridge (`tvproductions/gz-mcp-lsp`) whose
README states its milestone remains unaccepted and whose lane is now covered
by `symbolhop`; verification skills (`Tim-rppl/trust-pyramid`) overlapping
`verification-before-completion` and `snitch`; a design-pattern MCP with a
372 MB tree (`olk/design-pattern-mcp`); and a same-day empty repository
(`DefineFuture/capalens-check`, size 0). Archived repositories and entries
with an unlicensed or NOASSERTION SPDX value were not considered. As in the
previous five passes, no qualified recent Python coverage, packaging or
dedicated debugger project appeared; the added value this round is in test
diagnosis, multi-project test orchestration, cross-agent continuity, a real
read-only LSP bridge and executable Python practice. All five additions are
reference-only, so the 52 installable/configurable integrations, the 18
`kind: lsp` entries, the profiles and the source pins are unchanged.

### 2026-11-22 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over creation and push dates, topics and keywords
(coding-agent skills and rules, MCP servers, LSP bridges, Python static
analysis, coverage, packaging, debugging and version migration, MCP traffic
observability, rule-pack quality and agent configuration validation), plus web
searches for November 2026 agent-tooling releases. Stars, push timestamps,
SPDX licence identifiers, archive flags, fork status and default branches come
from `gh api repos/<owner>/<repo>`, refreshed immediately before the write; as
in every previous pass the search API's `stargazers_count` was treated only as
a discovery signal (values such as 9,554, 3,852, 2,076 and 488 for young
repositories appeared again) and every candidate was re-queried singly. Every
GitHub blob URL recorded in `evidence` was validated against the repository's
recursive git tree on its default branch and re-checked against the `/contents`
endpoint: 69 blob links, all present. Note that `codecov-rust-mcp` uses `dev`
as its default branch, so its evidence links are pinned to that ref rather
than `main`. No upstream package, binary, application, server, language
server or MCP server was installed, configured or run.

The five entries fill lanes the catalog did not hold. `heki`
(`python-toolchain`) is the Python static-analysis gap the previous six
passes found empty: a Rust checker that follows side effects and mutations
across calls, reporting blocking I/O two helpers below an `async def`,
database statements inside loops and quadratic patterns over 44 rules, with
exact reports certified against a 378-package corpus and a frozen holdout,
JSON/SARIF output, a native language server and an experimental Agent Skill.
`codecov-rust-mcp` (`python-toolchain`) is the coverage lane: four MCP tools
over stdio or Streamable HTTP expose Codecov PR patch totals, exact missed
changed lines, commit totals and per-file line reports, so an agent can ask
which lines a change left uncovered instead of only running or scoring tests.
`python-upgrade-runner` (`python-toolchain`) is the version-migration lane the
previous pass recommended: a staged Agent Skill with a passing baseline, a
scan of 161 standard-library removals for Python 3.8 to 3.14 and a recorded
test result per stage, refusing success claims for an interpreter the suite
never ran on. `mcp-doctor` (`build-mcp`) validates the client configuration
file itself across nine agent dialects with per-client JSON schemas, golden
fixtures, field-drop reporting, two non-semantic lint fixes and a real
initialize handshake - a level below `mcp-inspector` (driving a server) and
`mcp-assert` (asserting over handshakes). `mcp-spy` (`mcp-ecosystem`) records
what a real agent actually sent on the wire, pairing requests, responses,
notifications and stderr with timings and token estimates in a local SQLite
log, then replays, mocks, schema-checks and gates those calls with a
hash-chained audit trail, distinct from `kikimimi` (runtime cost), `ctxray`
(static loadout), `eval-view` (trajectory baseline) and `trajectory-ir`
(portable trajectory format).

Candidates inspected and skipped: rule-pack compilers and guardrail
distributors (`mde-pach/claude-forge`) overlapping `ai-rulez`, `ruler`, `acr`
and `ctxray`; MCP security scanners (`devlab-group/mcp-scanner`) in the lane
of `skillspector`, `skillsaw` and `agentic-radar`; MCP snapshot, cassette and
schema-drift test harnesses (`pie527645-cloud/mcp-cassette`,
`louisnguyen2005/mcp-regress`, `celaldrg/mcpsnap`,
`AgnetAcount/schemaguard`, `snowyLumiere/mcp-chaoswalk`,
`balasaikunapareddi/agent-eval-harness`) overlapping `mcp-assert`,
`eval-view` or the newly recorded `mcp-spy`; a reliability/fault-injection
engine (`aliengineering-byte/resilireplay`) whose default-branch commits stop
at 2026-09-04 and whose lane is covered by `mcp-assert`; codebase-map and
definition-index tools (`okamyuji/ferrindex`, `myoo-ai/cli`) and another
universal MCP-to-LSP bridge (`AbysmalBiscuit/mcpls`) overlapping
`chunkhound`, `symbolhop` and the existing `mcpls` entry; a skill discovery
catalogue (`devohmycode/Skills-Atlas`) overlapping `skillcrew` and
`skills-cli`; a pre-alpha native Linux debugger (`icp4u/xodb`) whose README
states it began as a 24-hour challenge project and is off-scope for Python
and Web development; AGENTS.md generators, single-source rule compilers and
loadout CI tools already covered by `ruler`, `ai-rulez`, `acr` and `ctxray`;
and a guarded dev-tools MCP server (`alexgeorghiou/mcp-devtools-server`) with
an empty tree (size 0). Repositories with an unlicensed or NOASSERTION SPDX
value (`chaudharyvivek1/cutforge`, `leonardo-moraes360/toolbelt`,
`wangwanjie/Lumen`, `Innei/ryugi`, `wuyoscar/AISafetyHot`) were excluded under
the rule recorded on 2026-11-20, as were archived repositories. As in the
previous six passes, no qualified recent Python packaging or dedicated
debugger project appeared; the added value this round is in Python effect
analysis, coverage facts, interpreter migration and two distinct MCP
configuration/transport validation layers. All five additions are
reference-only, so the 52 installable/configurable integrations, the 18
`kind: lsp` entries, the profiles and the source pins are unchanged.

### 2026-11-23 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent creation and push dates, topics and
keywords (coding-agent skills and rules, MCP servers, LSP bridges, Python
packaging, debugging, coverage and version migration, rule-pack quality,
MCP server regression and observability, agent cost attribution and skill
supply-chain tooling), plus web searches for November 2026 agent-tooling
releases. Stars, push timestamps, SPDX licence identifiers, archive flags and
default branches come from `gh api repos/<owner>/<repo>`, refreshed
immediately before the write; the search API's `stargazers_count` was used
only as a discovery signal and every candidate was re-queried singly. Every
GitHub blob URL recorded in `evidence` was validated against the repository's
recursive git tree on its default branch and re-checked against the
`/contents` endpoint: 69 blob links, all present. One tooling detail worth
recording: passing `-f ref=<branch>` to `gh api` on a GET `/contents` request
makes the CLI send the value as a request body and returns a spurious HTTP
404 for a file that exists, so this pass put `?ref=<branch>` in the URL
instead; a first verification run that used the `-f` form reported 69 false
misses and was aborted before anything was written. No upstream package,
binary, application, server, language server or MCP server was installed,
configured or run. Branch name, `checked_at` and every document date are
2026-11-23 CST; this pass did not cross midnight.

The five entries fill lanes the catalog did not hold. `pydantic-ai-skills`
(`python-skills`, 382 stars) is the first entry to make Agent Skills a
capability of a Python agent framework rather than a folder a client reads:
progressive disclosure of `SKILL.md` packages, filesystem and programmatic
skills, remote registries, bundled-file execution, hooks and a sandbox, with
an explicit comparison against `pydantic-ai-harness`. `mipcode`
(`python-toolchain`, 2 stars) checks a Python change for *other files* it
left inconsistent - a caller missing a newly required argument, a wrapper
that does not forward a new option, an override that no longer matches its
base - which is a different question from `heki` (side effects), `pyscn`
(dead code), `deptry` (declared dependencies) or `archy` (import graph), and
ships a source-only `mip-delta`, an Agent Skill and an MCP server.
`python-package-template` (`python-toolchain`, 2 stars) finally closes the
Python packaging gap that seven consecutive passes found empty: a template
that starts a PEP 621 src-layout package with strict typing, nine configured
checks, CI and release workflows, a man page and a bootstrap agent skill,
rather than more guidance prose or recipes. `devlogs` (`python-toolchain`, 0
stars) opens the runtime-debugging lane: a drop-in Python `logging.Handler`
that indexes development logs in OpenSearch and exposes search over MCP, so
an agent can read real tracebacks itself. `prefix-cache-audit`
(`delivery-workflows`, 0 stars) attributes lost prompt-prefix cache hits to
the exact prompt segment that broke them and prices a canonical-ordering
recovery, with seeded synthetic traces that score the instrument itself;
`kikimimi` records runtime token cost, `ctxray` inspects a static loadout and
`eval-view` snapshots trajectories, but none diagnoses cache reuse.

Candidates inspected and skipped: repositories with no detected SPDX licence
or `NOASSERTION`, including `ScottAlbertine/JuneBug` (an MCP server that lets
an LLM drive a Python debugger, which would have filled the dedicated-debugger
gap but ships with no licence and is excluded under the rule recorded on
2026-11-20), `antheo-design/skills`, `Vieeeeeee/wibi-style`,
`vittoriocompagno/memtwig`, `sineframe`-style unlicensed results and the
many 0-star self-promotional skill dumps; remote MCP audit, smoke-test and
upgrade-comparison tools (`atr-one/mcp-probe`,
`simplymanas/mcp-master-tester`, `soft2u/mcp-upgrade-check`,
`dungfundopt/mcp-schema-fuzzer`, `RitikPatill/mcp-trace-studio`) overlapping
`mcp-assert`, `mcp-doctor` and `mcp-spy` (mcp-probe's tool-catalog
context-cost estimate is the most interesting of these but the handshake,
schema lint, scenario assertions and CI baseline still sit in the same lane);
usage-based skill-context pruning (`0718lol/skill-slim`) overlapping
`ctxray`, `skillsaw` and `skillevaluator`; AI-written-code and code-smell
linters (`VoidH4x0r/slopgate`, `cheickmec/smellcheck`) overlapping `heki`,
`pyscn`, `snitch` and `playwright-e2e`; pre-PR verification skills
(`0718lol/pr-test-receipt`) overlapping `verification-before-completion` and
`snitch`; agent-evaluation harnesses (`alexaiarchitect/claude-agent-sdk-skills`,
`EnderZhou/agent-skill-publisher`, `cerredz/Vidbyte-SDK`) overlapping
`eval-view` and the agent-eval lane already rejected on 2026-11-19;
codebase-map and semantic-graph servers (`Luqueee/kivgraph`,
`aileron-tech/wingbox`, `grahambrooks/symgraph`, `IVRZ-da/agentiker-code-intel`,
`myoo-ai/cli`) overlapping `graphify`, `chunkhound` and `symbolhop`;
scanner-result aggregation and prioritisation (`draugr-dev/draugr`,
`Ricardoarangob26/xolotl`) under the aggregation rule recorded on
2026-11-16; repository-health and general log/observability products
(`m4bwav/everkeep`, `tracepanel/django-tracepanel`, `marrrkkk/stacknext`)
outside this catalog's toolkit scope or in lanes already covered by
`testdesk` and `playwright-e2e`; call-level cost attribution
(`My16210/agentcost`, `dok4everak47/dsh-trace`) overlapping `kikimimi`; and
thin one-commit or empty-tree projects (`swaits/sisi`, created on the review
day, `0718lol/pr-test-receipt` with an empty size) plus the many rule,
skill and hook bundles (`sacuadros/agent-harness`, `jrechet/harness-ai`,
`ericfurspan/mentat`, `regulad/skills`, `JAdshead/toolkit`,
`interias/agent-skills`) that repeat the already dense single-source rule
compiler and skill-collection lanes. Web results also surfaced FastMCP 4.2.0
(server-side skills, 2026-11-13) and `marckrenn/rtfmbro-mcp`; both are
already represented by the existing `fastmcp` and `context7` entries, so no
new entry was created for a release of a catalogued repository. As in the
previous pass, no qualified dedicated Python debugger with a clear licence
appeared; the added value this round is in Python framework skills,
cross-file contract consistency, greenfield packaging, runtime-log
debugging and a narrowly defined prompt-cache cost instrument. All five
additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins
are unchanged.

### 2026-11-24 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent creation and push dates, topics and
keywords (coding-agent skills and rules, MCP servers, LSP bridges, Python
coverage, packaging, debugging and version migration, rule-pack quality,
MCP server regression and observability, agent cost attribution and skill
supply-chain tooling), plus web searches for November 2026 agent-tooling
releases. Stars, push timestamps, SPDX licence identifiers, archive flags and
default branches come from `gh api repos/<owner>/<repo>`, refreshed
immediately before the write; the search API's `stargazers_count` was used
only as a discovery signal and every candidate was re-queried singly. Every
GitHub blob URL recorded in `evidence` was validated against the repository's
recursive git tree on its default branch and re-checked against the
`/contents` endpoint with `?ref=` in the URL query string: 75 blob links, all
present. One default branch in this batch is `master` (`trace2rules`), so its
evidence links use that ref rather than `main`. No upstream package, binary,
application, server, language server or MCP server was installed, configured
or run. Branch name, `checked_at`, `reviewed_at` and every document date are
2026-11-24 CST; this pass did not cross midnight.

The five entries open lanes the catalog did not hold. `library-skills`
(`skill-ecosystem`, 850 stars) is the first entry to source Agent Skills from
inside the exact installed version of a library: it scans a project's Python
or JavaScript dependencies for skills the library authors shipped, installs
them as relative symlinks, repairs stale managed links and removes only the
links it created. `stalemap` diffs dependency APIs after a model cutoff and
writes notes into AGENTS.md, `skills-cli` installs skill folders from GitHub
and `skillcrew`/`signet`/`acr` govern registries and packages; none keeps a
skill byte-aligned with the installed package version, and FastAPI 0.162.2
and Streamlit now ship skills this CLI can place. `modern-web-guidance`
(`framework-best-practices`, 25,796 stars) is the first browser-vendor corpus
in the catalog: skills stewarded by the Chrome, Edge, Firefox and MDN teams
with compatibility data over 269 web features, a `search`/`retrieve` CLI, a
`legacy-scan` that finds outdated patterns in a real codebase and an eval
dashboard; it addresses web development directly rather than the Python
toolchain, and is distinct from `stalemap` (dependency API drift),
`backendskills` (backend correctness) and ECC's `frontend-patterns`.
`woolly` (`engineering-rules`, 14 stars) fills the rule-pack quality lane that
several passes found empty: it binds each line of CLAUDE.md, AGENTS.md, Cursor
rules and agent memory to the code it names, re-checks it against git history
on every commit, reports the commit that invalidated it and offers
`woolly check --fix`, where `rulebook` only classifies instruction files and
`hippo-memory` decays recalled memories. `crapkit` (`python-toolchain`, 1
star) joins per-function cyclomatic complexity with branch coverage from a
project's own coverage.py artifact into a CRAP score, a churn-ranked worklist
and a ratchet commit gate exposed over CLI, MCP and a GitHub Action;
`codecov-rust-mcp` reports Codecov facts and `pyscn`/`heki` analyse source
statically, but none gates a commit on combined complexity and uncovered
risk. `trace2rules` (`engineering-rules`, 6 stars) measures rules against
behaviour instead of structure: it ingests agent trajectories into DuckDB,
marks each AGENTS.md rule observed, compliant, violated, unobserved or
already enforced by CI/pre-commit, then validates a proposed rules file
against the same sessions; `eval-view` snapshots trajectories as golden
baselines and `sessionflow` indexes sessions for handoff, but neither audits
whether a written rule was followed.

Candidates inspected and skipped: repositories with no detected SPDX licence
or `NOASSERTION`, and the many 0-star self-promotional skill and rule dumps
(`arquivomentodedados-lab/claude-code-essentials`, `RumaSU/agents-md`,
`TaheBenSaid/agent-rules-starter`, `khasky/silverback`,
`stvdn/agents-md-template`, `fsodano/writing-skills`); single-source rule
compilers and correction-to-rule loops (`SatyamSingh-Git/ctxlock`,
`Shine-5705/adaply-loop`, `ReviewDebtZero/rd0-trellis`,
`MohitBhatnnagar/coding-agent-config`, `abca12a/gate-first`) overlapping
`ruler`, `ai-rulez`, `acr`, `ctxray` and the rule-pack lane; skill lint and
discovery (`yqecea/skill-doctor`, `humle93/mcp-index`,
`ATLURI0001/Mcp-Server-Atlas`, `Caqil/mcp-servers-dataset`,
`hostedmcphq/mcp-servers-dataset`, `Asugawara/agent-radar`) overlapping
`agnix`, `skillsaw`, `skillevaluator`, `skills-cli` and `skillcrew`; MCP
server audit, grading and smoke tools (`DcodeNischal/mcp-check`,
`isokron-ai/mcp-check-registry`, `RitikPatill/mcp-trace-studio`,
`seaworld008/ai-test-workbench`) overlapping `mcp-assert`, `mcp-doctor` and
`mcp-spy`; skill and MCP supply-chain signing and scanning
(`lanbass869-cell/canari`, `TAM-DS/deadbolt`, `ElmatadorZ/Genesis-security`,
`CorvexDevelops/ai-security-rules`) overlapping `signet`, `skillspector`,
`invaris-agentsec` and `agent-airlock`; codebase maps and code-index MCP
servers (`Thatgfsj/codeidx`, `cylewitruk/lodestone`,
`lnmunhoz/agent-instructions-map`) overlapping `chunkhound`, `graphify`,
`symbolhop` and `ctxray`; time-travel replay and trajectory stores
(`Benni-OS/agent-trace-replay`, `nagarjunak-pixel/tracegit`,
`kfairley9999/agentreplay`, `creativeuncommons/AgentTrace`) overlapping
`trajectory-ir` and `eval-view`; multi-agent desktop workspaces and terminal
dashboards (`koorchik/swarmy`, `renjiegod/dsh-godbot`,
`flyingriverhorse/Koloni`, `Sumeet-basfore/ilvuno-code`,
`santigonzalezballbe-arch/CoDev`) outside this catalog's toolkit scope;
browser and scraping MCP servers (`nhrbuilds/flashbrowse`,
`xy-tuoren/browserpilot`, `TomSzenessy/RelayBrowser`) overlapping
`chrome-devtools` and `playwright`; platform-specific skill libraries
(`SAP/ai-skills-library`, `anasAsh/Sibawayh`) under the rule recorded on
2026-11-16; and domain-specific MCP servers for legal, telecom, NAS, SAP,
CAD and gaming APIs, which are outside the Python and Web development focus.
Two LSP-bridge candidates appeared (`qompassai/theodolite`, 0 stars, and
`AbysmalBiscuit/mcpls`, 0 stars) but were left out: both are unreleased,
self-reported Rust studies whose READMEs describe machine-local verification
and pinned server sessions rather than a documented integration, and the
catalog already holds 18 `kind: lsp` entries including `symbolhop`;
`padrisimo/mcp-wasm-sandbox` (a Wasmtime sandbox for agent-generated tools)
was likewise left as a phase-2 research preview. `jabbott-iii/Grimoire`
explicitly states no version has been released, so its install commands do
not yet work. Web results also surfaced `shadcn/improve`,
`backnotprop/plannotator` and `addysosmani/agent-skills`; the first two are
plan/review workspaces rather than toolkits and the last is already
represented by `code-review-and-quality` and
`observability-and-instrumentation`. All five additions are reference-only,
so the 52 installable/configurable integrations, the 18 `kind: lsp` entries,
the profiles and the source pins are unchanged.


### 2026-11-25 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent push dates, topics and keywords
(coding-agent skills and rules, MCP servers, LSP and DAP bridges, Python
packaging, coverage and debugging, dependency trust gates, context-window
accounting, QA regression gates and skill supply chain), plus two web
searches for November 2026 official agent-tooling and LSP-bridge releases.
Stars, push timestamps, SPDX licence identifiers, archive flags and default
branches come from `gh api repos/<owner>/<repo>`, refreshed immediately
before the write; the search API's `stargazers_count` was used only as a
discovery signal (this pass again returned impossible values such as 99,823
and 50,310) and every candidate was re-queried singly. Every GitHub blob URL
recorded in `evidence` was validated against the repository's recursive git
tree on its default branch and re-checked against the `/contents` endpoint
with `?ref=main` in the URL query string: 78 blob links, all present. All
five default branches are `main`. No upstream package, binary, application,
server, language server, debug adapter or MCP server was installed,
configured or run. Branch name, `checked_at`, `reviewed_at` and every
document date are 2026-11-25 CST; this pass did not cross midnight.

The five entries open lanes the catalog did not hold. `mcp-ade`
(`mcp-ecosystem`, 0 stars, EPL-2.0) is the first bridge here to run the
Debug Adapter Protocol and Build Server Protocol next to LSP: 47 declarative
extensions cover 52 language servers and nine debug adapters, the Python
extension pairs Pyright with `debugpy`, and web work is covered by the
HTML/CSS/JSON, Vue, Svelte and Angular extensions. `agent-lsp`, `mcpls`,
`symbolhop`, `nreki` and `prod-code` stop at navigation, diagnostics or
pre-write type checks, so DAP-backed Python debugging - the gap left open on
2026-11-23 when `ScottAlbertine/JuneBug` had no licence - is now reachable
without a graphical IDE. The repository is an Eclipse Foundation project
proposal in community review, so the notes state that caveat. `pkgtruth`
(`python-toolchain`, 4 stars) checks the package name itself against npm and
PyPI registry ground truth before an install command reaches a lockfile:
hallucinated names, confusable decoys, deprecated shims and npm security
placeholders, with a weekly regenerated census of 242 well-known packages.
`pip-audit`, `osv-scanner`, `mustel`, `deptry` and `wheelgap` all audit names
that already resolve, for CVEs, declared-versus-used imports or wheel
availability. `agentcheck` (`security-tooling`, 5 stars) targets instruction
files a project already commits rather than third-party skill packages: 15
named rules decode invisible Unicode Tag characters, bidi overrides,
zero-width text, homoglyphs, HTML-comment instructions and exfiltration
endpoints across more than 20 CLAUDE.md, AGENTS.md, Cursor rules and MCP
config surfaces, with benign/malicious fixtures and SARIF output;
`skillspector` scans packages before installation, `invaris-agentsec`
red-teams a running agent and `phantom-secrets` guards credentials.
`verdict-qa` (`delivery-workflows`, 33 stars) governs the lifecycle of QA
conclusions instead of agent behaviour: stable finding IDs with ages,
`NEW/STILL_OPEN/RESOLVED/REGRESSED` deltas, five evidence-graded red-test
classifications, flake quarantine with an expiry, four possible verdicts, an
immutable hashed contract and a read-only hook, plus a published record of
the tester's own misses; `eval-view` snapshots trajectories, `mcp-assert`
tests MCP wire handshakes, `playwright-e2e` repairs failing tests and
`snitch` catches weakened assertions. `context-inspector`
(`delivery-workflows`, 5 stars) measures a running session's context window
split into six live token budgets - MCP schemas, native tools, registered
skills, system and AGENTS.md rules, DCP pruning records and conversation
payloads - next to cache-hit and auto-compaction thresholds, where `ctxray`
is a static CI assertion, `headroom` compresses tool output, `kikimimi`
records cost offline and `prefix-cache-audit` prices lost cache hits.

Candidates inspected and skipped: repositories with no SPDX licence or
`NOASSERTION` (`host452b/polish`, `assafsela-ai/Skills`,
`rhesis-ai/skills`, `Bencibr/bugx`, `Adit12T/ai-eval`, `eboye/eboye-vue-grid`,
`Ashwin-RN/agent-bridge`, `Iapa/ctxview`, `bluelovers/ai-agents-profile`,
`egedeniz1741/security-decay`, `nmb0725/cognition-gated` and
`ScottAlbertine/JuneBug`, the last still lacking a licence after the
2026-11-23 check); empty or trivial repositories
(`gener8v/gener8v.guidelines.code-quality`, size 0);
skill and rule dumps and single-source sync tools
(`Chemaclass/agnostic-ai`, `Jack91124/ai-extension-manager`,
`cargopete/kitbag`, `Kasakir-AI/agent-sync`, `cgraf78/agent-rules-sync`,
`YoussTech-Gn/agentbrief`, `erickdronski/agentsmith`,
`LeeYudok/agents-scaffold`, `TheAxeC/ordo`, `rizonesoft/Conclave-SDK`,
`J-nowcow/awesome-korean-agent-skills`, `sickn33/agentic-awesome-skills`,
`JerryLiu369/awesome-quant-skills`, `berataras/agent-system-kit`,
`daniel-kindl/dkstack`, `khasky/silverback`, `HelixDevelopment/constitution`)
overlapping `ruler`, `ai-rulez`, `acr`, `ctxray`, `skillcrew` and the
2026-11-16 rule on platform-specific skill libraries (`NVIDIA/skills`,
`rhesis-ai/skills`); agent frameworks and hosted runtimes rather than
toolkits (`evalstate/fast-agent`, `KryptonGao/VelaHarness`,
`psyb0t/peen`, `patrickab/agent-factory`, `mdsabibahamedsad/Open-Agent`);
dependency-trust and supply-chain gates overlapping the admitted `pkgtruth`
(`Seavleu/installgate`, `Tony-Stark2025/piton`, `Capacium/capacium`,
`solanabr/safe-ai-skill`, `maxgfr/ultrasec`, `neomatrix369/AgentVetter`,
`gkdataio/misconfig`, `cogniumhq/skillsregistry`); agent eval and regression
harnesses (`gabeparra/agent-gate`, `hugaidev/agent-evalkit`,
`JavierFrancoLeal/autonomy-ladder`, `aayushkrm/passk`,
`balasaikunapareddi/agent-eval-harness`, `AlfredBateman/AgentProbe`,
`randomittin/heimdall`, `stainless-code/verdict`,
`alexaiarchitect/claude-agent-sdk-skills`) overlapping `eval-view`,
`mcp-assert`, `mcp-spy` and the admitted `verdict-qa`; CI test intelligence
and coverage services that need a hosted account
(`BuildPulseLLC/buildpulse-mcp`, `qase-tms/qase-quality-supervisor`,
`klrlabs-studio/coverctl`, `TestChimp/testchimp-mcp-client`,
`nikolaylosev/sessionlens`) overlapping `codecov-rust-mcp`, `crapkit` and
`playwright-e2e`; memory and code-index platforms
(`ClickHouse/loom`, `knight22-21/CodePrism`, `STAIxBWLB/agent-mem`,
`knight22-21/CodePrism`) overlapping `codebase-memory-mcp`, `chunkhound`,
`powercontext` and `hippo-memory`; MCP observability and verification
sidecars (`QWED-AI/qwed-mcp`, `mcpsmiths/tracehub-mcp`,
`IntelligenceLattice/flowlog`, `RitikPatill/mcp-trace-studio`,
`decentralizeallengineering/toolcensus`) overlapping `mcp-spy`, `kikimimi`
and `prefix-cache-audit`; a Django debug panel with no agent, skill, MCP or
LSP surface and no code of its own (`tracepanel/django-tracepanel`);
framework-migration skills whose only recent representative is 0-star and at
the edge of the review window (`silkyland/transform-my-repo`); and LSP
bridges already represented or unreleased (`bug-ops/mcpls` is already in the
catalog, `AbysmalBiscuit/mcpls` is a 0-star self-reported study,
`asgharali2049/BizBridge-AI` has no licence). Domain-specific MCP servers
for trading, quant finance, game engines, emulation, DCC/CAD, malware
reverse engineering, voice AI and genomics (`chainstacklabs/pumpclaw`,
`scry-mcp/scry-dosbox-x`, `dcc-mcp/dcc-mcp-unreal`,
`malwarelens/revlab-mcp`, `alfonsoguv/deepdna-mcp`,
`RosenAdvertising/ultravox-mcp` and similar) are outside the Python and Web
development focus. Web results also surfaced `ChromeDevTools/chrome-devtools-mcp`
v1.11-v1.13, `tiangolo/library-skills`, `PrefectHQ/fastmcp` 4.2.0 and
`anthropics/skills` mcp-builder, all already represented by existing entries
(`chrome-devtools`, `library-skills`, `fastmcp`, `anthropic-skills`). All
five additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins
are unchanged.

### 2026-11-26 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent push dates, topics and keywords
(coding-agent skills and rules, MCP servers, LSP and DAP bridges, Python
toolchain, coverage and debugging, rule-pack quality, MCP regression gates,
skill supply-chain signing and web/framework migration), plus three web
searches for November 2026 official agent-tooling releases. Stars, push
timestamps, SPDX licence identifiers, archive flags and default branches come
from `gh api repos/<owner>/<repo>`, refreshed immediately before the write;
the search API's `stargazers_count` was used only as a discovery signal (this
pass again returned impossible values such as 467,722) and every candidate was
re-queried singly. Every GitHub blob URL recorded in `evidence` was validated
against the repository's recursive git tree on its default branch and
re-checked against the `/contents` endpoint with `?ref=main` in the URL query
string: 84 blob links, all present. All five default branches are `main`. No
upstream package, binary, application, server, language server or MCP server
was installed, configured or run. The review began 2026-11-26 at 23:30 CST
and finished after midnight, so the branch is
`feat/catalog-daily-20261127` while `checked_at`, `reviewed_at` and every
document date are 2026-11-26, following the 2026-11-17/18/19/20 precedent.

Two first-party official projects lead this pass. `stitch-skills`
(`framework-best-practices`, 13,193 stars, Apache-2.0) is a
`google-labs-code` library of sixteen Agent Skills and three plugin bundles
that carry a Google Stitch design in both directions: `code-to-design`,
`extract-design-md` and `extract-static-html` lift a design system out of
frontend source, while `react-components`, `react-vite-dashboard`,
`react-native` and `shadcn-ui` generate validated component trees with
scripts, resources, examples and tests; `design-md`, `taste-design`,
`site-md`, `enhance-prompt` and `stitch-loop` add a SITE.md constitution, an
anti-generic standard and multi-page validation. `modern-web-guidance` keeps
an agent on current web platform APIs with browser-vendor compatibility data
and a legacy-pattern scan, `frontend-patterns` and `backend-patterns` are rule
sets, `ui-ux-pro-max` queries a local design database and `backendskills`
scores backend readiness; none performs design-to-code generation. The README
states it is not an officially supported Google product, every workflow needs
the hosted Stitch MCP server and credentials, and OpenCode needs manual skill
copies with renamed kebab-case frontmatter, so the notes record those caveats.
`secpriv-skill` (`security-tooling`, 12 stars, MIT) is a `facebookresearch`
artifact: one SKILL.md system prompt that reviews a single source file across
20 CWE-mapped security and 10 GDPR-mapped privacy categories with a shared
flow_id, traces source-to-sink transformation state and suppresses findings
with seven validator rules, measured on a 128-case Python and HTML benchmark
with 30 near-miss true negatives, 10 held-out cases, eight cross-domain cases
and a full evaluation harness. `trailofbits-skills` is a 47-skill marketplace,
`mantis` runs agentic vulnerability research, `agentic-radar` maps framework
workflows to OWASP lists, `skillspector` scans packages before installation,
`agentcheck` scans committed instruction files and `invaris-agentsec`
red-teams a running agent; none publishes a measured, unified security and
privacy review skill. The benchmark scores are upstream self-reports from paid
model runs, cross-file flows are invisible and the category schema is frozen.

`codex-config-doctor` (`engineering-rules`, 0 stars, MIT) opens the config
truth lane: a dependency-free Node program, running outside Codex and changing
nothing, that lists every config layer in the order Codex applies it with the
source of each merged key, marks files missing, skipped for an untrusted
project or broken by a TOML error, shows AGENTS.md against the 32 KiB
truncation cap, reports 44 lint findings with file, line, what Codex does and
the fix, answers `why "<command>"` with the approval policy, sandbox and rule
that matched, and computes the exact tokens of a first request. Each
explanation line is labelled verified, documented or not verified, and the
behaviour was put to the real codex binary through a fake API on 127.0.0.1.
`mcp-doctor` validates and converts MCP client configs across nine agents,
`ctxray` statically asserts a loadout in CI, `rulebook` compares instruction
files, `woolly` flags lines naming removed code, `trace2rules` audits
AGENTS.md compliance and `cross-code-organizer` inventories what an agent
loads; none explains one agent's effective merged configuration. Caveats: it
targets Codex CLI only, two findings rest on documentation rather than the
binary, and the Codex-side cost figures are pinned to 0.170.0. `ajiro-api`
(`python-toolchain`, 0 stars, MIT) statically scans FastAPI, Next.js Route
Handlers, Hono, Express and Go net/http, chi and Echo routes into one plain
YAML file per endpoint, runs those files as regression tests and serves them
as mocks, so an agent can implement, scan, test, fix and re-test with no
human in the loop; `scan` writes only `source`, implicit smoke tests hit only
safe verbs unless `--smoke-unsafe` is passed, and `--json` returns the request,
response body and handler location. `playwright-e2e` diagnoses a failing
browser test, `verdict-qa` governs QA conclusions, `testdesk` orchestrates
test runs, `schemathesis` derives property tests from an OpenAPI schema,
`mcp-assert` asserts over MCP handshakes and `mipcode` finds inconsistent
Python files; none derives an editable API contract from the backend's own
route declarations. The repository is a sister product of a commercial WBS
offering and its npm entry tracks the latest release by default, both noted.
`complaint-replay` (`delivery-workflows`, 2 stars, Apache-2.0) starts from a
user's natural-language complaint, reconstructs that user's device, network,
language, timezone, zoom and screen-reader conditions in a real Chromium or
WebKit browser, records each frame as browser evidence, replays the identical
steps on the fix with no model in the loop, requires a guard test that passes
on the fix and fails on the old code, and opens a PR carrying both films, the
evidence and the guard. It ships as a Python 3.13 CLI, GitHub Action and MCP
server with a real-bug benchmark, labelled multilingual complaints and
recorded diffs. `playwright-e2e` repairs an already failing case, `verdict-qa`
ages findings, `mantis` researches vulnerabilities and `testdesk` queues runs;
none begins at the user's own conditions. The fix and ranking stages name the
NVIDIA Nemotron 3 Super model and need model access, and the optional widget
and dashboard are hosted, so the notes record those limits.

Excluded after review: skill and rule dumps and single-source sync tools
(`novnski/skills`, `skillland-io/skills`, `skillland-io/skill-validator`,
`Szmelc-INC/CONVENTIONS.md`, `cardene777/agent-shared`,
`krantikaridev/agent-skills`, `skea999/skea-opencode-harness`,
`bezmoradi/knackpack`, `aliinal0/sole-skill`) overlapping `ruler`,
`ai-rulez`, `acr`, `ctxray`, `skillcrew` and the 2026-11-16 rule on
platform-specific skill libraries; instruction-file and SKILL.md linters
(`dimarch0x/agent-context-doctor`, `pie527645-cloud/agent-lint`,
`mustafakbaser/agentcheckup`, `Will413028/agentfile-lint`,
`SatyamSingh-Git/ctxlock`, `MohitBhatnnagar/coding-agent-config`) overlapping
`woolly`, `agentcheck`, `skillsaw`, `rulebook` and `trace2rules`; MCP and agent
regression harnesses (`Paraspandey-debugs/regrip`,
`stepan4002/plumbcheck`, `srdarkseer/qbq`, `FERBIN12/flakelens`,
`lucashgrifoni/AI-Agent-Security`, `rurik-k9/athanor-at-mcp-listeners-audit`)
overlapping `mcp-assert`, `mcp-spy`, `eval-view`, `verdict-qa` and
`invaris-agentsec`; agent eval and QA engines that need a hosted model
(`yashasviyadav30/qbq` equivalents, `Mcube333/claude-skills-for-qa`,
`ymcbzrgn/engineering-corpus`); a language-port tool whose README is built on
self-reported speedups and sponsor badges and whose purpose is to leave
Python rather than develop it (`erkamyaman/rust-anything`); an already
rejected 0-star unreleased LSP-bridge study (`qompassai/theodolite`, per the
2026-11-24 decision) and a C#-only Roslyn bridge outside the Python and Web
focus (`thomas-fazzari/roslyn-bridge-mcp`); Python skill bundles already
covered (`wdm0006/python-skills` is in the catalog as `python-dev-skills`,
which a search result had re-surfaced as a fresh candidate); thin, empty or
domain-specific MCP servers (`cardinelabs/fs-sandbox-mcp`,
`endformdev/skills`, `SlimHintz/kitchen-inventory-mcp`,
`NetVar1337/ps4debug-mcp`, `Penguncisurga/Geokit`, `scry-mcp/scry-dosbox-x`,
`probnode/probnode-sdk`); multi-agent desktop workspaces and harnesses
(`ZH-NICO/ultraclaude`, `Antoine-Thomas/UH-Universal-Harness`,
`kennethfan/jiaoag`, `qwwiwi/agent-jobs`, `mustafakbaser/agentcheckup`,
`mnmal-ai/synoptic`); browser-automation and design-taste skill packs
(`8bitgfx/drip`, `2yong-k/studio`, `Joymerrevent/video-transcribe`); and
repositories with no SPDX licence or `NOASSERTION`, which the 2026-11-20 rule
excludes. Web results also surfaced `google/skills`, `openai/skills`,
`microsoft/skills`, `cloudflare/skills`, `google-gemini/gemini-skills`,
`huggingface/skills`, `vercel-labs/agent-skills` and
`anthropics/claude-plugins-official`, all platform-specific first-party skill
libraries already represented or outside the Python and Web development
focus, plus `ChromeDevTools/chrome-devtools-mcp` v2.2.0 skills,
`anthropics/skills` mcp-builder and `PrefectHQ/fastmcp`, all already covered
by existing entries (`chrome-devtools`, `anthropic-skills`, `fastmcp`). All
five additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins
are unchanged.

### 2026-11-27 candidate review

Five repositories were added as reference-only entries from `gh api -X GET
search/repositories` queries over recent push dates, topics and keywords
(coding-agent skills and rules, MCP servers, LSP bridges, Python testing and
packaging, debugging, dependency resolution, context token budgets, skill
supply-chain signing, MCP analytics and authorization regression gates),
plus four web searches for November 2026 official agent-tooling releases.
Stars, push timestamps, SPDX licence identifiers, archive flags and default
branches come from `gh api repos/<owner>/<repo>`, refreshed immediately
before the write and again before the commit; the search API's
`stargazers_count` was used only as a discovery signal (this pass again
returned impossible values such as 117,883, 47,584 and 17,273) and every
candidate was re-queried singly. Every GitHub blob URL recorded in `evidence`
was validated against each repository's recursive git tree on its default
branch and re-checked against the `/contents` endpoint with `?ref=main` in
the URL query string: 70 blob links, all present after one transient retry.
All five default branches are `main`. No upstream package, binary,
application, server, language server or MCP server was installed, configured
or run. The review began 2026-11-27 at 23:30 CST and finished after midnight,
so the branch is `feat/catalog-daily-20261128` while `checked_at`,
`reviewed_at` and every document date are 2026-11-27, the date the review
began, following the 2026-11-17/18/19/20/26 precedent.

`mcpspan` (`mcp-ecosystem`, 24 stars, MIT) is the first entry for the MCP
server author's own production telemetry rather than the agent's client-side
view. `mcp-spy` records, replays, mocks and gates one agent's traffic at the
transport; `mcp-doctor` validates and converts client configs; `mcp-assert`
runs wire-level YAML assertions and fuzzing; `mcp-ade` orchestrates language
servers and debug adapters. mcpspan instead measures every tool, resource and
prompt call by client with p50/p95 latency and answer sizes, reports the token
cost of the tool definitions every session reads (including tools shown but
never called), distinguishes handler exceptions from tool-reported errors,
refused arguments and unknown tool names, replays sessions with repeated calls
marked, and produces per-release verdicts and client-version comparisons
controlled on both releases. Eight SDKs share one contract and one conformance
suite, including a Python package that instruments the official SDK and
FastMCP; a proxy covers any server without code changes and `mcpspan-lint`
checks tool definitions before shipping. Its own read-only MCP API answers
questions from the numbers. Docker and a local account are required and
parameter values never leave the server process by design.

`mcp-attest` (`security-tooling`, 10 stars, MIT) is a policy-as-code
authorization conformance harness. `mcp-assert` lints and fuzzes servers over
real transports, `mcp-doctor` validates client configs, `skillspector` scans
third-party packages before installation and `agentcheck` scans committed
instruction files; none tests the decision a running server makes. mcp-attest
connects as each identity in the policy, derives every identity x tool pair
and its arguments from the live schema, sends real calls and compares each
allow/deny against the policy. It covers the OWASP MCP Security Testing
Guide's minimum automated set - the authorization matrix including
cross-user object identifiers (`AT-AUTHZ-001/002`) and token validation -
with 24 live and trace rules and twelve OAuth checks, then writes a
hash-chained, optionally HMAC-signed evidence bundle an auditor verifies
offline. Zero-dependency Python 3.10+ CLI, OTLP trace checks, SARIF, exit
code 1 on a blocking finding and a GitHub Action; no model, API key or
network beyond the server under test. The OAuth half needs Streamable HTTP
and the harness cannot block anything.

`depquiet` (`python-toolchain`, 3 stars, MIT) closes a gap next to the
existing dependency-hygiene entries. `pkgtruth` checks names an agent is
about to install, `pip-audit`, `osv-scanner` and `mustel` report known CVEs,
`deptry` compares declared with imported distributions, `wheelgap` finds
missing wheels and `python-package-template` starts a package green; none
works out why a security patch will not install and proves the change that
makes it install. depquiet starts from the alerts Dependabot reports as
unfixable - a pin of your own, a parent capping the vulnerable one, or a
`requires-python` that still allows an old Python - and tries changes on a
temporary copy with the project's own uv, Poetry or npm resolver, returning
only a diff whose fixes resolve together plus the exact lock command. Two
read-only MCP tools (`triage_alerts`, `plan_fixes`), a CLI and a weekly
GitHub Action; the README documents five merged upstream PRs and states
plainly that one broke something downstream. `pip-audit` is required and a
verified resolution is not a verified runtime.

`honest-tests` (`python-toolchain`, 3 stars, MIT) asks whether the tests an
agent just wrote could ever fail. `snitch` catches weakened, skipped or
deleted tests, `playwright-e2e` repairs a failing browser or pytest case,
`crapkit` gates on complexity times uncovered branches and `verdict-qa`
governs QA finding lifecycles. `audit` flags `no-assertions`,
`tautological-assertion`, `swallowed-assertion`, `asserts-on-mock`, mocking
the unit under test, snapshot-only tests and leftover `.only`/`.skip`;
`mutate` flips operators, booleans, constants and return values on a
temporary copy and prints a mutation score. The Agent Skills-format SKILL.md
teaches one rule - a test is honest only if it fails when the behaviour it
names is broken. JavaScript/TypeScript gets every rule plus mutation
testing; Python pytest and unittest files are parsed by Python's own `ast`
module (3.9+) and get every rule except three, with no Python mutation
testing yet, so the Python path is a static audit rather than a score.
Node 22+ and the project's test runner are needed and the audited code is
never imported.

`research-to-fix` (`delivery-workflows`, 3 stars, MIT) is an evidence-first
debugging Agent Skill. `systematic-debugging` is instruction-only,
`playwright-e2e` diagnoses a failing test from captured page evidence,
`complaint-replay` reproduces a bug report in a real browser and `mcp-ade`
hosts debug adapters; none makes an agent research prior fixes and viable
approaches across GitHub, arXiv, Crossref, Hugging Face, Semantic Scholar,
OpenAlex, DBLP and original papers, then map that evidence onto local code
before proposing a repair. A multi-round research ledger keeps distinct-query
budgets and coverage gaps; the distinguishing layer is frozen evidence - an
independently pinned manifest, a semantic audit that rejected 13/13 named
evidence contradictions where unpinned hash-only verification rejected 0/13
after resealing, and a trusted-local unittest recorder that freezes
before/after code and failure IDs and binds claims to sealed snapshots and a
plan digest. The 42 actual Python test subprocesses, 174 method-level
outcomes and retrieval-transfer benchmarks are upstream self-reports from
constructed diagnostic cases and fixed-outcome simulations, stated as such
in the README; no mandatory third-party package, hosted search service or
embedding model, and no automatic execution of untrusted code.

Rejected candidates fell into the usual groups. First-party skill catalogues
that WebSearch re-surfaced are already represented or outside the Python and
Web focus (`openai/skills`, whose GitHub SPDX is `NOASSERTION` and last push
2026-10-28, `K-Dense-AI/scientific-agent-skills`, `remotion-dev/skills`,
`anthropics/skills`, `wshobson/agents`, `vercel-labs/agent-skills`); a legal
research MCP (`ykarapazar/fontes`), an SAP GUI driver (`DidroAI/sap-ui-mcp`),
a PCB quoting skill (`pcb-dog/skills`), a scoped filesystem server
(`NTLx/ServerFS_MCP`) and several video, game, resume and design-taste packs
are domain-specific rather than coding-toolkit material. Duplicative lanes
covered by existing entries: context token-budget and stale-reference linters
(`Naeha-S/ctxcap`, `SatyamSingh-Git/ctxlock`, `ChloeVPin/trim`) next to
`context-inspector`, `ctxray`, `woolly` and `codex-config-doctor`; skill
pre-install scanners (`FrancoisChastel/skill-scanner`,
`spellwarden-ai/agent-plugin`, `aegisgatesecurity/aegisgate-scanner`) next to
`skillspector`, `skillsaw` and `agentcheck`; session replay and trace
harnesses (`Siddhant-K-code/agent-trace`, `agent-trace-replay` variants)
next to `trajectory-ir`, `sessionflow` and `eval-view`; MCP mock and
simulation harnesses (`skillberry-ai/simulation-harness`) next to `mcp-spy`;
another JS/TS mutation tester (`azat-io/mootant`, early development) next to
the newly admitted `honest-tests`; a skill package format with declared
permissions and conformance tests (`dengzy1998/skillfoundry`, created the
day of the review with 0 stars) next to `signet` and `skillsaw`. Two
0-star unreleased LSP-bridge studies (`qompassai/theodolite`,
`AbysmalBiscuit/mcpls`) and a C#-only Roslyn bridge
(`thomas-fazzari/roslyn-bridge-mcp`) follow the 2026-11-24/26 decisions.
A code-visualization MCP surfaced by WebSearch (`svailla4/glimpse`) has no
SPDX licence, and multi-agent desktop workbenches (`flyhero/antumi`,
`ClickHouse/loom`, `komla-dev/komla`, `WispAgents/wisp`, `pqant/claude-continuity`)
are outside the catalog's toolkit scope. Repositories with no SPDX licence
or `NOASSERTION` were excluded under the 2026-11-20 rule, as were the
language-porting `*-anything` projects with self-reported speed claims.

All five additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins
are unchanged. No upstream package, binary, application, server, language
server or MCP server was installed, configured or run, so `docs/LSP.md` is
untouched and no MCP smoke result is recorded for this date.
### 2026-11-28 candidate review

Five repositories were added as reference-only entries from four batches of
`gh api -X GET search/repositories` queries (43 targeted queries over recent
push dates, topics and keywords: Python debugging and test selection, MCP
servers, LSP bridges, rule-pack quality, skill signing, MCP regression gates,
pytest plugins, web-framework skills and first-party agent tooling) plus four
web searches for November 2026 official agent-tooling releases. Stars, push
timestamps, SPDX licence identifiers, archive flags and default branches
come from `gh api repos/<owner>/<repo>`, refreshed immediately before the
write and again before the commit; the search API's `stargazers_count` was
used only as a discovery signal (this pass again returned impossible values
such as 14,163, 11,046, 8,892 and 4,628) and every candidate was re-queried
singly. Every GitHub blob URL recorded in `evidence` was checked against the
repository's recursive git tree and the `/contents` endpoint with `?ref=main`
in the URL query string: 64 of 64 present. All five default branches are
`main`, and `pushed_at` was cross-checked against the default branch's latest
commit via `/branches` and `/commits`; none of the five push timestamps comes
only from a side or automation branch.

`failcast` (AL3XPI/failcast, `python-toolchain`, 0 stars, MIT) predicts which
pytest tests a working-tree diff will break. A tree-sitter Python import
graph cached in SQLite, git co-change and failure history feed a cold-start
heuristic and, after 100 runs and 25 failures, a local 150-tree GBDT with
Platt calibration; candidates are packed by calibrated probability over
duration with an exploration slice, and an `rmcp` stdio server exposes
`select_tests`, `run_fast_tests` and `explain_selection`. `crapkit` scores
complexity times uncovered risk, `codecov-rust-mcp` reports patch coverage,
`honest-tests` finds tests that cannot fail, `qikly` plants faults and
`playwright-e2e` diagnoses an existing failure; none performs predictive
test selection before the suite runs. The 80-PR PyGithub benchmark is an
upstream self-report from CI JUnit XML.

`briefcheck` (yulongwu-x/BriefCheck, `delivery-workflows`, 20 stars, MIT)
verifies that every `path:line`, range, column and GitHub `#L` citation in a
free-form AI PR review exists in the visible diff hunks on the new or `base`
old side, flags deleted lines cited as new, out-of-hunk lines, unknown files
and test logs whose commit SHA does not match the diff, and audits
acceptance criteria with canonical judgments and CI exit gates. A
zero-dependency Python CLI, four-tool stdio MCP server, Agent Skill and
GitHub Action ship together. `code-review-gate` probes a review's reasoning,
`open-code-review` and `code-review-and-quality` produce reviews, `snitch`
detects weakened tests and `verdict-qa` governs QA findings; none verifies
the references themselves.

`vibe-breakpoint` (globalmpc/vibe-breakpoint, `framework-best-practices`,
60 stars, MIT) load-tests an isolated copy of a web app to find its
concurrency ceiling and which queries slow as data grows. A temporary copy
drops every `.env` value and a named secret denylist, keeps only environment
variable names, and runs the app, a `postgres:16` with a tmpfs data dir, a
mock and `grafana/k6` on an internal Docker network with CPU and memory
profiles; six stages ramp from 10 to 400 users, and `pg_stat_statements`
plus `EXPLAIN` back the N+1, missing-index and full-table-read flags. The
SKILL.md forbids inventing numbers, requires consent for image pulls and a
10-15 minute run, and its no-Docker path must state `Nothing was measured`.
`backendskills` from the same publisher is instruction guidance,
`schemathesis` derives schema property tests and `ajiro-api` scans routes
into YAML contracts; none measures capacity. v0.1 fixtures cover
Express/Postgres and Next/Drizzle.

`lean-verify` (hirosassa/lean-verify, `engineering-skills`, 52 stars, MIT)
uses the Lean 4 theorem prover as a skill for small functions and single
rewrite rules: look for a counterexample first with `bv_decide`, `plausible`
or `#eval`, then prove the property with `bv_decide`, `omega`,
`decide +kernel`, `simp` or induction, translate any counterexample back
into a reproducing test and report a proof only as equivalence *in the
model*. The SKILL.md documents `BitVec` wrapping, shift-width, signed
division and floating-point modelling pitfalls and the cost of Mathlib and
SAT solving. `systematic-debugging` and `verification-before-completion` are
instruction-only, `hypothesis` generates runtime examples and `heki` and
`pyscn` statically analyse Python; none answers a universal property. The
skill is language-agnostic with Rust, C, Go and TypeScript examples rather
than Python ones, so Python/Web code must be modelled by the agent.

`toolwatch` (techdevfun/toolwatch, `security-tooling`, 0 stars, MIT)
snapshots the local dev-tool trust surface - VS Code and Cursor extensions,
Claude Code plugins and hook commands, Postman plugin directories, MCP
servers and remote endpoint hosts, shell startup files and opt-in git hooks -
into one JSON file with a SHA-256 fingerprint, then diffs additions and
changes with exit code 1 for a committed CI baseline while removals stay
informational unless `--strict`. The documented motivation is Postman
12.33.4 silently installing Claude Code and Codex plugins, a SessionStart
hook and a remote MCP endpoint. The README states the honest limits:
detection, not protection; no sandboxing, blocking or maliciousness verdict;
point-in-time single-machine snapshots; config surface only; Linux/macOS
paths in v0.1.0. `mcp-doctor` validates configs, `ctxray` and
`context-inspector` audit a session's loadout, `agentcheck` scans
instruction files and `mcp-attest` proves authorization decisions; none
answers what a third-party tool update changed. No published npm package yet.

Rejected candidates fell into the usual groups. WebSearch re-surfaced only
already-catalogued or out-of-scope first-party and aggregator material
(`blackwell-systems/agent-lsp`, `github/github-mcp-server`,
`anthropics/skills`, `wshobson/agents`, `martinholovsky/SOTA-skills`,
`sickn33/agentic-awesome-skills`, `saizul/python-dev-skills`,
`vercel-labs/ui`); a debugpy MCP server (`superyu99/debugger-mcp`) has no
SPDX licence and stopped on 2026-11-08, and a tiny pdb/debugpy skill
(`Verstige/python-node-debugging`, 7 KB, 0 stars) is too thin to fill the
long-standing dedicated-Python-debugger gap. Context-loading provenance
(`grandamenium/context-audit`) is covered by `ctxray`, `context-inspector`
and `codex-config-doctor`; a signed skill registry and installer
(`LIXIAO199115/skillrig`, 0 stars, self-described as the world's largest)
overlaps `signet` and `skillcrew`; an append-only agent trace format
(`MaxonT/TRACES.md`) overlaps `trajectory-ir` and `sessionflow`; an AI-output
evaluation gate (`kalmardani/evalgate`) overlaps `eval-view` and
`verdict-qa`; another pytest change-impact selector (`Ar9av/testscope`) is
the same lane as the admitted `failcast`; MCP tool-contract snapshots
(`hussain-alsaibai/tiny-mcp-contract`, `celaldrg/mcpdiff`) and MCP config
scanners (`hasheramin5-cyber/MCPWatch`, `ai-martin-lau/haloguard`) follow the
2026-11-16/22/27 decisions next to `mcp-assert`, `mcp-attest` and
`mcpspan`; `rmax-ai/mcp-sdk-bench` has unfinished milestones and needs a
model API key. Platform-specific or out-of-scope items include
`shanselman/sandbox-mcp` (Windows Sandbox GUI testing),
`yurirocha15/mcp-lldb` (LLDB C++ debugging), `abuild-project/ada-mcp-server`
(Ada), `aklkbqx/serena-go` and `ryanwclark1/serena-shared` (Serena ports),
`openlint/mcp` (OpenAPI lint tied to its platform),
`globalmpc/vibe-preflight` and `vibe-bill` (security and cost preflight
skills already covered), `sandbox-mcp`-style browser and phone agents, and
several video, Blender, design-taste and 3D skill packs. The unreleased
0-star LSP bridges (`qompassai/theodolite`, `AbysmalBiscuit/mcpls`), the
C#-only `thomas-fazzari/roslyn-bridge-mcp`, previously rejected guardrails
(`mde-pach/claude-forge`, `myoo-ai/cli`, `icp4u/xodb`), and repositories
with no SPDX licence or `NOASSERTION` (`shinyobjectz/raea`,
`lexifina/global-law`, and others) were excluded under the existing rules.

All five additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins
are unchanged. No upstream package, binary, application, server, language
server or MCP server was installed, configured or run, so `docs/LSP.md` is
untouched and no MCP smoke result is recorded for this date. The review did
not cross midnight CST: the branch is `feat/catalog-daily-20261128`, and
`checked_at`, `reviewed_at` and every document date are 2026-11-28. That
branch name repeats the 2026-11-27 cross-midnight review's branch, which was
already deleted after its merge, so reuse is safe (the 2026-11-21 precedent).

### 2026-11-29 candidate review

Five repositories were added as reference-only entries from several batches of
`gh api -X GET search/repositories` queries over recent push dates, topics and
keywords (MCP servers and DAP debuggers, LSP bridges, Python
pytest/packaging/type-checking/coverage tooling, coding-agent skills and rule
packs, official Agent Skills corpora, MCP gates and observability, skill
provenance and supply chain, FastAPI/Django/SQLAlchemy and migration skills,
security scanning, semantic code indexes and context-budget or lossless
harnesses) plus web searches for November 2026 official agent-tooling
releases. The web channel mostly returned already catalogued corpora
(`anthropics/skills`, `wdm0006/python-skills`) or broad multi-framework skill
dumps, so it contributed no addition. As in previous passes, `gh search repos`
parsed `created:` and `pushed:` qualifiers unreliably and the plain `gh api`
search endpoint was used; several long multi-word queries returned nothing and
were replaced with shorter keyword, topic, star and pushed-date combinations.

Stars, push timestamps, SPDX licence identifiers, archive flags, creation
dates and default branches come from `gh api repos/<owner>/<repo>` for each
admitted repository, refreshed immediately before the write and again before
the commit; the search API's `stargazers_count` was used only as a discovery
signal and every candidate was re-queried singly. Every GitHub blob URL
recorded in `evidence` was validated against the repository's recursive git
tree on its default branch and re-checked against the `/contents` endpoint
with an explicit `?ref=` in the URL query string: 77 blob links, all present
(15 sharpit, 19 debuganything, 14 nestjs-skills, 15 reliability-skills, 14
uncut). Four default branches are `main`; `nestjs/agent-skills` uses `master`,
so its evidence links use `master`. Two transient TLS handshake timeouts were
retried, and one repository whose `pushed_at` moved during the review was
re-queried with its `main` head commit checked to explain the difference.

`sharpit` (`python-toolchain`, 5 stars, Apache-2.0) fills the
runtime-observation gap next to `devlogs` (runtime logs over MCP), `ajiro-api`
(per-endpoint YAML regression tests), `schemathesis` (schema-derived property
tests) and `honest-tests`/`qikly` (test-quality audits). One
`sharpit.install(app)` call mounts `/sharpit` and `/sharpit/api`; the README
documents a dev-signal activation requirement, loopback-only access,
cross-site refusal, secret masking and a bearer token for non-localhost peers.
`src/sharpit/engine/mcp.py` implements a read-only POST-only Streamable-HTTP
subset with bounded buffers, and the agent connection reference lists
availability-driven tools (`get_overview`, `get_request_profile`,
`get_sql_traces`, `get_exceptions`, `get_http_routes`, `get_runtime_insights`)
plus a retention-eviction warning. `docs/pytest-safety-gate.md` specifies
fail-closed behaviour on unknown or incomplete capture, PARTIAL advisors,
baselines, `--sharpit-report-only` and preservation of pytest's exit status.
Read: API metadata, README, LICENSE, pyproject.toml, CHANGELOG.md,
CONTRIBUTING.md, AGENTS.md, action.yml, three advisor/gate documents, the MCP
engine, its golden test, the MCP reference and CI.

`debuganything` (`mcp-ecosystem`, 14 stars, MIT) is the black-box layer before
a step-through debugger. `mcp-ade` already records nine debug adapters and 52
language servers behind one MCP server, and the two well-starred DAP debuggers
found in this pass (`debugmcp/mcp-debugger`, `microsoft/DebugMCP`) were
therefore excluded as duplicate scenarios; Debug Anything's own README
recommends `mcp-debugger` in `suggested_next` once a frame is localized.
`docs/mcp-contracts.md` and `src/contracts.ts` enforce that a `Finding`
without `evidence_ids` is rejected and that inferred confidence must be
stated; targets are abstract (`pid`, `container`, `pod`, `command`) and
adapters wrap strace, py-spy, perf, lsof, tcpdump and Node's inspector.
`docs/safety.md` documents read-only by default, consent-gated
`capture_traffic`, the Node SIGUSR1 inspector side effect, hard caps and brief
ptrace pauses; `docs/workflows.md` describes `init` committing `.mcp.json` and
an AGENTS.md rule for team-wide adoption. Read: API metadata, README, LICENSE,
SECURITY.md, DISCLAIMER.md, CHANGELOG.md, CONTRIBUTING.md, package.json,
server.json, five contract/workflow/safety/CLI documents, four TypeScript
sources, the SKILL.md and CI.

`nestjs-skills` (`framework-best-practices`, 170 stars, MIT) is a first-party
framework publisher's Agent Skills corpus, deliberately narrow rather than
another large multi-topic skill dump. It joins `fastapi-patterns`,
`django-patterns`, `springboot-patterns` and `nextjs-turbopack` on the Web
side, but is maintained against released NestJS 12 packages: the `nestjs`
skill requires checking `npm ls @nestjs/core`, indexing
`https://docs.nestjs.com/llms.txt` and fetching one chapter's `.md` instead of
remembered older paths; the validation recipe separates
`StandardSchemaValidationPipe` (Standard Schema/Zod) from `ValidationPipe`
(class-validator). `npx @nestjs/skills add` installs into `.agents/skills/`,
`.claude/skills/` or `.cursor/skills/` with a `.nestjs-skills` marker, and
`scripts/validate.js` checks frontmatter, links and that five manifest
versions agree. Its default branch is `master`. Read: API metadata, README,
LICENSE, package.json, the CLI, the release validator and its test, five
SKILL.md files, a validation recipe, the marketplace manifest and CI.

`reliability-skills` (`skill-ecosystem`, 67 stars, Apache-2.0) is the
generating counterpart of the recorded auditing tools (`skillspector`,
`skillevaluator`, `skillsaw`, `signet`, `acumen`) and differs from the fixed
corpora (`anthropic-skills`, `vercel-agent-skills`, `awesome-copilot`,
`library-skills`): Forge reads dependency manifests, detects the agent SDKs in
use and emits a repository-specific pre-coding SKILL.md from Trustabl's
detection rules, making no model call and needing no API key.
`server/forge.js` runs `trustabl forge` with a 120 s timeout and 16 MiB cap
and returns a `RunResult` for every outcome; the plugin SKILL.md pins the
analyzer version and verifies `checksums.txt` before caching it under
`~/.trustabl/cli/`. The checked-in `server.json` is still a registry
placeholder (`0.0.0` and an all-zero `fileSha256`), recorded as a caveat
rather than an install recipe. Read: API metadata, README, LICENSE,
SECURITY.md, the generator SKILL.md, the `/forge` command, four server
sources, two scripts, three manifests and CI.

`uncut` (`delivery-workflows`, 102 stars, MIT) answers the context boundary
from the opposite side of `headroom` (compression), `ctxray` and
`context-inspector` (budgeting), `trajectory-ir` and `sessionflow`
(recording), `kikimimi` (cost) and `prefix-cache-audit` (cache hits). It has
no compaction, TUI, telemetry, plugins, background agents or automatic
retries; one OpenAI-compatible loop sends the full conversation each call,
never truncates file content or combined command output, and exits 3 with zero
partial stdout when the provider cuts a response. `bench/proof.py` checks six
deterministic transport scenarios against the real binary (a 442,400-byte
file, 213,018 bytes of output, an exact replacement, truncation, step limit
and invalid UTF-8); `BENCHMARKS.md` publishes raw startup/footprint JSON and
explicitly refuses to present these as model-quality or coding-speed results.
Read: API metadata, README, LICENSE, CHANGELOG.md, CONTRIBUTING.md,
BENCHMARKS.md, the CLI entry point, four harness sources, the bench README,
the proof driver and its recorded result, and CI.

Excluded under the existing rules: `AraneaDev/Nemesis-MCP` (README declares it
retired on 2026-11-28 and the repository archived, with work moved to
`AraneaDev/knossos`, which is itself too new and thin); `AbysmalBiscuit/mcpls`
(badges, CI and docs.rs point at `bug-ops/mcpls`, already catalogued as
`mcpls`, so it is a hidden duplicate); `ScottAlbertine/JuneBug` and other
repositories with no SPDX licence or `NOASSERTION`; `debugmcp/mcp-debugger`
and `microsoft/DebugMCP` (a second general multi-language DAP step debugger
duplicates `mcp-ade`); `Shark00O/safe-migrate` (one initial commit and a
migration-skill scenario covered by `database-migrations` and
`backendskills`); `martincjespersen/pytestmut` (single-star, stale
mutation-testing candidate); broad first-party vendor skill packs for one
product or database (`mongodb/agent-skills`, `ClickHouse/agent-skills`,
`elastic/agent-skills`, `webflow/webflow-skills`, `TanStack/cli`) as
product-specific documentation bundles outside the Python/Web toolchain lane;
large multi-topic skill dumps under the existing large-collection rule; and
platform-specific, out-of-scope or already-covered MCP servers (`nestjs/mcp`,
`camiloazula/coco-mcp`, `pktq/lasik`, `trustabl/agent-dashboard`,
`amralhorimy/fastapi-pro-skills`).

All five additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins are
unchanged. No upstream package, binary, application, server, language server
or MCP server was installed, configured or run, so `docs/LSP.md` is untouched
and no MCP smoke result is recorded for this date. The review began 2026-11-29
at 23:31 CST and the write and merge completed just after midnight; following
the 2026-11-27 precedent the branch is `feat/catalog-daily-20261130` while
`checked_at`, `reviewed_at` and every document date are 2026-11-29, the date
the review began.

### 2026-11-30 candidate review

Five repositories were added as reference-only entries from four batches of
`gh api -X GET search/repositories` queries over recent push dates, topics and
keywords (coding-agent skills and rule packs, MCP servers and gateways,
dedicated Python debuggers and DAP adapters, LSP bridges, Python
pytest/packaging/type-checking/coverage/version-migration tooling, SEP-2640
Skills over MCP, MCP Events and contract diffing, skill provenance and supply
chain, agent cost attribution and official Agent Skills corpora) plus three web
searches for November 2026 official agent-tooling releases. As in previous
passes, `gh search repos` parsed `created:` and `pushed:` qualifiers
unreliably and the plain `gh api` search endpoint was used; `in:name,description`
with `created:` and `pushed:` qualifiers gave the best yield, while long
multi-word queries returned little. The web channel surfaced the SEP-2640
Skills extension (merged into GitHub MCP Server 2.2.0 on 2026-11-16) and the
MCP Events specification, which anchored two of the five additions, but its
first-party leads were mostly already catalogued (`anthropics/skills`,
`tiangolo/library-skills`, `GoogleChrome/modern-web-guidance`,
`google-labs-code/stitch-skills`) or unverifiable: the Microsoft Agent
Framework builder skills blog post names `microsoft/agent-framework`, which
returns 404 from the repository API, so no entry was created from it.

Stars, push timestamps, SPDX licence identifiers, archive flags, creation
dates, default branches and head commits come from `gh api
repos/<owner>/<repo>` and `repos/<owner>/<repo>/commits/<branch>` for each
admitted repository, refreshed before the write and again before the commit.
The search API's `stargazers_count` was used only as a discovery signal: this
pass it produced 11,949, 5,061, 4,022, 2,714, 2,006 and 1,497 star values for
repositories that were either unrelated to the remit, trivially small, or
already covered, and every admitted candidate was re-queried singly. Every
GitHub blob URL recorded in `evidence` was validated against the repository's
recursive git tree on its default branch and re-checked against the
`/contents` endpoint with an explicit `?ref=main` in the URL query string:
77 blob links, all present (18 wakeshift, 16 skillcourier, 8 upgrade-radar,
17 cache-maxxing, 18 tsgo-bridge). All five default branches are `main`.
Three transient outlier values and one 0-star, single-day-old candidate were
re-checked; no retry was needed for the `/contents` sweep.

`wakeshift` (`mcp-ecosystem`, 6 stars, Apache-2.0) fills the server-initiated
direction that no existing MCP entry occupies. `mcp-attest` checks
authorization, `mcpspan` analyzes production traffic, `mcp-spy` records and
replays calls, `mcp-assert` and `mcp-doctor` validate contracts and configs,
and `symbolhop`, `prod-code`, `nreki`, `techne` and `mcp-ade` all expose
language-server capabilities on request. Wakeshift implements MCP Events
(SEP-3415): an app declares an event with `defineEvent`, subscribes inside an
MCP tool and emits from its backend, and the server delivers each occurrence
by webhook, poll, `events/stream` or through a bridge for Claude Code, Codex,
Cursor, GitHub Copilot CLI, opencode, pi and Antigravity CLI, which cannot
subscribe natively yet. `docs/mcp-events.md`, `docs/harnesses.md`,
`docs/self-hosting.md` and `docs/codebase.md` document the contract, the
bridges and self-hosting; `internal/appapi/emit.go` and
`internal/agenthooks/deliver.go` are the emit and delivery paths. Read: API
metadata, README, LICENSE, NOTICE, CONTRIBUTING.md, SECURITY.md, AGENTS.md,
four design/hosting documents, three Go sources, two CLI entry points, the
Makefile, the Dockerfile and CI.

`skillcourier` (`skill-ecosystem`, 0 stars, MIT) consumes the new server-side
Skills over MCP channel. `signet` signs skill supply chains at publish time,
`skillcrew` is a team-level Git registry, `library-skills` installs
version-matched skills from installed Python packages, and
`reliability-skills` forges a SKILL.md from dependency manifests. SEP-2640
went Final on 2026-09-13 and Hugging Face, Cloudflare, Salesforce, n8n,
Glean, Outline and Ansible now serve skills over MCP, while Claude Code,
Codex, Cursor and VS Code do not consume them yet. `ls` lists a server's
manifest with file counts and script warnings; `add` verifies every file's
digest and byte size before writing, labels each skill with its origin and
pins the approval in a lockfile revoked on any single-byte change.
`src/skillcourier/spec.py` enforces the host-side safety rules, `mcp.py`
speaks the extension, `oauth.py` handles protected servers and `store.py`
holds the lockfile. Read: API metadata, README, LICENSE, CHANGELOG.md,
pyproject.toml, seven implementation modules including spec, MCP, OAuth and
store, four test modules, CI and an example SKILL.md.

`upgrade-radar` (`python-toolchain`, 0 stars, MIT) closes the last mile of a
dependency bump. `python-upgrade-runner` phases a Python interpreter version
bump with 161 standard-library removal rules, `depquiet` verifies why
Dependabot cannot upgrade, `wheelgap` inspects packaging metadata,
`stalemap` diffs dependency APIs against a model's training cutoff and
`pkgtruth` checks for hallucinated package names. upgrade-radar reads two
wheels, sdists or source trees with the standard-library `ast` module,
imports and runs nothing, and maps each removed module, changed signature and
keyword-only change onto the repository's own call sites, distinguishing a
keyword that still binds from a positional argument that now lands in
another parameter and flagging `*args`/`**kwargs` for manual review. It ships
as `SKILL.md` for four agents or as a plain CLI; `tests/test_upgrade_radar.py`
asserts every line of the README's worked example using `packaging` 21.x to
22.0. Read: API metadata, README, LICENSE, SKILL.md, the analyzer, its test,
the report-format reference, the demo app and .gitignore.

`cache-maxxing` (`delivery-workflows`, 98 stars, MIT) is the pre-send,
in-loop cost surface. `prefix-cache-audit` attributes cache misses and prices
counterfactual replays after the fact, `kikimimi` measures the context tax,
`context-inspector` splits a runtime context window into six token-budget
classes, and `uncut` removes compaction from the harness altogether. This
Claude Code plugin puts a bar above the chat box with the warm-cache
countdown and the next message's cost as dollars from a bundled `prices.json`
or as a quota multiplier, and `/cmaxx-handoff` summarizes a long conversation
into a fresh chat. `hooks/logic.ts` computes the state from numbers Claude
Code already tracks, with no network calls. Read: API metadata, README,
LICENSE, CHANGELOG.md, CONTRIBUTING.md, SECURITY.md, prices.json, five hook
sources, three tests, the price-table script, the plugin manifest and CI.

`tsgo-bridge` (`mcp-ecosystem`, 0 stars, MIT) is the first real LSP bridge
added in this lane after fourteen passes without a qualifying one. The
existing bridges are server-agnostic: `serena` and `lsp-mcp-server` are
installable recipes, `agent-lsp`, `mcpls` and `lspyx` are reference-only, and
`symbolhop`, `prod-code`, `nreki` and `techne` expose bounded LSP navigation
over MCP. tsgo-bridge targets one next-generation language server and is
simultaneously a Claude Code LSP plugin and a Codex MCP server plus skill from
a single `setup` command: five tools (`ts_diagnostics`, `ts_definition`,
`ts_references`, `ts_hover`, `ts_symbols`), type errors after each edit, and
navigation by meaning. `docs/tsgo-lsp-plugin-design.md` and
`docs/tsgo-bridge-design.md` document the two paths, `src/lsp-proxy.mjs` and
`src/mcp-server.mjs` implement them, `src/tsgo-manager.mjs` stops tsgo after
ten idle minutes, and `src/workspace.mjs` closes files of untouched
worktrees. The README labels its memory and latency numbers as one-machine
Windows observations and uses a private TypeScript 7 copy so project builds
are untouched. Following the `nreki`/`techne`/`prod-code` precedent this is
`mcp-ecosystem` rather than `lsp-bridge`, keeping the 18 `kind: lsp` entries
accurate. Read: API metadata, README (English and Traditional Chinese),
LICENSE, two design documents, the handoff and code-review notes, five core
sources, the CLI entry point, the Codex skill, three test modules and CI.

Excluded in this pass: the whole SEP-2640 importer/linter family beyond the
one selected entry (`LeeGyeongPil/mcp-skillpin`, `seedfunded/sep2640`,
`mehul82099/skills-dir-mcp`, `stevenke1981/fastmcp-skills-example`,
`curtismu7/mcp-skills-LAB`, `exowatt-oss/phi-hub`) as the same lane; MCP
contract-diff and registry-drift tools (`sonoflin/agentcaliper-action`,
`linmoxi33/mcp-contract-diff`, `maomao-1937/mcp-tool-surface-diff`,
`jlov7/tool-contract-drift`, `shahvatsalofficial/protocolsutra`) under the
2026-11-22 rule against `mcp-assert`/`mcp-attest`; AGENTS.md/CLAUDE.md
scaffolds and linters (`shifulegend/claude-ready`,
`shadow-lo/agent-md-audit`, `gostak-dd/second-look-code-review`) under the
saturated rule-file lane against `rulebook`/`woolly`/`codex-config-doctor`;
generic security scanners and skill dumps (`erkamyaman/safe-anything`,
`saizul/python-dev-skills`, `jyjyxt/awesome-agent-extensions`) under the
existing saturation rules; token-budget dashboards and cost-attribution tools
(`My16210/agentcost`, `defrox/agentic-finops-otel-gateway`,
`viewtools-app/symapper`, `timchosen/token-diet`) against
`prefix-cache-audit`/`kikimimi`/`context-inspector`/`codebase-map`; and
already-covered or out-of-scope LSP bridges (`bug-ops/mcpls`,
`ProfessioneIT/lsp-mcp-server`, `blackwell-systems/agent-lsp`,
`crepererum-oss/common-sense-coder`, `tyroneross/RossLabs-LSP`,
`qompassai/theodolite`, `AbysmalBiscuit/mcpls`, `sglwsjxh/lsp2mcp`).
Dedicated Python debuggers remain a gap: `ScottAlbertine/JuneBug`,
`Algiras/debugium` and `spkc83/pycode-mcp-server` either have no SPDX
licence or last pushes in March and August 2026, and `smadi0x86/mdb-mcp`
targets native GDB/LLDB rather than Python. Official first-party candidates
were not admitted this pass for the reasons above. Repositories with no
licence, `NOASSERTION`, empty or 300 MB-plus trees (`backbencher-hq/backbencher-brain`),
or self-reported unpublished research status were also skipped.

All five additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins are
unchanged. No upstream package, binary, application, server, language server
or MCP server was installed, configured or run, so `docs/LSP.md` is untouched
and no MCP smoke result is recorded for this date. The review did not cross
midnight CST: the branch is `feat/catalog-daily-20261130` and `checked_at`,
`reviewed_at` and every document date are 2026-11-30; the branch name repeats
the 2026-11-29 cross-midnight review's branch, already deleted after its
merge.

### 2026-12-01 candidate review

Searched the web and the GitHub search API for activity in the two weeks to
2026-12-01. WebSearch found the MCP second-anniversary release of 2026-11-24
("Skills over MCP" public beta, Tasks and Elicitation GA, Tool Search and Code
Mode, documented by The New Stack, VentureBeat and daily.dev) and AWS's 1
December re:Invent "Agent Toolkit for AWS" announcement. Those led to four
batches of `gh api -X GET search/repositories` queries for `skills over MCP`,
`MCP tasks elicitation`, `code mode`, `tool search`, Python debuggers, LSP
bridges, rule quality, supply chain and first-party `org:aws` repositories.
The catalog had zero entries for Code Mode, Tool Search or the Tasks/Elicitation
reference-implementation lane, so this pass fills that gap. Search API
`stargazers_count` was again used only for discovery; every admitted candidate
was re-queried singly with `gh api repos/<owner>/<repo>` for stars, `pushed_at`,
SPDX licence, creation date and default branch, once before the write and once
before the commit.

Admitted (all reference-only, `install: null`):

- `apify/mcpc` — 1,124 stars, Apache-2.0, created 2025-12-09, last pushed
  2026-12-01T10:41:21Z, `main`, 286 blobs. A universal MCP CLI client from
  Apify that maps tools, resources, prompts, completions, tasks and skills to
  shell commands so one `Bash()` call reaches the whole protocol. 15 evidence
  blobs: README, LICENSE, AGENTS.md, CHANGELOG, CONTRIBUTING, `skills/mcpc/SKILL.md`,
  four `src/cli/commands` modules, `src/bridge/proxy-server.ts`, two docs, the
  conformance workflow and package.json. Category `build-mcp`.
- `yeeyon/toolscript-mcp` — 3 stars, MIT, created 2026-11-12, last pushed
  2026-12-01T15:20:44Z, `main`, 354 blobs. The catalog's first Code Mode entry:
  `search_tools` and `run_code`, one sandboxed JavaScript program, ordered
  allow/deny/ask policy, an explicit protocol rollback and hint notes served as
  MCP Skills. 17 evidence blobs including `docs/protocol.md`, `docs/skills.md`,
  `docs/sandbox.md`, an SDK-v2 ADR, three `src/core` modules, `bench/CODEX.md`
  and the test workflow. Category `mcp-ecosystem`.
- `akmalkhaniub/mcp-studio-tasks` — 0 stars, MIT, created 2026-11-19, last
  pushed 2026-11-20T16:21:58Z, `main`, 27 blobs. A Python 3.11 reference
  workbench for the 2026-07-28 stateless spec with durable Tasks v2, form and
  URL elicitation, HMAC opaque state, six content types and seven test modules.
  17 evidence blobs: README, LICENSE, SPECIFICATION, pyproject, two docs, six
  `src/mcp_studio_tasks` modules, three tests and CI. Category `build-mcp`.
- `Breaktroughf1/lockward` — 7 stars, Apache-2.0, created 2026-11-23, last
  pushed 2026-11-30T11:48:46Z, `main`, 263 blobs. One lockfile plus policy
  pinning skills, MCP servers, hooks, rules and settings for six agents, with
  offline `verify`/`approve` change control and no LLM in the decision path.
  18 evidence blobs including `docs/WHAT_IT_CATCHES.md`, `docs/THREAT_MODEL.md`,
  two ADRs, two Go internals and CI. Category `security-tooling`.
- `aws/agent-toolkit-for-aws` — 3,689 stars, Apache-2.0, GA, created
  2026-04-23, last pushed 2026-12-01T15:41:59Z, `main`, 5,175 blobs. AWS's own
  MCP servers, 232 `SKILL.md` files and seven plugins across Claude Code,
  Codex, Cursor and Devin marketplaces; `aws-core` covers CDK/CloudFormation,
  serverless Python (a `powertools-handler.py` asset), databases, observability
  and the boto3/JS SDKs. 15 evidence blobs: README, LICENSE, CONTRIBUTING,
  SUPPORT, three marketplace manifests, two `aws-core` plugin files plus a
  serverless skill, two plugin READMEs, an agent-build skill and the
  skill-frontmatter workflow. Category `framework-best-practices`, following
  the `modern-web-guidance` first-party precedent.

Rejected after the same checks. Code Mode gateway clones (`Soflutionltd/McpHub`,
`Aliothmoon/mcplex`, `exo273/any-mcp-codemode`, `yolonir/pi-codemcp`,
`monaccode/astromesh-codemode`, `jrep41/mcp-code-mode`, `OttoOps/t3-codemode`,
`New1Direction/dogu`, `zekariasasaminew/copilot-codemode`, `wotjr1649/local-codemode`,
`chemscobra/godot-code-mode`) are the same lane as toolscript-mcp, so only one
was admitted. Skills-over-MCP publishers and demos (`stevenke1981/skills-over-mcp`,
`stevenke1981/skills-over-mcp-ts-server`, `pessini/skills-mcp`,
`Mahgal/mcp-skill-pack`, `bestagentkits/agentkit-mcp`, `jr2804/sdo-skills-mcp`,
`nat-build-with-oracle/static-skills-mcp`, `tayier-ai/snorbik-tool-search-codemode-mcp`,
`az9713/skills-over-mcp-demo`, `inematds/mcp2-na-pratica`,
`hopperlabs-ai-opensource/hopper-mcp-skills-demo`) are thin 6-93 KB examples of
the `skillcourier` lane, and several have no SPDX licence. A Tasks/elicitation
benchmark (`yeyo11/mcp-code-mode-bench`) is measurement only, not a toolkit.
Skill/rule dumps and scanners (`GDriem/clean-code-ai-toolkit`,
`ViviBeri/webcraft-pro`, `uveshm003/ai-dev-toolkit`, `futuretea/tea-stack`,
`sacru2red/arcus-stack`, `saizul/python-dev-skills`, `saizul/testing-qa-skills`,
`Anas912847/skillcheck`, `li123shengsheng-cyber/skill-guard`,
`spellwarden-ai/agent-plugin`, `voxmortem/agent-security-vet`,
`bsommers/security-skills`, `saizul/security-audit-skills`) repeat
`python-dev-skills`, `skillspector`, `skillcourier` or `agentcheck`.
Domain-specific or vendor-locked kits (`NVIDIA/GeoNeMo`, `viniciuskloppel/aeo-toolkit`,
`voyager67/LinkedIn-Skills-360`, `AatroxChen77/szu-bitahub`,
`Lieubk/automotive-safety-security-assurance-kit`, `Digitanomics/saas-defaults`,
`dikaofcx/kill-ai-slop`, `Bes-js/Buttonkite`) fall outside the Python/Web
toolkit remit. `ansh44233/forge` and `Bf190t/app-security-review` are
`NOASSERTION`; `Sandy4321/MCP_article` is `NOASSERTION` and its debugger
breakpoint bridge is a single article. The dedicated-Python-debugger gap is
still open after 16 passes: no licensed candidate with a recent push appeared
in `debugger MCP debugpy`, `python debugpy MCP breakpoint` or
`breakpoint python` queries.

Verification: 82/82 evidence blobs exist in each repository's recursive
`git/trees/main?recursive=1` tree and were re-checked concurrently against
`/contents/<path>?ref=main` (the `.type` is `file`); all five default branches
are `main`. Catalog JSON parses, `load_catalog()` loads it, and the website
build and check pass. All five additions are reference-only, so the 52
installable/configurable integrations, the 18 `kind: lsp` entries, the profiles
and the source pins are unchanged. No upstream package, binary, application,
server, language server or MCP server was installed, configured or run, so
`docs/LSP.md` is untouched and no MCP smoke result is recorded for this date.
The review started 2026-12-01 23:30 CST and the commit crossed midnight
(2026-12-02 00:03 CST, UTC still 2026-12-01), so the branch is
`feat/catalog-daily-20261202` from `date +%Y%m%d` while `checked_at`,
`reviewed_at` and every document date are 2026-12-01, following the earlier
cross-midnight reviews' convention.


### 2026-12-02 candidate review

Searched the web and the GitHub search API for activity in the two weeks to
2026-12-02. WebSearch surfaced the MCP Events extension (SEP-3415), Skills over
MCP (SEP-2640), Tasks and Elicitation, Code Mode and Tool Search, DAP/debugpy
debugger bridges and the new first-party Agent Skills repositories. Those led
to five batches of `gh api -X GET search/repositories` queries over recent
`created:` and `pushed:` dates, topics and keywords (coding-agent skills and
rule packs, instruction-file guardrails and hooks, MCP Events conformance,
Python test/packaging/type/debugging toolchains, LSP bridges, sloppy-code and
architecture linters, skill distillation and supply chain). As in previous
passes `gh search repos` parsed `created:`/`pushed:` qualifiers unreliably and
the plain `gh api` search endpoint was used; `in:name,description` with date
qualifiers gave the best yield and long multi-word queries returned little.
The catalog had no entry that compiles prose guardrails into deterministic
hooks, none that verifies a resumed agent's handoff constraints, no MCP Events
conformance bench, no cross-language module-depth linter and no teacher/student
skill distillation loop, so this pass fills those lanes. Search API
`stargazers_count` was again used only for discovery; every admitted candidate
was re-queried singly with `gh api repos/<owner>/<repo>` for stars, `pushed_at`,
SPDX licence, creation date and default branch, once before the write and once
before the commit.

Admitted (all reference-only, `install: null`):

- `itsthecsguy/ratchet` — 364 stars, MIT, created 2026-11-28, last pushed
  2026-12-02T07:50:26Z, `main`, 133 blobs. "Typecheck your skills": a ~5 MB
  offline Rust binary that lints CLAUDE.md, AGENTS.md and SKILL.md frontmatter,
  dead globs, unchecked claims, stale paths and cross-file contradictions,
  then compiles markdown `rule` blocks into deterministic rules enforced at
  `PreToolUse`/`PostToolUse`/`Stop` hooks across nine coding-agent harnesses,
  Git pre-commit and CI, with no LLM in the decision path. 14 evidence blobs:
  README, LICENSE, CHANGELOG, CONTRIBUTING, Cargo.toml, the guide and skill
  format docs, three Rust crates (`skill.rs`, `lint.rs`, `hook/src/lib.rs`),
  the pre-commit hook definition, CI and an example checks file. Category
  `engineering-rules`, next to the other portable-instruction tools.
- `Larusajs/Handoff-Check` — 69 stars, MIT, created 2026-11-24, last pushed
  2026-12-02T09:59:50Z, `main`, 147 blobs. A deterministic local CLI at
  version 0.15.1 that compares the constraint IDs in a task handoff with a
  reviewed, versioned manifest for the selected scope and clock, requires
  content-aware verification, installs skills for Codex and Claude Code plus
  managed AGENTS.md/CLAUDE.md blocks, and offers a pinned GitHub Actions
  gate; no API keys, network calls or transcript access. 16 evidence blobs:
  README, LICENSE, AGENTS.md, CONTRIBUTING, CHANGELOG, package.json, five docs
  including two ADRs, the operator SKILL.md, CI and `src/check.ts`. Category
  `delivery-workflows`.
- `NHTanvir/hookbench` — 0 stars, MIT, created 2026-11-18, last pushed
  2026-11-18T12:31:06Z, `master`, 123 blobs. An offline, zero-dependency MCP
  Events (SEP-3415) test bench: a mock client subscribing in webhook, poll
  and push modes, a live inspector for every delivered event, a reference
  server, 35 conformance rules that fail a MUST requirement and a Marketplace
  GitHub Action emitting Markdown and JSON reports. 15 evidence blobs: README,
  LICENSE, CONTRIBUTING, action.yml, three docs, package.json, four
  `src/check`/`src/client`/`src/server` modules, CI and a test. Category
  `build-mcp`, beside `mcp-assert` and `mcp-studio-tasks`; the catalog's MCP
  Events server (`wakeshift`) is the other half of this lane.
- `deterministic-machines/deslop-please` — 1,637 stars, MIT, created
  2026-11-22, last pushed 2026-11-30T17:25:07Z, `main`, 236 blobs. An
  opinionated linter for "deep modules, narrow interfaces" implemented with
  tree-sitter for Rust, TypeScript/JavaScript, Go and Python: `field-leak`,
  `shallow-module`, `module-cycle` and `tangle` findings, SARIF output, an
  allowlist and an AGENTS.md snippet that asks a coding agent to fix the
  structure from first principles. 14 evidence blobs: README, LICENSE,
  Cargo.toml, five Rust lint modules, the dedicated Python tree-sitter query,
  SARIF formatting, a Python fixture, CI and the docs figure script. Category
  `python-toolchain`.
- `sybil-solutions/skill-distill` — 1,128 stars, MIT, created 2026-11-21, last
  pushed 2026-11-21T03:48:01Z, `main`, 14 blobs. An operator skill for Claude
  Code and Codex that distils one successful session into a skill an
  open-weight student can follow: extract the session, start the student in
  tmux on a clean copy with the original prompt, compare against the
  reference, fix the first divergence, run three trials per version and
  require user acceptance. 14 evidence blobs: README, LICENSE, the operator
  SKILL.md, the adapters README and five harness adapters, three Python
  scripts (`distill.py`, `extract_session.py`, `capture_web.py`) and the
  student-skill template. Category `skill-ecosystem`.

Rejected after the same checks. Platform-specific first-party skill corpora
(`google/skills`, `openai/skills`, `microsoft/skills`, `cloudflare/skills`)
are already represented by the first-party precedent or fall outside the
Python/Web toolkit remit, as recorded in earlier passes; large multi-topic
skill dumps (`garrytan/gstack`, `PenglinChina/footgun-guard`,
`skillland-io/skills`, `DeadInternetStudios/100x-engineer-skill`) repeat the
existing large-collection rule. The general multi-language DAP step debuggers
(`microsoft/DebugMCP`, `debugmcp/mcp-debugger`) still duplicate `mcp-ade`,
and the dedicated-Python-debugger gap remains open after this pass. Thin
SEP-3415 event adapters and measurement-only benchmarks (`olaservo/mcp-mailbox`,
`t128n/github-events-mcp`, `Adjureee/mcp-bench`, `seedfunded/sep2640`,
`yeyo11/mcp-code-mode-bench`) are small demos or scoring harnesses rather
than reusable toolkits. `ScottAlbertine/JuneBug` and several other hits have no
SPDX licence or are `NOASSERTION`, and the remaining Code Mode gateway clones,
vendor-locked kits and duplicate rule/skill dumps were excluded under the
standing rules. Candidates already present in the catalog's 211 repositories
were skipped by the exact repository and id comparison.

Verification: 68/68 evidence blobs exist in each repository's recursive
`git/trees/<branch>?recursive=1` tree and were re-checked concurrently against
`/contents/<path>?ref=<branch>` (the `.type` is `file`); four default branches
are `main` and hookbench is `master`. Catalog JSON parses, `load_catalog()`
loads it, `ruff`, `pytest`, the website build and the website check pass. All
five additions are reference-only, so the 52 installable/configurable
integrations, the 18 `kind: lsp` entries, the profiles and the source pins
are unchanged. No upstream package, binary, application, server, language
server or MCP server was installed, configured or run, so `docs/LSP.md` is
untouched and no MCP smoke result is recorded for this date. The review started
2026-12-02 23:30 CST and the commit crossed midnight (2026-12-03 CST, UTC
still 2026-12-02), so the branch is `feat/catalog-daily-20261203` from
`date +%Y%m%d` while `checked_at`, `reviewed_at` and every document date are
2026-12-02, following the earlier cross-midnight reviews' convention.

### 2026-12-03 candidate review

Searched the web and the GitHub search API for activity in the two weeks to
2026-12-03. WebSearch surfaced Anthropic's MCP second-anniversary update
(Skills over MCP in public beta, Tasks and Elicitation GA, File Uploads, Tool
Search and MCP Apps), the December coding-agent changelogs (Claude Code
2.1.335 connectors and `/claude-api harness-audit`, Codex CLI 0.173.0
fail-closed hooks, a first-party `code-modernization` plugin) and AWS
Greenlight. Those led to two batches of `gh api -X GET search/repositories`
queries over `created:` and `pushed:` dates with `in:name,description`
keywords: MCP Apps and `ui://` resources, Tool Search and schema-compression
proxies, File Uploads and Skills/Tasks/Elicitation servers, Python debugger,
coverage and packaging toolchains, rule-pack benchmarks, skill portability,
MCP trace/observability and LSP bridges. As in earlier passes `gh search repos`
parsed the date qualifiers unreliably, so the plain `gh api` search endpoint
was used; 226 raw rows were deduplicated against the 216 existing
repositories, then readmes and recursive trees were fetched for 16 shortlisted
repositories. The catalog had no Tool Search proxy that keeps upstream
schemas out of the prompt, no Python server kit for the four 2026 MCP
extension surfaces, no local sequence-diagram debugger for agent/MCP
traffic, no rendered-UI-text verifier and no empirical A/B benchmark for
instruction-file rules, so this pass fills those five lanes.

Admitted (all reference-only, `install: null`):

- `thinkmodule/mcp-sieve` — 0 stars, MIT, created 2026-12-02, last pushed
  2026-12-03T15:41:53Z, `main`, 34 blobs. A local STDIO multiplexing proxy
  exposing just `search_tools`, `get_tool_schema` and `call_tool`: in-memory
  multi-field BM25 over tool names, server names, parameter keys and
  descriptions, lazy `inputSchema` loading (the bundled benchmark reports a
  94.8% cut in tool-schema tokens), canonical SHA-256 lockfiles,
  `notifications/tools/list_changed` rug-pull interception and a static
  tool-poisoning guard. Zero-dependency Node 20, eight test modules. 14
  evidence blobs: README, LICENSE, package.json, the indexer/proxy/jsonrpc/
  upstream sources, the three `src/security/` modules, the benchmark and two
  test files, and CI. Category `mcp-ecosystem`, next to the other local MCP
  infrastructure.
- `lsmman/mcp-extensions-kit` — 1 star, Apache-2.0, created 2026-12-01, last
  pushed 2026-12-03T08:58:20Z, `main`, 88 blobs. A Python 3.11+/uv library
  for one server publishing Skills (per-file size and SHA-256), Tasks
  (crash-resumable LangGraph with per-user isolation), Elicitation
  (single-use approvals) and File Uploads (separate URLs, tool runs only
  after the declared size matches) together. Three worked examples, ten
  design documents and a broad pytest suite; the README states v0.1 is not on
  PyPI and has not been tested with real MCP clients. 16 evidence blobs
  spanning README/LICENSE/AGENTS.md/pyproject.toml, two design docs, five
  `src/mcp_extensions_kit/` modules, a demo server, an example SKILL.md, two
  tests and CI. Category `build-mcp`.
- `IntelligenceLattice/flowlog` — 0 stars, MIT, created 2026-11-23, last
  pushed 2026-11-25T13:08:44Z, `main`, 48 blobs. A pure-Python library and
  CLI (`flowlog-trace` v0.1.1) that draws a live browser sequence diagram of
  requests/replies between Python processes, agents and MCP servers, with
  source-line and payload inspection, an append-only trace file and a viewer
  on the standard-library HTTP server. `ai-assistants/` ships Claude Code,
  Codex and Copilot instrumentation prompts; `python -O` or
  `strip_flowlog.py` removes the probes. 15 evidence blobs including README,
  LICENSE, pyproject.toml, two docs, three agent prompt files, core/hooks/
  viewer sources, the MCP demo host, its cleanup script and a test.
  Category `python-toolchain`.
- `gatalifeltd/catscan` — 2 stars, Apache-2.0, created 2026-11-26, last
  pushed 2026-12-03T14:23:56Z, `main`, 933 blobs. Verifies the text a web
  page or app actually rendered, not the accessibility tree, across 61
  locales: truncated, overlapping, missing, untranslated and wrongly
  formatted strings, using Apple Vision on the Neural Engine with Tesseract
  or the agent's model as fallbacks. Ships `packages/mcp/`, a Playwright
  adapter (including Canvas/WebGL), four `plugins/catscan/skills/` Agent
  Skills, CI recipes and JUnit/GitHub/GitLab reports. 17 evidence blobs
  across README, LICENSE, four docs, the MCP server and its test, the
  Playwright attach source, two core checks, three SKILL.md files, the
  plugin `.mcp.json`, an AGENTS.md snippet and the plugin marketplace.
  Category `framework-best-practices` (the Web half of the remit).
- `musbabaff/rulebench` — 1 star, MIT, created and last pushed 2026-12-02
  (07:51:30Z), `main`, 30 blobs. A zero-LLM lint for CLAUDE.md, AGENTS.md,
  GEMINI.md and SKILL.md (token bloat, contradictory rules, stale backticked
  paths) plus an A/B runner that creates detached `git worktree` checkouts
  for Control and Treatment, runs the configured agent CLI and verification
  command and scores pass rate, tokens, latency and diff scope into
  KEEP/PRUNE/DROP verdicts. Distributed as `npx`, a GitHub Action and a
  Pages scorecard lab. 13 evidence blobs: README, LICENSE, package.json,
  action.yml, its SKILL.md, five `src/` modules, a test, CHANGELOG and CI.
  Category `engineering-rules`.

Excluded: `pie527645-cloud/mcp-slim-proxy` is another BM25 lazy-search MCP
proxy (same lane as mcp-sieve, 11 days older and smaller);
`flipcyde101/commitbench` and `wondelai/ai-coding-harness-benchmarks` also
A/B benchmark agents or AGENTS.md prompts (the latter is a 24-file report
dataset that promotes its own CLI), so only rulebench was kept.
`chengducloud/skillforge-mcp` and `Max-60Seconds/skillsmith` are skill
registries or dumps already covered by `skillcourier`/`skills-cli`;
`Trysac/sk023-skill-portability` (0 stars, created and pushed the same hour)
and `sospinat/claude-to-chatgpt` (targets ChatGPT, outside the supported
clients) were held back on maturity and scope. MCP App `ui://` entries
(`Bileneret/context-tally`, `vgazioglu/antigravity-tasks-plugin`,
`anchend/antigravity-archived-conversations`, `YONAGIE/antigravity-token-pulse`)
are Antigravity-specific and overlap `context-inspector`, `cache-maxxing` and
`prefix-cache-audit`. `crafthall/plugins` (agent-map health score),
`cargopete/kitbag` (capture/apply agent configs), `atef01/themedna`
(theme to rules), `rennanbastosc-source/doctor-deploy` (push/merge gate),
`IntelligenceLattice`-style ripples and code graphs
(`andreivasilache/ripple`), `monaccode/astromesh-codemode` (Code Mode family
already excluded on 2026-12-01) and `saizul/python-dev-skills` were judged
lane overlaps or premature. Dozens of
`skills-modernize-your-legacy-code-with-github-copilot` teaching forks,
NOASSERTION or unlicensed repositories and domain-specific MCP servers
(ZimaOS, Ring, SEO, game assets, Android, hardware analyzers, radio) were
discarded before shortlisting.

Verification: search API `stargazers_count` was again used only for
discovery and was wildly distorted several times; every admitted candidate
was re-queried singly with `gh api repos/<owner>/<repo>` for stars,
`pushed_at`, SPDX licence, creation date and default branch, once before the
write and again before the commit. All 75 GitHub blob links in the five
evidence lists were checked against each repository's recursive git tree and
re-checked concurrently against `/contents/<path>?ref=main` (the `.type` is
`file`); all five default branches are `main`. `mcp-sieve` was pushed again
during the review (12:46Z to 15:41Z) and the final value is recorded;
`catscan`'s repo-level `pushed_at` is about an hour later than its `main`
head commit, consistent with a release/tag push, and is noted in the entry.
The scan branch was `feat/catalog-daily-20261204`; `checked_at` and every document date are
2026-12-03. Only the branch name from `date +%Y%m%d` is one day ahead
(the commit crossed midnight to 2026-12-04 CST, UTC still 2026-12-03),
following the earlier cross-midnight reviews' convention.

### 2026-12-04 candidate review

Searched the web and the GitHub search API for activity in the two weeks to
2026-12-04. WebSearch surfaced the MCP second-anniversary surfaces (Skills over
MCP, Tasks, Elicitation, File Uploads and MCP Apps), the `.mcpb` bundle format
and MCP permission manifests, and the December coding-agent changelogs and
first-party skill corpora. Those led to two batches of
`gh api -X GET search/repositories` queries over `created:` and `pushed:`
dates with `in:name,description` keywords: MCPB packaging and signing, MCP
permission declarations and sandboxes, Python house-style skills, JAX
traceback diagnostics, billable API-call guardrails, documentation agents and
MCP servers, first-party skill corpora, Python debugger and coverage MCP,
LSP bridges, rule-pack benchmarks and skill validators. The two batches
returned 149 and 146 unique repositories; after deduplication against the
221-entry catalog and filtering for an SPDX licence, a recent push and a
concrete AI-development task, 219 candidates remained to inspect by single
repository queries, READMEs and recursive git trees.

Admitted five reference-only entries:

- `google/skills` — 25,567 stars, Apache-2.0, created 2026-03-31, last pushed
  2026-12-04T14:29:23Z, `main`, 1,673 blobs. Google's official Agent Skills
  corpus: `skills/` covers Cloud Run, API Gateway MCP servers, BigQuery,
  Genkit Python and n-tier serverless web apps, while `plugins/` carries
  Claude Code, Codex, Antigravity and Gemini manifests with `.mcp.json` and
  `mcp_config.json` definitions. 15 evidence blobs including both marketplace
  files, `index.json`, `.gitmodules`, the Cloud developer plugin README and
  MCP config, `skills/cloud/api-gateway-mcp-server/` and its Python validator,
  `skills/cloud/developing-genkit-python/SKILL.md`,
  `skills/cloud/google-cloud-solution-n-tier-serverless-web-app/SKILL.md` and
  the link-checker workflow. Category `framework-best-practices`, following
  the `aws-agent-toolkit` first-party corpus precedent.
- `wntic/pyhouse` — 3 stars, MIT, created 2026-09-16, last pushed
  2026-12-04T06:08:34Z, `main`, 138 blobs. Forty-nine Claude Code skills in
  seven plugins impose a project-neutral house style on Python services:
  naming, packaging, settings, toolchain, versioning, errors, tests and two
  mutually exclusive hex/flat architectures, plus delivery, git and secrets
  guards. 15 evidence blobs across README, LICENSE, CHANGELOG, both
  marketplace and catalogue-reviewer files, five `SKILL.md` files, the git
  commit command, the delivery spec, the secrets hook and
  `tools/measure_skill_loading.py`. Category `python-skills`.
- `Y-Chase/api-call-guardrail` — 0 stars, MIT, created 2026-11-28, last pushed
  2026-12-04T05:45:47Z, `main`, 38 blobs. A skill for Python and
  TypeScript/JavaScript AI codebases that caps billable API and LLM tool
  calls with AST and regex scans, pinned Semgrep rules, a local price book,
  `.api-guardrail/registry.json`, a daily dashboard and a policy-only mode
  that merges a marked standard into an existing agent markdown file. 15
  evidence blobs including the SKILL.md, the policy reference,
  `install_mode.py`, six scanners and counters, Semgrep rules, a test and
  `package.json`. Category `engineering-rules`.
- `kakabisht/Docs-toolkit` — 2 stars, Apache-2.0, created 2026-11-26, last
  pushed 2026-11-30T08:36:03Z, `main`, 235 blobs. One Go binary with
  `check`, `graph`, `audit`, `agent-ready`, `convert`, `draft`, `agent` and
  `mcp serve`; `internal/mcpctx/server.go` serves docs passages over MCP and
  `internal/agent/approve.go` holds drafted pages for human approval with no
  silent edits and no publishing. 15 evidence blobs across README, LICENSE,
  `go.mod`, three docs, two CLI commands, five `internal/` modules and the CI
  workflow. Category `documentation`.
- `Synphonyte/mcpb` — 1 star, MIT, created 2026-11-20, last pushed
  2026-11-28T04:31:28Z, `main`, 62 blobs. A Rust library and CLI that packs a
  local MCP server into a one-click `.mcpb` zip with a validated
  `manifest.json` (per-platform executables, user config, prompts, tools,
  icons and resources), CMS signatures, trust metadata and `.mcpbignore`. 15
  evidence blobs including `Cargo.toml`, seven `src/` modules,
  `docs/signing.md`, `examples/pack.rs`, `tests/cli.rs` and the upstream-specs
  workflow and manifest. Category `build-mcp`.

Excluded: `siweina/mcp-permbridge` is a Zenodo preprint's research artifact
whose Landlock/seccomp sandbox and client-config compilation overlap `tego`
and whose headline results are the author's own evaluation; the official
`modelcontextprotocol/mcpb` specification repository reports `NOASSERTION`
and is upstream context rather than a candidate. `mlnomadpy/jax-diagnostics`
(0 stars, created and pushed the same hour on 2026-11-21) is a narrow
JAX-only traceback annotator held back on maturity. Also set aside:
`wondelai`-style self-promoting benchmark datasets, unlicensed or
`NOASSERTION` repositories, dozens of teaching-fork skill dumps,
domain-specific MCP servers and the Antigravity-only `ui://` MCP Apps that
overlap `context-inspector`, `cache-maxxing` and `prefix-cache-audit`.

Verification: search API `stargazers_count` was again used only for discovery
and was distorted several times; every admitted candidate was re-queried
singly with `gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX
licence, creation date and default branch, once before the write and again
before the commit. All 75 GitHub blob links in the five evidence lists were
checked against each repository's recursive git tree and re-checked
concurrently against `/contents/<path>?ref=main` (the `.type` is `file`);
all five default branches are `main`. `google/skills` gained one star during
the review (25,566 to 25,567) and the final value is recorded. The scan branch was
`feat/catalog-daily-20261205`; `checked_at` and every document date are
2026-12-04. Only the branch name from `date +%Y%m%d` is one day ahead (the
commit crossed midnight to 2026-12-05 CST, UTC still 2026-12-04), following
the earlier cross-midnight reviews' convention.


### 2026-12-05 candidate review

The review started 2026-12-05 23:30 CST and finished the same evening in both
CST and UTC, so the scan branch `feat/catalog-daily-20261205`, `checked_at`,
`reviewed_at` and every document date agree on 2026-12-05. The base was taken
from `git pull --rebase origin main` (HEAD `ea20891`, PR #50, a 226-entry
catalog). The theme came from WebSearch: the MCP two-year extension wave has
produced official extension repositories and an agent-to-frontend protocol,
and targeted org searches turned them into the five admissions.

Added, all reference-only:

- `ext-auth` (`modelcontextprotocol/ext-auth`, `mcp-ecosystem`, 185 stars,
  MIT): the official MCP authorization extensions - stable
  Enterprise-Managed Authorization and OAuth Client Credentials revisions
  keyed to core protocol revisions, experimental DPoP and Workload Identity
  Federation. First-party specification source; `mcp-attest` remains the
  community conformance harness.
- `ext-events` (`modelcontextprotocol/ext-events`, `mcp-ecosystem`,
  123 stars, Apache-2.0): the Tasks and Events Working Group incubation space
  holding the beta server-initiated events specification
  (`specification/beta/events/events.mdx`) behind SEP-3415; `wakeshift` is the
  community server and `hookbench` the conformance harness, this is the spec
  source.
- `ag-ui` (`ag-ui-protocol/ag-ui`, `agent-frontend`, 22,653 stars, MIT): the
  frozen AG-UI 1.0 agent-to-frontend event protocol with JSON Schema-backed
  generated TypeScript, Python and .NET SDKs; positioned alongside MCP for
  tools and A2A for agents. New category `agent-frontend` for protocol
  entries that connect agents to user-facing applications.
- `mcp-gateway-registry` (`agentic-community/mcp-gateway-registry`,
  `mcp-ecosystem`, 1,081 stars, Apache-2.0): an organization-scale gateway
  and registry treating MCP servers, agents and skills as one governed asset
  inventory, with MCP Apps `ui://` support (`registry/core/mcp_apps.py`),
  virtual servers, semantic search and EKS/ECS/Docker Compose deployments.
- `temporal-mcp` (`temporalio/temporal-mcp`, `mcp-ecosystem`, 12 stars, MIT):
  Temporal's official pre-release MCP server, read-only namespace, workflow
  and history access over streamable HTTP or stdio with opt-in allowlisted
  workflow starts.

Reviewed and not taken:

- `modelcontextprotocol/ext-apps` (3,198 stars, pushed 2026-11-30): the
  official MCP Apps spec/SDK repository with four agent skills. Excluded
  because the GitHub SPDX is `NOASSERTION` (a MIT-to-Apache transition file),
  following the `sineframe/m3` and `openai/skills` precedent; worth revisiting
  if upstream normalizes its licence metadata.
- `alkhatibdev/dpolens` (18 stars, Apache-2.0, pushed 2026-11-28): privacy
  law packs and organization policies as versioned, citable clauses over a
  local CPU semantic search, with an MCP server. Genuine and current, but the
  security-tooling lane is dense and the deliverable is a hosted
  Docker-Compose platform; held as the runner-up.
- `stevenke1981/skills-over-mcp-ts-server` (0 stars): a thin SEP-2640
  publishing demo, same family rejected on 2026-12-01.
- Generic Claude Code hook/permission kits (`poteto-guardrails`, `bash-guard`,
  `audit-harness`) overlap the guardrail/hook lanes already covered;
  `saizul/accessibility-a11y-skills` and `saizul/testing-qa-skills` are the
  `saizul` dump series; `agenticos`-style agent platforms, X/social and
  relationship MCP servers, video-editing skill bundles and a
  0★ unreleased VS Code LSP bridge are off-positioning per earlier rules.

Verification: search API `stargazers_count` was again used only for discovery
and was not trusted; every admitted candidate was re-queried singly with
`gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX licence, creation
date and default branch, once before the write and again before the commit.
All 69 GitHub blob links in the five evidence lists were checked against each
repository's recursive git tree and re-checked concurrently against
`/contents/<path>?ref=main` (the `.type` is `file`; note the API returns
compact JSON without a space after the colon, so a naive `"type": "file"`
substring check fails everything). All five default branches are `main`.
`mcp-gateway-registry` was pushed during the review window and the recorded
`pushed_at` is the pre-commit observation.

### 2026-12-06 candidate review

The review started 2026-12-06 23:30 CST and finished the same evening in both
CST and UTC, so the scan branch `feat/catalog-daily-20261206`, `checked_at`,
`reviewed_at` and every document date agree on 2026-12-06. The base was taken
from `git pull --rebase origin main` (HEAD `25dc00c`, PR #51, a 231-entry
catalog). The theme came from pairing WebSearch over the post-two-year MCP
extension map with targeted `gh api` org searches: official extension
sources, first-party vendor corpora and the debugger lane that has been
empty since the first review on 2026-11-15.

Added, all reference-only:

- `mcp-debugger` (`debugmcp/mcp-debugger`, `python-toolchain`, 197 stars,
  MIT): a headless, agentic debugger over MCP driving real debuggers through
  the Debug Adapter Protocol across ten languages including Python via
  debugpy, running in CI runners, containers, Kubernetes pods and cloud-agent
  sandboxes. Fills the dedicated-debugger lane empty for eighteen rounds.
- `ext-skills` (`modelcontextprotocol/ext-skills`, `mcp-ecosystem`, 868
  stars, Apache-2.0): the official Skills Over MCP extension source behind
  SEP-2640 (`specification/beta/skills.md`), Beta `io.modelcontextprotocol/`
  `skills` with per-file SHA-256 digests, 512-entry and 16 MiB caps and
  content-bound approval; `skillcourier` remains the community consumer.
- `microsoft-skills` (`microsoft/skills`, `framework-best-practices`,
  3,316 stars, MIT): Microsoft's official corpus of 175 agent skills, custom
  agents, AGENTS.md templates and MCP configurations for Azure SDK and AI
  Foundry, with CI evals and multi-agent installs; first-party precedent per
  `google-skills` and `aws-agent-toolkit`.
- `mcp-interviewer` (`microsoft/mcp-interviewer`, `build-mcp`, 158 stars,
  MIT): a first-party Python CLI that vets MCP servers before release with
  constraint checks (specification conformance, tool poisoning, context
  bloat, cross-provider limits), functional tests and optional LLM
  evaluation, motivated by Microsoft Research's tool-space-interference work.
- `aimock` (`CopilotKit/aimock`, `delivery-workflows`, 1,044 stars, MIT):
  deterministic local mocking for AI application tests - one zero-dependency
  package answering LLM APIs, MCP tools, A2A agents, AG-UI event streams,
  vector databases and search on one port, with record-and-replay and drift
  tests.

Reviewed and not taken:

- `microsoft/DebugMCP` (594 stars, MIT, pushed 2026-11-13): Microsoft's
  VS Code-bound agent debugger. Complementary to `mcp-debugger` per its own
  README comparison table, but it requires a running VS Code and shares the
  lane; held as the runner-up.
- `facebookexperimental/dapper` (17 stars, MIT, pushed 2026-12-04): Meta's
  Rust debugging-session server over MCP, same lane as `mcp-debugger` and
  younger.
- `microsoft/mcp-gateway` (932 stars, MIT): a reverse proxy and management
  layer for MCP servers, the same lane as the 2026-12-05
  `mcp-gateway-registry` admission.
- MCP Apps `ui://` search results (`mehul82099/apps-board-mcp`,
  `ubukhari/mcp-apps-doctor`, `Peanuts1605/mcp-apps-workers-starter`,
  `adner/CopilotStudioMCPApps`) are 0-2 star starters and demos; the official
  `modelcontextprotocol/ext-apps` stays excluded for its `NOASSERTION` SPDX
  per the 2026-12-05 rule. `microsoft/fabric-rti-mcp` and
  `microsoft/skills-for-fabric` are Fabric-specific, `CopilotKit/openfuse`
  is a personal-agent product, `phil65/agentpool` is an agent orchestration
  framework and `ZeroPointRepo/awesome-hermes-skills` is a skill dump - all
  off-positioning per existing rules.

Verification: search API `stargazers_count` was used only for discovery and
was not trusted; every admitted candidate was re-queried singly with
`gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX licence, creation
date and default branch, once before the write and again before the commit.
All 37 GitHub blob links in the five evidence lists were checked against each
repository's recursive git tree and re-checked concurrently against
`/contents/<path>?ref=main` (`.type` is `file`; the API returns compact
JSON). All five default branches are `main`. `microsoft/skills` moved from
3,315 to 3,316 stars between the two calibrations and the higher value is
recorded throughout.


### 2026-12-07 candidate review

The review started 2026-12-07 23:31 CST and finished the same evening in both
CST and UTC, so the scan branch `feat/catalog-daily-20261207`, `checked_at`,
`reviewed_at` and every document date agree on 2026-12-07. The base was taken
from `git pull --rebase origin main` (HEAD `9c9c93c`, PR #52, a 236-entry
catalog). The theme came from pairing WebSearch over the post-two-year MCP
extension and agent-skill ecosystem with targeted `gh api` keyword searches:
first-party skill/agent evaluation harnesses and benchmarks, and a real
LSP-to-MCP bridge with published measurements.

Added, all reference-only:

- `waza` (`microsoft/waza`, `build-mcp`, 1,533 stars, MIT): a first-party
  Microsoft Go CLI that evaluates skills, prompts, agent workflows and custom
  agents from repository, CLI and MCP scenarios with graded trials, selected-
  file evidence, assurance profiles, controlled release policies and a CI
  regression gate; README, licence, CHANGELOG and the concepts/quick-start/
  ci-cd/evidence-review/releases docs were read.
- `skillsbench` (`benchflow-ai/skillsbench`, `skill-ecosystem`, 1,954 stars,
  Apache-2.0): a benchmark that measures how well agent skills work and how
  effectively agents use them, with versioned tasks, multiple harnesses,
  skill-invocation-surface notes and an AgentBeats leaderboard; README,
  licence, CONTRIBUTING, dataset-versioning, instruction-guidelines and the
  harness docs were read.
- `skill-up` (`alibaba/skill-up`, `skill-ecosystem`, 1,549 stars, Apache-2.0):
  a first-party Alibaba toolkit to evaluate Agent Skills and environments with
  multi-judge, evidence-backed evals, observe skill behaviour in use and evolve
  a skill from measured results; README, licence, CHANGELOG, AGENTS.md and the
  getting-started/writing-evals/cli-reference/multi-judge/feedback-loop docs
  were read.
- `pharos-mcp` (`LoganBresnahan/pharos-mcp`, `mcp-ecosystem`, 4 stars,
  Apache-2.0): a headless Gleam LSP-to-MCP bridge handing pyright, rust-
  analyzer, tsserver, gopls, jdtls and 18 more language servers to an MCP
  client, with a machine-generated 5-language x 70-question x 3-trial accuracy
  study and per-question data; README, licence, CHANGELOG, CONTRIBUTING,
  CLAUDE.md, src/pharos.gleam and the bench harness/oracle/score scripts were
  read.
- `agentests` (`feuersteiner/agentests`, `engineering-skills`, 77 stars, MIT):
  a TypeScript/npm CLI that compiles a plain-language decision into narrow
  yes-or-no evals, proves them on the project's own tests and blocks any commit
  that breaks the decision with a pre-commit hook; README, licence, AGENTS.md
  and the compile/eval/run commands and decide engine were read.

Reviewed and not taken:

- `microsoft/DebugMCP`, `microsoft/mcp-gateway`, `facebookexperimental/dapper`
  and the earlier 0-star LSP bridges are already covered or were held in prior
  passes; `pharos-mcp` is the first bridge here with a reproducible benchmark.
- `jcodemunch-mcp` (2,900 stars) is SPDX `NOASSERTION` and commercial use needs
  a paid licence, so it is excluded per the `sineframe/m3` / `ext-apps` rule.
- `HKUDS/CLI-Anything` (71,678 stars), `mvanhorn/last30days-skill` (81,781),
  `cathrynlavery/diagram-design` (80,228) and `ScaleDockHQ/better-supabase`
  are high-star but off-positioning (desktop-CLI generation, social research,
  diagram rendering and a Supabase plugin bundle) with no Python/Web
  development-toolkit task at their centre.
- Skill-security dumps (`awarexone/public-skills-builder`, `an1zy/skillguard`,
  `manishgoel90/skill-shield`, `OsamaWehbi/skill-vet` and peers), instruction
  linters (`lintsure/lintsure`, `skillland-io/skill-validator`,
  `WispAgents/ingrain`, `mrzroot/agentforge`) and agent test harnesses
  (`stepan4002/plumbcheck`, `Arashomranpour/AgentTrace`,
  `Yalakala-Naveen/failloud`) all overlap existing lanes
  (`skillspector`, `skillsaw`, `rulebook`, `ai-rulez`, `mcp-assert`, `eval-view`,
  `mcp-spy`, `verdict-qa`); several also lack an SPDX licence or are 0-2 stars.
- `LoganBresnahan/pharos-mcp` was admitted despite 4 stars and a push just
  outside the two-week window because it has a full Gleam implementation,
  an Apache-2.0 licence, CONTRIBUTING/CHANGELOG/CLAUDE.md and a published,
  mechanically scored benchmark; the head commit and tree were confirmed.

Verification: search API `stargazers_count` was used only for discovery and
was not trusted; every admitted candidate was re-queried singly with
`gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX licence, creation
date and default branch, once before the write and again before the commit.
All GitHub blob links in the five evidence lists were checked against each
repository's recursive git tree and re-checked concurrently against
`/contents/<path>?ref=main` (`.type` is `file`; the API returns compact JSON).
All five default branches are `main`.


### 2026-12-08 candidate review

The review started 2026-12-08 23:30 CST and finished after midnight, at
2026-12-09 00:1x CST (still 2026-12-08 in UTC). Following the established
cross-midnight convention, the scan branch `feat/catalog-daily-20261209` takes its name from
`date +%Y%m%d`, while `checked_at`, `reviewed_at` and every document date
are 2026-12-08, the day the review began and the UTC date throughout. The base
was taken from `git pull --rebase origin main` (HEAD `6ede496`, PR #53, a
241-entry catalog). The theme came from pairing WebSearch over the official
MCP extension and first-party skill corpus ecosystem with targeted
`gh api` keyword and org-enumeration searches: completing the official MCP
extension source set, extending first-party platform corpora, and adding
coding-agent cost and session governance.

Added, all reference-only:

- `ext-tasks` (`modelcontextprotocol/ext-tasks`, `mcp-ecosystem`, 74 stars,
  Apache-2.0): the official Tasks extension (`io.modelcontextprotocol/tasks`,
  SEP-2663) with durable task handles for long-running work, approval flows
  and call-now/fetch-later APIs; README, licence, CONTRIBUTING, MAINTAINERS,
  the `2026-07-28` specification, both dated schema snapshots and the
  TypeScript client/receiver/core sources were read.
- `cloudflare-skills` (`cloudflare/skills`, `framework-best-practices`,
  3,615 stars, Apache-2.0): Cloudflare's own Agent Skills corpus for Workers,
  the Agents SDK and the Developer Platform with Claude Code/Codex/Copilot/
  Cursor plugin manifests, `mcp.json`, a Workers rule and per-skill reference
  trees; README, licence, CONTRIBUTING, the plugin/marketplace manifests,
  `rules/workers.mdc` and representative SKILL.md and reference files were read.
- `gemini-skills` (`google-gemini/gemini-skills`,
  `framework-best-practices`, 5,166 stars, Apache-2.0): Google's first-party
  Gemini API skills for the Interactions/Decisions APIs, the Live API, the CLI
  and media generation in Python and TypeScript, with published eval gains;
  README, licence, plugin manifests and the five SKILL.md files with their
  migration and script references were read.
- `token-economizer` (`microsoft/TokenEconomizer`, `delivery-workflows`,
  8,477 stars, MIT): a Microsoft Research / UC Berkeley black-box cost-control
  system that learns from prior sessions to apply micro-skills, tool pruning
  and failure-loop intervention, with measured SWE-Bench reductions; README,
  licence, CLAUDE.md, architecture and plugin docs, the marketplace manifest
  and the experiment runner / `te_bench` mechanism sources were read.
- `agent-session-insights` (`markrussinovich/agent-session-insights`,
  `delivery-workflows`, 114 stars, MIT): offline, evidence-linked session
  reports with complete messages, per-model token and cost comparisons and a
  zoomable replay timeline for six conversation sources; README, licence,
  DESIGN.md, MAINTAINING.md, pyproject.toml, the review/render/accounting/
  discovery modules, the review prompt and the three in-repo skills were read.

Reviewed and not taken:

- `itsthecsguy/ratchet`, `ArtJack/verdict`, `mcpspan/mcpspan`,
  `lsmman/mcp-extensions-kit` and `shreyassaw5394/debuganything` are already
  in the catalog; repository/id checks caught them before admission.
- `modelcontextprotocol/conformance` and `modelcontextprotocol/ext-apps`
  carry SPDX `NOASSERTION`, and `anthropics/oss-scanner` is a service
  registration repository rather than a development toolkit, so all three
  were held per the existing `NOASSERTION`/off-positioning rule.
- SEP-2640 pilot and MCP Apps demos (`sahenjp/mekiki`, `seedfunded/sep2640`,
  `stevenke1981/fastmcp-skills-example`, `scyang13/evalgate`,
  `lcjanke2020/py-debug-mcp`, `Chandramani/mcp-server-patterns`,
  `sagacioussid02/mcp-file-transfer`, `Umer-2612/mcp-eval-gate`,
  `clirimajeti/codemyrules`, `AgentLatch/agent-latch`) were mostly 0-star or
  licence-less prototypes created in the review window, with no maintained
  documentation or distinct AI development task.
- High-star search hits such as `andrew-babo/muse4ai`, `phuryn/mini-harness`,
  `ethanplusai/designtaste`, `Heyvhuang/copybook-skills`,
  `marekkirejczyk/skills`, `eust-w/open-robotics-plugin`,
  `JetBrains/benjamin-plus-skill`, `tartini-ai/agent-traffic-analytics` and
  `vercel/board` are content/design/robotics/analytics products with no
  Python or Web development-toolkit task at their centre; their search-API
  star counts were used only as discovery signals and are not recorded here.

Verification: search API `stargazers_count` was used only for discovery and
was not trusted; every admitted candidate was re-queried singly with
`gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX licence, creation
date and default branch, once before the write and again before the commit.
`microsoft/TokenEconomizer` moved from 8,476 to 8,477 stars and
`google-gemini/gemini-skills` received a new push (`2026-12-08T16:12:13Z`)
between the two calibrations; the higher star count and the newer push
timestamp are recorded throughout, and all evidence blobs were re-verified
after the push. All 63 GitHub blob links in the five evidence lists were
checked against each repository's recursive git tree and re-checked
concurrently against `/contents/<path>?ref=main` (`.type` is `file`; the API
returns compact JSON). All five default branches are `main`.

### 2026-12-09 candidate review

The review started 2026-12-09 23:30 CST (15:30 UTC) and ran the same evening;
CST and UTC both fall on 2026-12-09, so the scan branch name from
`date +%Y%m%d`, `checked_at`, `reviewed_at` and every document date agree on
2026-12-09 with no cross-midnight split. The base was taken from
`git pull --rebase origin main` (HEAD `0a31028`, PR #56, a 246-entry catalog).
The theme came from pairing WebSearch over the first-party Agent Skills corpus
and MCP extension ecosystem with targeted `gh api` keyword and org-enumeration
searches: completing first-party platform corpus coverage (Hub/payments/database)
and adding the two official MCP WG repos that cover the interceptor and
resource-operations proposals.

Added, all reference-only:

- `huggingface-skills` (`huggingface/skills`, `framework-best-practices`,
  11,493 stars, Apache-2.0): Hugging Face's official Agent Skills for the Hub,
  with a `hf-cli` skill generated from the installed CLI and on-demand
  dataset/training/evaluation/cloud workflows; README, licence, the generated
  `agentsmd/AGENTS.md`, the hf-cli and Python-env-setup skills, the distribution
  builder and the Claude/Cursor/Gemini manifests and MCP config were read.
- `stripe-ai` (`stripe/ai`, `framework-best-practices`, 2,123 stars, MIT):
  Stripe's official skills and plugins for connect flows, Stripe Apps, metered
  billing and recommendations across five harnesses, plus a hosted OAuth MCP
  server; README, licence, contributing guide, plugin manifests and the
  connect-recommend and stripe-apps skills were read.
- `supabase-agent-skills` (`supabase/agent-skills`, `framework-best-practices`,
  3,216 stars, MIT): Supabase's two official skills - a Supabase playbook and a
  portable Postgres best-practices pack usable by 18+ agents; README, licence,
  AGENTS.md, contributing guide, MCP config, the Postgres skill and a query
  reference were read.
- `mcp-interceptors` (`modelcontextprotocol/experimental-ext-interceptors`,
  `mcp-ecosystem`, 29 stars, Apache-2.0): the Interceptors WG's multi-language
  reference implementation of the proposed SEP-2624 extension, chaining auth,
  policy, logging and gateway middleware around tool calls; README, licence,
  per-language CI, the C# SDK readme/architecture and the interceptor-proxy
  sample were read.
- `mcp-filesystems` (`modelcontextprotocol/experimental-ext-filesystems`,
  `mcp-ecosystem`, 6 stars, Apache-2.0): the Filesystems WG's resource-operations
  extension - scoped listing, glob/search, bulk and partial reads,
  revision-based write concurrency and stat - with a Python reference SDK and
  conformance scenarios; README, licence, AGENTS.md, contributing guide, the
  problem statements, the strawman proposal and the Python SDK manifest, server
  and resource-operations tests were read.

Reviewed and not taken:

- `sidharthrajaram/walle` (583 stars, MIT) is a macOS disk/menu-bar utility that
  cleans up agent scratch artifacts; it has a skill but no Python or Web
  development-toolkit task, so it is off-positioning.
- `dhruvja/prove-tests` (5 stars, MIT) overlaps `honest-tests`/`failcast` on
  diff-scoped test verification; `M-2000-0/agentvet` and `ancker1/agentcop`
  (0/5 stars, MIT) overlap `skillspector`/`skillsaw`/`agentcheck`/`codex-config-doctor`
  on skill and config linting; `capture0x/redwitness` (159 stars, AGPL-3.0) is an
  LLM-app pentest platform distinct from Python/Web development tooling and
  carries a copyleft licence.
- `welthusai/welthus-mcp` (0 stars, 13 KB) and `xiaobu573040026/vscode-agent-bridge`
  (0 stars) are unpublished prototypes; other MCP verification/security hits
  (`sahenjp/mekiki`, `modelcontextprotocol/conformance`, `ext-apps`,
  `anthropics/oss-scanner`) are already in the catalog, SPDX `NOASSERTION`, or a
  service-registration repository.
- `anthropics/claude-code-action` (10,257 stars, MIT) is a well-established
  general-purpose GitHub Action created 2025-05, not a new candidate from the
  review window; first-party org enumeration (anthropics/modelcontextprotocol/
  huggingface) was used mainly to find the two WG repos and the HF corpus.
- High-star or off-positioning search hits (job-search/video/content skills,
  formal-verification UI frameworks, hardware/PCB workflows and discovery
  aggregators) were used only as discovery signals and are not recorded here.

Verification: search API `stargazers_count` was used only for discovery and was
not trusted; every admitted candidate was re-queried singly with
`gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX licence, creation
date and default branch, once before the write and again before the commit.
All five default branches are `main`. All 41 GitHub blob links in the five
evidence lists were checked against each repository's recursive git tree and
re-checked concurrently against `/contents/<path>?ref=main` (`.type` is `file`;
the API returns compact JSON); one transient EOF on
`supabase/agent-skills/AGENTS.md` was retried and confirmed present. No install
recipe, MCP handshake, hook or skill execution was run - every admitted entry
is `install: null`, `kind: reference`.


### 2026-12-10 candidate review

The review started 2026-12-10 23:30 CST (15:30 UTC) and ran the same evening;
CST and UTC both fall on 2026-12-10, so the scan branch name from
`date +%Y%m%d`, `checked_at` and every document date agree on 2026-12-10 with
no cross-midnight split. The base was taken from `git pull --rebase origin main`
(HEAD `7416d39`, PR #57, a 251-entry catalog). The theme came from WebSearch
over the first-party Agent Skills directory and new MCP extension work, paired
with targeted `gh api` repo lookups: filling more gaps in the vendor-official
skills corpus (GraphQL/Apollo, Firebase, Neon/Postgres, CodeRabbit review) and
adding a protocol-level client-to-server File Uploads reference.

Added, all reference-only:

- `apollo-skills` (`apollographql/skills`, `framework-best-practices`, 140
  stars, MIT): Apollo's official Agent Skills for GraphQL and Apollo tooling -
  Apollo Client, Federation, Server, Router, Kotlin/iOS, MCP server and
  GraphQL schema/operations. README, licence, AGENTS.md, both plugin
  manifests, `.mcp.json`, six SKILL.md playbooks, a Client integration
  reference and the validate-skills CI workflow were read.
- `firebase-agent-skills` (`firebase/agent-skills`, `framework-best-practices`,
  545 stars, Apache-2.0): Firebase's official Agent Skills for Web/app
  backends - Auth, Firestore, Hosting, SSR, Data Connect, AI Logic, Analytics,
  Crashlytics, Remote Config and a security-rules auditor. The canonical
  repository is `firebase/agent-skills` (the `firebase/skills` path redirects
  to it). README, licence, contributing guide, `.mcp.json`, per-agent
  marketplace manifests and six SKILL.md playbooks were read.
- `coderabbit-skills` (`coderabbitai/skills`, `engineering-skills`, 243 stars,
  MIT): CodeRabbit's official review, secure, autofix and config skills plus a
  stdio MCP connector and standalone CLI across 35+ coding agents. README,
  licence, `docs/mcp.md`, `docs/versioning.md`, four SKILL.md playbooks, the
  MCP-packaged code-review skill and the evals harness were read.
- `neon-agent-skills` (`neondatabase/agent-skills`, `framework-best-practices`,
  122 stars, Apache-2.0): Neon's official skills and multi-agent plugin packs
  for Lakebase Postgres - overview, Postgres best practices, branching,
  egress, Auth, Realtime, Object Storage, Functions, Data API and AI Gateway -
  with a scored evals harness. README, licence, AGENTS.md, contributing guide,
  plugin and MCP manifests, two agents' skills and an eval README were read.
- `mcp-upload` (`imaadkhan-tz/mcp-upload`, `mcp-ecosystem`, 3 stars,
  Apache-2.0): short-lived single-use upload tickets for MCP servers, so file
  bytes are posted over HTTPS and streamed to a backend without crossing the
  model context; Python library for the official SDK, FastMCP and SEP-2631.
  README, licence, SECURITY.md, changelog, pyproject, guide, core modules and
  adapters were read.

De-duplication: skill dumps and single-source rule syncs, generic MCP security
scanners and review harnesses, codebase-map tools, 0-star unreleased LSP
bridges and domain-specific MCP servers were skipped. `firecrawl/skills`
(ISC) was excluded - its tree is a large generic `alexandria/` research-task
dataset unrelated to Python/Web toolkits. `angular/skills` (747 stars) has no
SPDX licence and `browserbase/skills` is NOASSERTION, so both were excluded by
the licence rule; `vercel-labs/skills` is the already-catalogued `skills-cli`;
`neo`/`neondatabase` Postgres guidance overlaps the admitted Neon corpus.
The four first-party corpora and the File Uploads library use distinct
repositories not already in the catalog.

Verification: search API `stargazers_count` was used only for discovery and
was not trusted; every admitted candidate was re-queried singly with
`gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX licence, default
branch and the canonical `full_name`, once before the write and again before
the commit. All five default branches are `main`. All 63 GitHub blob links in
the five evidence lists were checked against each repository's recursive git
tree and re-checked concurrently against `/contents/<path>?ref=main`
(`.type` is `file`; unauthenticated parallel requests hit an API rate limit,
so the check was re-run with the authenticated token at lower concurrency -
63/63 present). No install recipe, MCP handshake, hook or skill execution was
run - every admitted entry is `install: null`, `kind: reference`.

### 2026-12-11 candidate review

The review started 2026-12-11 23:30 CST (15:30 UTC) and ran the same evening, so CST and UTC both fall on 2026-12-11: the scan branch name from `date +%Y%m%d`, `checked_at`, `reviewed_at` and every document date agree on 2026-12-11 with no cross-midnight split. The base was taken from `git pull --rebase origin main` (HEAD `520eac0`, PR #58, a 256-entry catalog). The theme came from WebSearch over the first-party Agent Skills directory (claudemarketplaces.com and vendor announcements for Salesforce, MongoDB, Docker, Pydantic and Elastic), followed by targeted `gh api search/repositories` queries and `org:<vendor> skills in:name` enumeration. Five first-party corpora were admitted, all reference-only:

- `pydantic-skills` (`pydantic/skills`, `python-skills`, 164 stars, MIT): Pydantic's official Logfire observability, Pydantic AI agent and data-validation plugins, including framework migration skills. README, licence, contributing guide, plugin manifests and several SKILL.md files were read; distinguished from the already-catalogued community `pydantic-ai-skills`.
- `mongodb-agent-skills` (`mongodb/agent-skills`, `framework-best-practices`, 215 stars, Apache-2.0): official MongoDB query, schema, search and stream-processing skills via hosted Atlas (OAuth) or local MCP. README, both READMEs, licence, contributing guide, MCP config, skills and QA workflow were read.
- `docker-skills` (`docker/skills`, `delivery-workflows`, 679 stars, Apache-2.0): Docker-authored skills for Dockerfile/build, Compose, `sbx` sandboxes and Docker Agents, with a generated catalog table and a discovery eval set. README, licence, changelog, AGENTS.md, catalog.yaml, plugin manifest and several SKILL.md files were read.
- `auth0-agent-skills` (`auth0/agent-skills`, `framework-best-practices`, 60 stars, Apache-2.0): official Auth0 authentication skills with activation and behavioural evals across frameworks. README, licence, changelog, AGENTS.md, architecture doc, SKILL.md and eval runner were read.
- `elastic-agent-skills` (`elastic/agent-skills`, `framework-best-practices`, 619 stars, Apache-2.0): official Elasticsearch/Kibana/Observability/Security skills covering ES|QL, index design, query optimization and search relevance. README, licence, changelog, plugin manifest and several SKILL.md files were read.

De-duplication: the first-party vendor lane already holds Google, Microsoft, AWS, Cloudflare, Gemini, Hugging Face, Stripe, Supabase, Apollo, Firebase, Neon, NestJS and CodeRabbit; the five admitted repositories are distinct and each fills a missing vendor or layer (Pydantic, MongoDB, Docker, Auth0, Elastic). `forcedotcom/sf-skills` (1,454 stars) was skipped because Salesforce Apex/Flow/LWC platform work is outside this catalog's Python/Web toolkit scope, and `databricks/databricks-agent-skills` (434 stars) has SPDX `NOASSERTION`. `hashicorp/agent-skills` (956 stars) was last pushed 2026-11-04, `pydantic`-adjacent community forks and the many skill dumps / video / SEO / design sets from the broad search were skipped as off-positioning or duplicates. Generic MCP gateways (`aegis-mcp-gateway`, `sigilrail`, `VirbiusAgent`) and skill-evaluator clones were skipped as thin or overlapping existing lanes.

Verification: search API `stargazers_count` was used only for discovery and was not trusted; every admitted candidate was re-queried singly with `gh api repos/<owner>/<repo>` for stars, `pushed_at`, SPDX licence, default branch, size and canonical `full_name`, once before the write and again before the commit. All five default branches are `main`. All 49 GitHub blob links in the five evidence lists were checked against each repository's recursive git tree (49/49 present). No install recipe, MCP handshake, plugin activation or skill execution was run: every admitted entry is `install: null`, `kind: reference`.


### 2026-12-12 candidate review

The review ran 2026-12-12 23:30-23:5x CST (15:30-15:5x UTC), so CST and UTC dates, branch `feat/catalog-daily-20261212`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `8746488` (PR #59, 261 entries). WebSearch covered recent MCP/Python tooling and official agent-skill vendors; GitHub search and organisation enumeration supplied candidates. Three reference-only entries were admitted:

- `flutter-agent-plugins` (`flutter/agent-plugins`, framework-best-practices, 3,242 stars, BSD-3-Clause): official Flutter skills, MCP configuration and rules for widget/integration tests, responsive layouts, localization, JSON serialization, routing and layered architecture, with Claude Code/Codex/Cursor manifests. README, license, contributing guide, plugin manifests, rule, generated catalog and representative SKILL.md files were read.
- `api-shadow` (`Mehdi-charfi/api-shadow`, python-toolchain, 1 star, MIT): real HTTP recording, baseline noise calibration and candidate replay with field-level diffs, CI exits and three stdio MCP tools. README, license, pyproject, server manifest, proxy/replay/diff/MCP source, tests and FastAPI Pydantic v1/v2 examples were read.
- `ghoststate` (`anonymo006/ghoststate`, python-toolchain, 0 stars, MIT): clean-worktree versus dirty-workspace test comparison with ddmin isolation of hidden files, patches, packages and environment variables, exposed by CLI and two stdio MCP tools. README, license, AGENTS.md, pyproject, snapshot/worktree/delta/MCP source, end-to-end test and demo were read.

De-duplication: `dart-lang/skills` (569 stars, BSD-3-Clause) was not added separately because `flutter/agent-plugins` already vendors its Dart skills; the Flutter UI workflows are distinct. `figma/mcp-server-guide` (2,624 stars) has no SPDX license in the GitHub API and was excluded by the established license rule. Generic gateways, agent platforms, domain-specific MCP servers, observability dashboards and rule/skill dumps were skipped as overlapping or off-positioning. `api-shadow` differs from `ajiro-api` by deriving contracts from observed traffic rather than declared routes; `ghoststate` differs from `honest-tests` and `snitch` by diagnosing hidden-state dependence rather than weak assertions.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name`, before writing and again before commit. All default branches are `main`. All 36 evidence blob links were checked against recursive git trees and authenticated `/contents?ref=main` requests (36/36 present). No package install, proxy, worktree, plugin activation, MCP handshake or agent session was run: all entries are `install: null`, `kind: reference`.


### 2026-12-15 candidate review

The review ran 2026-12-15 23:31 onward CST (15:31 onward UTC), so CST and UTC dates, branch `feat/catalog-daily-20261215`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `01fb85c` (PR #60, 264 entries). WebSearch located the first-party vendor-skill wave (Sentry, Prisma, Convex) and tool-backed design/gate projects; `gh api search/repositories` and single-repo lookups supplied and verified candidates. Five reference-only entries were admitted:

- `sentry-skills` (`getsentry/skills`, framework-best-practices, 1,249 stars, Apache-2.0): official Sentry engineering skills — Django access/performance review, GHA security review, code review and AGENTS.md authoring. README, license, plugin manifest and representative SKILL.md files were read.
- `prisma-skills` (`prisma/skills`, framework-best-practices, 87 stars, MIT): official Prisma ORM 7 / Postgres / Compute CLI, migration, upgrade and setup skills. README, license, AGENTS.md and representative SKILL.md files were read.
- `convex-agent-skills` (`convex/agent-skills`, framework-best-practices, 70 stars, Apache-2.0): official Convex backend workflow skills with a generated manifest and manifest test. README, license, AGENTS.md and representative SKILL.md files were read.
- `unprompted` (`mocasus/unprompted`, engineering-skills, 733 stars, MIT): web design direction protocol with 67 deterministic checks, an evidence gate and auto-fixer, a six-tool MCP server and Tailwind/shadcn exporters. README, GUIDE, MCP server, server manifest and representative skill/evidence scripts were read.
- `deterministic-agent-gates` (`Fidevora/deterministic-agent-gates`, engineering-skills, 1 star, MIT): three skills paired with 13 zero-dependency Python verification gates, JSON receipts and SARIF 2.1.0 reconciliation, each with offline tests. README, contributing guide and representative gate scripts were read.

De-duplication: `openai/plugins` (license NONE), `clerk/skills` (NONE), `angular/skills` (NONE), `better-auth/skills` (NONE and pushed 2026-10-19) and `vintasoftware/django-ai-plugins` (NONE and pushed 2026-07-23) were excluded by the license/activity rule. `vercel-labs/agent-skills` (NONE), `NVIDIA/skills` (Physical AI/robotics/CUDA, off-positioning), `KaelLee335/agent-evaluation-platform` (overlaps `eval-view`/`waza`/`verdict-qa` agent-eval lane) and `csa7mdm/a2a-gateway` (A2A gateway, off-positioning) were skipped. `unprompted` is distinct from `anti-slop` and `ui-ux-pro-max` by adding deterministic verification and auto-fix; `deterministic-agent-gates` is distinct from `rulebench` and `ctxray` by making rule compliance mechanically falsifiable with stdlib gates. Topic searches returned mostly 0-star generated dumps, which were skipped.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`; `get-convex/agent-skills` resolves to canonical full name `convex/agent-skills`, which is what the catalog records. All 49 evidence blob links were checked against recursive git trees and authenticated `/contents?ref=main` requests (49/49 present). No package install, plugin activation, MCP handshake, browser audit or agent session was run: all entries are `install: null`, `kind: reference`.

### 2026-12-16 candidate review

The review ran 2026-12-16 23:30 onward CST (15:30 onward UTC), so CST and UTC dates, branch `feat/catalog-daily-20261216`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `a6e14d9` (PR #62, 269 entries). WebSearch hit the skills.sh/official directory listing third-party vendor skill repos; organisation enumeration and `gh api repos/...` single lookups confirmed candidates. Five reference-only first-party entries were admitted, all in framework-best-practices:

- `datadog-skills` (`datadog-labs/agent-skills`, 189 stars, MIT): official Datadog skills for APM, logs, monitors, audit, browser SDK, agent observability and MCP connection. README, license, plugin/marketplace manifests and representative SKILL.md files were read.
- `clickhouse-skills` (`ClickHouse/agent-skills`, 584 stars, Apache-2.0): official ClickHouse/Cloud skills for schema design, queries, chdb, the JS/Node client and ClickStack OTel. README, license, AGENTS.md, plugin manifests and representative SKILL.md files were read.
- `langfuse-skills` (`langfuse/skills`, 359 stars, MIT): official Langfuse LLM-engineering skills for tracing, prompts, datasets, evaluation and platform migration, with Claude/Codex/Cursor plugin manifests. README, license, AGENTS.md, CLAUDE.md, contributing guide and both SKILL.md files were read.
- `dbt-agent-skills` (`dbt-labs/dbt-agent-skills`, 792 stars, Apache-2.0): official dbt skills for analytics engineering, semantic layer, dbt Mesh, MCP setup and dbt Core to v2 migration, in a nested plugin layout. README, license, contributing guide, marketplaces and representative SKILL.md files were read.
- `astronomer-agents` (`astronomer/agents`, 469 stars, Apache-2.0): official Astronomer Airflow MCP server plus 35 skills for DAG authoring/debugging/testing, Airflow 2-to-3 migration, SDK tasks, lineage and Astro deployments. README, license, AGENTS.md, contributing guide, plugin manifests and representative SKILL.md files were read.

De-duplication: `PostHog/skills` is an internal customer-success/sales repo not aimed at Python/web development; `streamlit/agent-skills` (pushed 2026-07-23), `redis/agent-skills` (2026-11-05), `temporalio/skill-temporal-developer` (2026-11-24), `semgrep/skills` (NOASSERTION) and `Automattic/agent-skills` (license NONE, pushed 2026-02-01) were excluded by the license/activity rule. `sveltejs/ai-tools`, `resend/resend-skills`, `pulumi/agent-skills` and `webflow/webflow-skills` were legitimate but held as runners-up to keep the batch focused and the Python/web-development relevance high. WebSearch results on MCP lint/regression (`mcp-lint`, `regrip`, `mcp-eval-gate`) overlap the admitted `mcp-assert`/`mcp-spy`/`mcp-attest`/`mcp-doctor` lanes and were skipped. The five admitted corpora are each first-party and domain-distinct: observability tooling, OLAP database, LLM evaluation platform, analytics transformation and workflow orchestration.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. All 58 evidence blob links were checked against recursive git trees and authenticated `/contents?ref=main` requests (57/58 first pass; the one miss was a wrong path `dd-software-delivery/SKILL.md`, corrected to `dd-software-delivery/triage-flaky-test/SKILL.md` and re-verified). No package install, plugin activation, MCP handshake or agent session was run: all entries are `install: null`, `kind: reference`.

### 2026-12-17 candidate review

The review ran 2026-12-17 23:30 onward CST (15:30 onward UTC), so CST and UTC dates, branch `feat/catalog-daily-20261217`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `0d21416` (PR #63, 274 entries). WebSearch located recently active official agent-skill corpora and new MCP/LSP projects; GitHub search, the skills.sh/official directory and single-repository API lookups supplied and verified candidates. Five reference-only first-party entries were admitted, all in framework-best-practices:

- `netlify-skills` (`netlify/context-and-tools`, 63 stars, MIT): 16 versioned Netlify skills for Functions, Edge Functions, Blobs, Postgres, image CDN, forms, caching, deployment, access control, remote agent runs and MCP authoring, with generated multi-agent adapters and SHA-256 manifest checks. README, license, plugin/marketplace manifests, Codex routing, package manifest and representative SKILL.md files were read.
- `sanity-agent-toolkit` (`sanity-io/agent-toolkit`, 205 stars, MIT): Sanity MCP server plus 12 skills for content modeling, GROQ, Portable Text, SEO/AEO, experimentation, Studio performance and v7 migration, with Claude Code/Codex/Cursor plugins. README, license, AGENTS.md, MCP/plugin manifests and representative SKILL.md files were read.
- `svelte-ai-tools` (`sveltejs/ai-tools`, 353 stars, MIT): official Svelte MCP server with current documentation retrieval, static-analysis autofixer and playground links, plus skills, subagents and multi-agent plugins. README, license, overview, MCP setup/tools, skills documentation, package manifests and representative SKILL.md/plugin files were read.
- `contentful-skills` (`contentful/skills`, 44 stars, MIT): 10 Contentful skills for API selection, Next.js, migrations, offline environment analysis, App Framework apps, personalization, Channels/Destinations and content bindings, plus hosted and local MCP configuration. README, license, AGENTS.md, plugin manifests and representative SKILL.md files were read.
- `expo-skills` (`expo/skills`, 4,416 stars, MIT): official Expo/EAS skills for Router, native UI, data fetching, web-to-native and brownfield migration, SDK upgrades, builds, hosting, workflows, OTA updates and simulators, with Expo MCP configuration. README, license, AGENTS.md, marketplace/plugin/MCP manifests and representative SKILL.md files were read.

De-duplication: `vercel-labs/agent-skills` (36,038 stars) has no SPDX license, `medusajs/medusa-agent-skills` has no SPDX license, `WordPress/agent-skills` is NOASSERTION and `denoland/skills` was last pushed 2026-07-29, so all were excluded by the license/activity rule. `nuxt/ui` is a UI library rather than an agent toolkit, and `Shopify/Shopify-AI-Toolkit` remained a runner-up to keep this batch focused on general Web delivery, content platforms, Svelte and Expo. `bug-ops/mcpls` and `LoganBresnahan/pharos-mcp` are already catalogued; `crepererum-oss/common-sense-coder` repeats the generic LSP-bridge lane, while `xerj-org/xerj`, `Gentleman-Programming/engram` and codebase-memory/search projects overlap existing code-index or memory entries. Broad MCP searches also returned video, browser, platform-specific and agent-framework projects outside this pass's Python/Web toolkit focus. The five admitted repositories are first-party and domain-distinct; Sanity and Contentful are separate CMS platforms with different Studio/API/App Framework workflows, not duplicate entries.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing. All default branches are `main`; `box/box-for-ai` resolves to canonical `box/skills` but was not admitted. All 59 evidence blob links were checked against recursive git trees and authenticated `/contents?ref=main` requests (59/59 present). No package install, plugin activation, MCP handshake or agent session was run: all entries are `install: null`, `kind: reference`.

### 2026-12-18 candidate review

The review ran 2026-12-18 23:30 onward CST (15:30 onward UTC); at the time of writing both clocks were still 2026-12-18, so branch `feat/catalog-daily-20261218`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `d4f6f4c` (PR #64, 279 entries). WebSearch located recently active official vendor skill corpora and agent-lint tooling; `gh api search/repositories` organisation enumeration and single-repository lookups supplied and confirmed candidates. Five reference-only entries were admitted, four in framework-best-practices and one in engineering-rules:

- `resend-skills` (`resend/resend-skills`, 224 stars, MIT): first-party email skills for the Resend API, secure agent inbox, CLI, React Email and deliverability, with an OAuth-hosted MCP server and multi-agent plugin manifests. README, license, AGENTS.md, plugin/marketplace manifests and all five SKILL.md files were read.
- `pulumi-agent-skills` (`pulumi/agent-skills`, 85 stars, Apache-2.0): 21 first-party infrastructure-as-code skills in migration/secrets/package-maintenance/automation groups with Claude/Codex/Cursor/Gemini plugins. README, license, AGENTS.md, manifests and representative SKILL.md files were read.
- `grafana-skills` (`grafana/skills`, 342 stars, Apache-2.0): 54 first-party skills for the LGTM observability stack with validated marketplace manifests and a lint-skills CI workflow. README, license, AGENTS.md and representative SKILL.md files were read.
- `box-skills` (`box/skills`, 12 stars, MIT): 28 first-party enterprise-content skills including SDK/MCP development, integration best practice and vertical workflows, with five plugin manifests and a portable rule. README, license, manifests, `rules/box.md` and representative SKILL.md files were read.
- `outtrue` (`jakubkrehel/outtrue`, 321 stars, MIT): an 81-rule Oxlint/ESLint preset for accessible, consistent AI-generated Web UIs across JSX/Tailwind/Svelte/Vue/Astro, shipping CLAUDE.md/AGENTS.md for agent use. README, license, option guide and all four config presets were read.

De-duplication: WebSearch and search-API results were discovery-only. `athola/claude-night-market` (361 stars, MIT) was excluded as a very large plugin marketplace/skill dump that overlaps existing skill-ecosystem and rule-lane entries. `michellepellon/skillmark` (push 2026-06-16), `serpapi/skills` (push 2026-07-09) and `duckdb/duckdb-skills` (push 2026-11-17) were excluded by the activity window. `PostHog/skills` was judged an internal customer-success/sales corpus, outside the Python/Web-development focus. MCP regression/contract and skill-quality probes (`saiprasadveluru139/mcp-contract-tester`, `mikaozhao-dot/hardfence`, `Suneeth12/eval-gate`, `scyang13/evalgate`, `aoodiakdiro0001-ops/skilljudgebaran`, `skillland-io/skill-validator`) overlap the admitted `mcp-assert`/`mcp-spy`/`mcp-attest`/`mcp-doctor`, `eval-view`, `skillevaluator`, `skillsaw`/`SkillSpector` and `agentcheck` lanes. Zero-star LSP/debugging prototypes (`1155dosilicon/anvil-unix`, `lcjanke2020/py-debug-mcp`) and NOASSERTION bridges (`Gorachand22/ai-mcp-bridge`) were skipped. The four framework corpora are first-party and domain-distinct (email delivery, infrastructure-as-code, observability, enterprise content); `outtrue` is a distinct deterministic Web-UI rule lane.

Verification: each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main` and all canonical names match. Across the five entries, 75 evidence blob links (API + README/license/AGENTS.md + plugin/skill config files) were checked against recursive git trees; all were present. `box/skills` uses `.codex-plugin/README.md` because that repo has no `.codex-plugin/plugin.json`. No package install, plugin activation, MCP handshake or agent session was run: all entries are `install: null`, `kind: reference`.


### 2026-12-19 candidate review

The review ran 2026-12-19 23:30 onward CST (15:30 onward UTC); both clocks still read 2026-12-19 at the time of writing, so branch `feat/catalog-daily-20261219`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `b36f13a` (PR #65, 284 entries). WebSearch identified the mid-December MCP/vendor wave (Python SDK 2.4.0, Agent Plugins 1.1, Cypress Cloud MCP, MongoDB MCP) and `gh api search/repositories` plus single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `cypress-skills` (`cypress-io/ai-toolkit`, framework-best-practices, 50 stars, MIT): first-party Cypress test-authoring, docs, explain, TAP, Cloud CLI and Cloud MCP skills with Claude/Cursor/OpenAI manifests and a Cypress Cloud MCP server. README, license, contributing guide, plugin manifests and all six SKILL.md files were read.
- `mongodb-mcp` (`mongodb-js/mongodb-mcp-server`, mcp-ecosystem, 1,173 stars, Apache-2.0): official MongoDB MCP server for databases and Atlas clusters with hosted-OAuth and local agent plugins, read-only/confirmation modes, MCPB packaging and a v3 migration skill. README, license, contributing guide, library guide, server entry points and tool index were read.
- `fast-anything` (`EL4CTEO/fast-anything`, python-toolchain, 7,933 stars, Apache-2.0): agent-driven performance workbench that profiles a command, tests a fix in a private copy and reports diff/time saved/memory cost through a CLI, MCP server and four skills, with a real Python backend (`fa-lang-python`, pytest hooks, sitecustomize harness). README, dual licenses, changelog, architecture/language/benchmark/validation docs, MCP source and skill files were read.
- `browser-pilot` (`kasonye/browser-pilot`, delivery-workflows, 166 stars, MIT): driver-free browser QA engine on Chromium CDP and Firefox WebDriver BiDi with a lean six-tool MCP server, Observe/Act/Verify loop, four-way perception fusion and a NO_EFFECT click verifier. README, license, MCP/skill-installer interfaces, CDP/BiDi bridges, hit-test, perception and telemetry sources and benchmark tests were read.
- `indra` (`dmdhrumilmistry/indra`, security-tooling, 45 stars, MIT): multi-agent security review harness with a 19-class vulnerability knowledge base, proof-of-concept verification, SARIF/JSON reporting, blue-team skills and optional graph-memory/SIEM console. README, license, changelog, AGENTS.md/CLAUDE.md, marketplace manifest, router skill and architecture/attack-surface/autopilot/pr-review docs were read.

De-duplication: `modelcontextprotocol/python-sdk`, `github/github-mcp-server`, `ChromeDevTools/chrome-devtools-mcp` and `vercel-labs/*` are already catalogued. `agentplugins/agent-plugins-spec` (1,535 stars, portable hooks spec) has SPDX NOASSERTION and was excluded by the license rule, as were `getsentry/toolkit` (NOASSERTION), `excalidraw/excalidraw-mcp` (no SPDX, pushed 2026-03-24), `angular/skills` and `figma/mcp-server-guide` (no SPDX), and `vercel-labs/agent-skills` (no SPDX). `alint-dev/alint` overlaps `ratchet` by compiling AGENTS.md/SKILL.md into lint rules; `kiselas/testence` and `totigm/humanjs` overlap `playwright-e2e`/`browser-pilot`; `foster-oss/foster` overlaps `pkgtruth`; `vstorm-co/production-stack-skills` was last pushed 2026-04-16 and the channel is already covered by `python-dev-skills` and framework corpora; `hashicorp/agent-skills` was last pushed 2026-11-04. The five admitted entries are domain-distinct and each has a clear license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. Across the five entries, 72 evidence blob links (API + README/license/AGENTS.md + plugin/skill/config/source files) were checked against recursive git trees and authenticated `/contents?ref=main` requests (72/72 present). No package install, plugin activation, MCP handshake, browser session or security scan was run: all entries are `install: null`, `kind: reference`.


### 2026-12-20 candidate review

The review ran 2026-12-20 23:30 onward CST (15:30 onward UTC); both clocks still read 2026-12-20 at the time of writing, so branch `feat/catalog-daily-20261220`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `9dfb2ca` (PR #68, 289 entries). WebSearch (MCP Python SDK 2.4.0 / Agent Skills 1.1 / December agent-tool wave) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted:

- `nanolize` (`NVlabs/nanolize`, framework-best-practices, 1,540 stars, Apache-2.0): agent skill that rewrites any repository into a compact nano version while preserving chosen behaviours, with an always-on lean-coding skill, a headless MCP config, Codex/Claude/Antigravity/Pi plugins, a Python package and an arXiv technical report. README, license, AGENTS.md, SECURITY.md, manuals, plugin/MCP manifests and nanolize/simplify-code SKILL.md files were read.
- `saidso` (`saidso-tool/saidso`, engineering-skills, 1 star, Apache-2.0): local Rust hook for Claude Code/Codex/Copilot/Cursor that deterministically flags an agent hiding failed tests, skipping hooks, editing tests or running destructive commands, backed by a hand-labelled research corpus and a Claude Code plugin/action. README, dual licenses, action, hook/rules sources and research docs were read.
- `python-pro` (`venvk/python-pro`, python-toolchain, 1 star, MIT): local Python 3.11+ toolchain - 50 MCP tools, an LSP server and a Claude Code review skill - enforcing strict types, SOLID design, safe concurrency and lean dependencies on every edit with no model call, plus six review agents and a CLI. README, license, LSP/plugin manifests, review skill, agents and CLI sources were read.
- `pycodemode` (`cpadlab/pycodemode`, mcp-ecosystem, 0 stars, MIT): Python Code Mode that converts any MCP server's tools into a typed, importable Python module and runs model-generated code in three interchangeable isolated executors (in-process, Monty, confined CPython). README, license, changelog, converter/runtime sources, examples and test modules were read.
- `octoflow-gate` (`DavidSiegl/octoflow-gate`, python-toolchain, 1 star, Apache-2.0): single-binary, diff-scoped quality gate for Python/Rust/Go changes checking linters, tests, diff coverage, complexity and weakened tests/mutants, emitting GATE: OK/ERROR plus JSON. README, dual licenses, AGENTS.md/CLAUDE.md, quality-gate/ADR docs, CI scripts and change/coverage/test-check sources were read.

De-duplication: `addyosmani/agent-skills`, `trailofbits/skills`, `ChromeDevTools/chrome-devtools-mcp`, `signet` and `vercel-labs/agent-skills` are already catalogued (the last also has no SPDX). First-party directory hits were mostly outside the activity window (`serpapi/skills` 2026-07-09, `duckdb/duckdb-skills` 2026-11-17, `MiniMax-AI/skills` 2026-11-10) or lacked a clear SPDX (`browserbase/skills`, `angular/skills`, `openai/skills`, `figma/skills`); `PostHog/skills` is an internal customer-success corpus outside the Python/Web-development focus. Skill/MCP security scanners (`spellwarden-ai/spellwarden`, `dhruvil-codes/airgap`, `xuange-hu/skillvet`, `echtlucky/airlock`) overlap the admitted `skillspector`/`skillsaw`/`agentcheck`/`agentic-radar` lanes; agent-eval/replay harnesses (`xangy/agent_evaluation`, `Hky0826/eval-forge`, `aidless/trace-replay`, `G3need/replaygraph`) overlap `eval-view`/`mcp-assert`/`mcp-spy`; quality-gate clones (`miit-daga/claude-code-quality`, `seanreed1111/claude-plugins-for-python-devs`) overlap `lean-verify`/`octoflow-gate`. `RinDig/icm-architect` (14,092 stars, MIT) was last pushed 2026-10-24, outside the window. Low-signal 0-star marketplace/plugin dumps and domain-off MCP/design skills were skipped. The five admitted entries are domain-distinct, each with a clear license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. Across the five entries, 84 evidence blob links (API + README/license/AGENTS.md + plugin/skill/config/source files) were checked against recursive git trees; all were present (one initial `saidso` research path was corrected from `docs/research/checks/test-edits.md` to `docs/research/checks/aidev/test-edits.md`). No package install, plugin activation, MCP/LSP handshake, hook run or gate run was performed: all entries are `install: null`, `kind: reference`.


### 2026-12-21 candidate review

The review ran 2026-12-21 23:30 onward CST (15:30 onward UTC); both clocks still read 2026-12-21 at the time of writing, so branch `feat/catalog-daily-20261221`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `85112bd` (PR #69, 294 entries). WebSearch (December MCP/Skills updates, `agent-lsp` 0.29, `mcp-debugger` 0.27.1, Cloudflare's vulnerability-harness blog) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `pyvoyant` (`matejo-dev/PyVoyant`, python-toolchain, 0 stars, MIT): MCP server that diagnoses a running or hung Python process non-stoppingly - py-spy thread stacks, CPython 3.14 asyncio task graphs and `sys.remote_exec` line probes capturing locals before a line without pausing threads - plus an opt-in debugpy debugger. README, license, changelog, contributing/security docs, tool contract, pyproject and server/stacks/tasks/probes/DAP sources were read.
- `keelpin` (`rad-ox/keelpin`, python-toolchain, 0 stars, MIT): consumer-owned behavioral lockfile that replays Python (pip) and Node (npm) upgrades in clean scratch environments, flags relied-on behavior that silently changed and tests whether compatibility workarounds can be retired, shipped as an Agent Skill, stdlib-only CLI, GitHub Action, JSON schemas and a real-PyPI-corpus eval. README, license, editions, changelog, semantics reference, SKILL.md, schema and comparison source were read.
- `cloudflare-security-audit` (`cloudflare/security-audit-skill`, security-tooling, 89,344 stars, MIT): Cloudflare's official single-repo skill that seeded its fleet-wide vulnerability-harness, auditing a whole codebase, reviewing each CI change against that audit and optionally running isolated agents that reproduce findings in a sandbox with independent verification. README, license, contributing/security docs, SKILL.md, threat-model/diff-review/validation/attack-class references and bench/containers docs were read.
- `qdrant-skills` (`qdrant/skills`, framework-best-practices, 276 stars, Apache-2.0): Qdrant's first-party vector-search corpus covering scaling, performance, search relevance, monitoring, sizing, deployment and version/model migration across languages, with Claude plugin manifests, AGENTS.md and a SCORING.md eval method. README, license, AGENTS.md, SCORING.md, plugin manifest, representative SKILL.md files and validate-skills script were read.
- `pinecone-skills` (`pinecone-io/skills`, framework-best-practices, 17 stars, MIT): Pinecone's compact first-party Agent Skills library for the assistant, CLI, docs lookup, full-text search, MCP integration, help and n8n across agentic IDEs. README, license, CLAUDE.md and all seven SKILL.md files were read.

De-duplication: `agent-lsp`, `mcpls`, `mcp-debugger`, `pycodemode`, `pydantic-skills` and `supabase-agent-skills` are already catalogued. `py-debug-mcp` (DAP-over-MCP, no clear SPDX/on hold), `okproof/okproof` (criterion-by-criterion proof, overlaps `verdict-qa`/`briefcheck`), `NikosLefakis/apodix` and `assert-guard` clones (weakened-test detection, overlaps `honest-tests`/`snitch`/`octoflow-gate`), `evalvcr/evalvcr` (MCP VCR cassette replay, overlaps `mcp-spy`/`aimock`) and `aileron-tech/wingbox` (codebase map, overlaps `chunkhound`/`graphify`/`symbolhop`) were judged lane overlaps and skipped. `cloudflare/security-audit-skill` is distinct from `cloudflare/skills` (the Workers/Agents SDK corpus) - a different repository and a security-audit workflow, so no duplicate. First-party directories (`figma`, `webflow`, `neo4j`, `laravel`, `remix-run`, `drizzle-team`) had no `skills` repo or lacked a clear SPDX; `pinecone-io/skills` and `qdrant/skills` are different vendors with different scopes (compact CLI/assistant/MCP set vs. larger operations/performance/migration corpus), so both were admitted. The five admitted entries are domain-distinct, each with a clear license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (one query returned an extreme 89,342 for `cloudflare/security-audit-skill`); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. Across the five entries, 57 evidence blob links (API + README/license/docs + skill/config/source files) were checked against recursive git trees; all were present. No package install, plugin activation, MCP handshake, process attach, upgrade replay or security scan was run: all entries are `install: null`, `kind: reference`.


### 2026-12-22 candidate review

The review ran 2026-12-22 23:30 onward CST (15:30 onward UTC); both clocks still read 2026-12-22 at the time of writing, so branch `feat/catalog-daily-20261222`, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `2021363` (PR #70, 299 entries). WebSearch (December MCP/Skills releases, MCP Python SDK 2.4.0, Skills over MCP GA, SpannerCG) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `spannercg` (`cloudspannerecosystem/spannercg`, mcp-ecosystem, 2,000 stars, MIT): Google Cloud's open-source code-graph indexer and MCP server that publishes a CI-maintained, SCIP-aware graph to a shared Spanner instance (or local Spanner Omni), with Claude Code, Codex, Antigravity and Gemini CLI plugins and skills. README, license, contributing/changelog docs, plugin manifests, rules/AGENTS.md, setup/usage skills, MCP tools/instructions and Spanner schema were read.
- `pdd-kit` (`githubnext/pdd-kit`, engineering-skills, 802 stars, MIT): GitHub Next's Proof-Driven Development kit giving coding agents skills, a `pdd-kit` MCP command and CI hooks to turn approved rules into in-place proofs checked by pinned Lean, Verus, LemmaScript, Pulse and Gobra backends, with TLA+ for protocol models. README, license, contributing/security docs, AGENTS.md/CLAUDE.md, Claude plugin manifest, MCP config, hooks and pdd-plan/pdd-prove/pdd-ship/lemmascript-typescript skills were read.
- `tear` (`anomalyco/tear`, delivery-workflows, 2,196 stars, MIT): deterministic simulation and model-based testing toolkit with an Agent Skill (`skills/tear/SKILL.md`) that drives real apps through thousands of action orders to expose concurrency, state and protocol bugs, with TypeScript/Node, browser, Cloudflare, Kotlin and Swift hosts. README, license, AGENTS.md, determinism/principles docs, skill index, CLI skill command, PBT README and npm manifests were read.
- `rhinotape` (`Hoaiduc195/rhinotape`, python-toolchain, 8 stars, MIT): Python 3.10+ httpx-based pytest toolkit that records LLM HTTP and SSE traffic to cassettes and replays it offline with deterministic assertions, cassette lineage/encryption and an MCP surface. README, license, contributing/changelog docs, pyproject/action, pytest plugin, MCP modules, agent memory and pytest example were read.
- `fastapi-bugbench` (`Harit117/fastapi-bugbench`, python-toolchain, 7 stars, MIT): benchmark for AI agents debugging and fixing 14 bugs in a live Dockerized FastAPI/PostgreSQL/Redis system, accepting Python classes or any MCP-speaking agent and regrading submitted patches in CI. README, license, submitting guide, pyproject, agent API, MCP bridge, grader, tasks, submissions, leaderboard, compose file and example agents were read.

De-duplication: `github/github-mcp-server`, `modelcontextprotocol/python-sdk`, `vercel-labs/agent-skills` and `wakeshift/server` are already catalogued (SEP-2640/3415 extensions from the December release wave were checked against the existing `ext-skills`, `ext-events`, `mcp-upload`, `skillcourier` and `wakeshift` lanes). `vercel/vercel-plugin` (NOASSERTION) and `agentplugins/agent-plugins-spec` (NOASSERTION) were excluded despite high stars and active pushes; `facebookresearch/code-proof` is also NOASSERTION. `DeadInternetStudios/100x-engineer-skill` (8,979 stars, MIT) overlaps `pdd-kit`/`lean-verify`'s formal-verification lane and was skipped in favour of the first-party GitHub Next kit. `cel-expr/skills` (8 stars, Apache-2.0) was judged too narrow (Jetski/Gemini Coder CEL policy rules), `fike/uirapia` (5 stars, Apache-2.0) fell under the existing scanner-aggregator exclusion despite its MCP/LSP surface, and `mithilpillai10/mora` (3 stars, Apache-2.0) overlapped `mcp-attest`/`lockward`/`mcp-spy`. `xsoway/auto-api-test-harness`, `NHTanvir/agent-ci-regression`, `rumpl/gh-events` and `pacnpal/svelte-lsp-as-mcp` (0 stars) were held back as lane overlaps or under-substantiated. The five admitted entries are domain-distinct, each with a clear license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. Default branches are `main` for `spannercg`, `pdd-kit` and `fastapi-bugbench`, `dev` for `tear` and `master` for `rhinotape`; evidence links use those exact refs. Across the five entries, 67 evidence blob links (API + README/license/docs + plugin/skill/config/source files) were checked against recursive git trees and authenticated `/contents?ref=` requests; all were present. No package install, plugin activation, MCP handshake, Spanner instance, prover, Docker stack or test run was performed: all entries are `install: null`, `kind: reference`.


### 2026-12-23 candidate review

The review ran 2026-12-23 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261223`; both clocks still read 2026-12-23 when entries were written, so branch, `checked_at` and all document dates agree. Base: `git pull --rebase origin main` at `a96aba9` (PR #73, 304 entries). WebSearch (December 2026 MCP/Skills releases, official skills directories, Agent Plugins 1.1 portable hooks, MCP server skills GA) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `quantum-safe` (`DrCintas/quantum-safe`, security-tooling, 333 stars, MIT): Agent Skill that inventories weak cryptography, migrates a codebase to hybrid post-quantum algorithms with verified tests and TLS handshakes, and writes durable rules into CLAUDE.md/AGENTS.md. README, license and representative skill/source/test files were read.
- `greenlight` (`JaviCKP/greenlight`, python-toolchain, 20 stars, MIT): Zero-dependency Python CI critical-path profiler, test-suite speed auditor and anti-cheat guardrail shipped as a CLI, GitHub Action and multi-agent skills with a real-time hook. README, license and representative skill/source/test files were read.
- `rigdiff` (`Sabdikay/rigdiff`, engineering-rules, 0 stars, Apache-2.0): Local CLI that fingerprints AGENTS.md and other coding-agent setup files across Git commits and pairs Claude Code/Codex hooks with recorded sessions to attribute behavior changes. README, license and representative skill/source/test files were read.
- `delete-claude-code` (`Carm1ne6/delete-claude-code`, engineering-rules, 12 stars, MIT): Python migrator that ports a Claude Code setup (CLAUDE.md, rules, skills, commands, subagents, hooks, MCP and permissions) to Codex, Antigravity or Grok Bot with a dry-run plan and byte-exact undo. README, license and representative skill/source/test files were read.
- `uxe-skills` (`sidhanshumonga/uxe-skills`, framework-best-practices, 11 stars, MIT): Eight Web UI Agent Skills and Claude Code plugins for motion, states, forms, accessibility, optimistic UI, microcopy and haptics, each paired with deterministic lint hooks and self-check scripts. README, license and representative skill/source/test files were read.

De-duplication: already-catalogued repositories and lanes were excluded first. `sahenjp/mekiki` (184 stars, MIT) overlaps `pkgtruth` at the anti-slopsquatting/install-hook layer; `NHTanvir/mcp-security-scan` (22 stars, MIT) overlaps `mcp-doctor`, `agentcheck` and `lockward`; `Andrea010725/tokendiet` (76 stars, MIT) overlaps `prefix-cache-audit`, `kikimimi` and `context-inspector`; `0xBreadguy/onefold` and `TranNhatPhi/ptechstack` overlap single-source rule fan-out / progressive-disclosure rule engines; `ArjanCodes/agent-baseline` (21 stars, MIT) and `ZeeMaicee/project-blueprint` (130 stars, MIT) were held back as general workflow/blueprint skill packs; `boracomet/go-anything` (541 stars, MIT) was deferred as a large language-migration monorepo overlapping `nanolize`; `adam0307a/freemux` (195 stars, MIT) is a multi-CLI orchestration TUI, and Antigravity-specific MCP App plugins were excluded as platform-specific; `facebookresearch/code-proof` and `vercel/vercel-plugin` are NOASSERTION. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. Across the five entries, 67 evidence URLs (5 API + 62 blob links) were checked against recursive git trees; all were present. No package install, plugin activation, scanner run, CI audit, config migration or UI lint was performed: all entries are `install: null`, `kind: reference`.


### 2026-12-24 candidate review

The review ran 2026-12-24 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261224`; if the clock crosses midnight before commit, `checked_at`, `reviewed_at` and all document dates stay 2026-12-24 while the branch name follows `date +%Y%m%d` at creation. Base: `git pull --rebase origin main` at `20b3d92` (PR #74, 309 entries). WebSearch (December 2026 MCP/Skills updates and agent-tooling aggregators) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across four lanes:

- `skillreach` (`Gabzkk/skillreach`, security-tooling, 3 stars, MIT, created 2026-12-07, pushed 2026-12-24): Reachability-ranked security audit for installed AI agent skills: build a call graph from SKILL.md entrypoints and rank dependency CVEs, shell sink calls and credential exfiltration by whether untrusted input can actually reach them. README, license and representative source/test/config files were read.
- `agentaudit` (`abdelrahmanwesamgad/agentaudit`, security-tooling, 244 stars, MIT, created 2026-12-21, pushed 2026-12-24): Read-only, zero-dependency Rust scanner that inspects a cloned repository before you open it in VS Code, Cursor or an AI coding agent for hidden auto-run tasks, disguised malware, hooks, risky MCP servers, agent permissions and exposed keys. README, license and representative source/test/config files were read.
- `copilot-hook-broker` (`lhelwerd/copilot-hook-broker`, lsp-bridge, 0 stars, MIT, created 2026-12-23, pushed 2026-12-23): Per-session broker that keeps language servers (LSP) and MCP servers alive between short-lived GitHub Copilot CLI hook processes, returning live diagnostics right after the agent edits a file. README, license and representative source/test/config files were read.
- `modulator` (`PathGuided/modulator`, engineering-skills, 157 stars, Apache-2.0, created 2026-12-20, pushed 2026-12-24): Event-driven runtime rules, completion gates and isolated review for coding agents: hook into the agent loop to intervene only when a triggering tool event occurs, with zero mid-session tokens on healthy turns. README, license and representative source/test/config files were read.
- `anyface` (`Tejo0507/anyface`, python-toolchain, 16 stars, MIT, created 2026-12-08, pushed 2026-12-20): Turn one type-hinted Python function into four interfaces at once - CLI, web form, REST API with OpenAPI docs and an MCP server - with JSON schemas derived from the same annotations. README, license and representative source/test/config files were read.

De-duplication: already-catalogued repositories and lanes were excluded first. `Apeiron01/p25-verify` (10 stars, Apache-2.0) was held back as a frozen-test counterpart to the existing `snitch`, `greenlight` and `octoflow-gate` test-integrity lane; `metopq/skill-audit` (1 star, MIT), `Sh0oya/agent-stack-lint` (3 stars, MIT) and `nopeakbar/agent-skill-auditor` (1 star, MIT) overlap `skillspector`, `skillsaw`, `codex-config-doctor`, `rulebook` and `agentcheck`; `fournarin/ctx-burn` (5 stars, MIT) overlaps `context-inspector`, `ctxray` and `cache-maxxing`; `verosecurity/agent-security-plugins` (9 stars, Apache-2.0), `OpenNovaryn/AgentGuard` and `amakshofficial/sentinel-skills` are general security-plugin/skill packs overlapping `agentcheck`/`skillspector`/`indra`; `mithilpillai10/mora` (3 stars, Apache-2.0) overlaps `mcp-attest`, `lockward` and `mcp-spy`; `Harrypatria/senior-fde` (138 stars, MIT) and `ZeeMaicee/project-blueprint` (131 stars, MIT) are broad spec/blueprint skill packs; `bytedance/OpsHarness` (15 stars, MIT) is SRE incident RCA rather than Python/Web code development; `guerraggc/oss-release-auditor` (2 stars, MIT) is a 4-blob prototype; `1155dosilicon/anvil-unix` (0 stars) and `4sakenme/NuxCode` (3 stars) were held back as under-substantiated LSP/MCP claims, and NOASSERTION repositories were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. Across the five entries, 78 blob evidence links (plus 5 API URLs) were checked against recursive git trees; all were present. No package install, plugin activation, scanner run, LSP/MCP handshake or A/B evaluation was performed: all entries are `install: null`, `kind: reference`.

### 2026-12-25 candidate review

The review ran 2026-12-25 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261225`; checked_at, reviewed_at and all document dates are 2026-12-25. Base: `git pull --rebase origin main` at `535ffe8` (PR #75, 314 entries). WebSearch (December 2026 MCP/Skills/Agent Plugins news) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `mcpfs` (`openai/mcpfs`, mcp-ecosystem, 4246 stars, Apache-2.0, created see upstream, pushed 2026-12-01): OpenAI's developer demo that mounts one or more MCP servers as a read-only filesystem over FUSE or virtio-fs, exposing resources, skills and runnable tools as Unix files and shell commands. README, license and representative source/test/config files were read.
- `shift` (`chen9965/shift`, delivery-workflows, 1425 stars, MIT, created see upstream, pushed 2026-12-24): Coding-agent harness that runs competing patches for one bug in parallel Git worktrees, designs independent tests, and compares diffs, verdicts and costs via CLI, MCP server, web and desktop. README, license and representative source/test/config files were read.
- `go-anything` (`boracomet/go-anything`, engineering-skills, 549 stars, MIT, created see upstream, pushed 2026-12-22): Verifiable incremental migration Agent Skill and CLI that ports apps from Python, TypeScript, JavaScript and other languages to Go, checking behavior against the original at every step with an FFI parity gate. README, license and representative source/test/config files were read.
- `semsec` (`RobustaStudio/semsec`, security-tooling, 213 stars, MIT, created see upstream, pushed 2026-12-19): Curated Semgrep ruleset with 262 taint-tracking, secret-scanning and vibe-coding security rules for Python, JavaScript/TypeScript, Java and PHP, runnable as one semgrep --config. README, license and representative source/test/config files were read.
- `probebox` (`ShunyangLiu/probebox`, security-tooling, 10 stars, MIT, created see upstream, pushed 2026-12-25): Local-first observable security testing for AI agents: out-of-band forensic probes, deterministic oracles, a fail-closed MCP audit proxy and skill/17-client config discovery that verifies whether an agent really leaked data. README, license and representative source/test/config files were read.

De-duplication: already-catalogued repositories and lanes were excluded first. `fonecc/skill-trigger` (8 stars, MIT) overlaps `skillsbench`, `skillevaluator` and `rulebench` on skill routing/quality measurement; `agentplugins/agent-plugins-example` (77 stars, MIT) is a small 7-blob example for the Agent Plugins 1.1 spec whose normative repository is NOASSERTION; `withabdul/eling` (75 stars, Apache-2.0) overlaps the existing agent-memory lane (`codebase-memory-mcp`, `powercontext`, `hippo-memory`); `tornikeo/declaude` (105 stars, MIT) is a 6-blob config-forcing overlap with `agentcheck` and `agentaudit`; `erkamyaman/unslop-anything` (5,232 stars, MIT) overlaps `anti-slop` and `outtrue`; `janestreet/agent_skills` (21,666 stars, MIT) is a single Socratic-tutor skill off the Python/Web development lane; `anthropics/rattle` (33,180 stars, Apache-2.0) is an unmaintained research-preview programming language; `bestagentkits/agentkit-mcp` (38 stars, Apache-2.0) overlaps `skillcourier` and `mcp-sieve` on SEP-2640 skill gateways; `openkeep/opentiara` (9 stars, Apache-2.0) overlaps the MCP policy/firewall lane; platform-specific and domain MCPs, skill dumps, and NOASSERTION/NONE repositories were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. Across the five entries, 91 evidence URLs (5 API + 86 blob links) were checked against recursive git trees; all were present. No package install, FUSE mount, arena run, migration, Semgrep scan, proxy start or probe run was performed: all entries are `install: null`, `kind: reference`.

### 2026-12-26 candidate review

The review ran 2026-12-26 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261226`; checked_at, reviewed_at and all document dates are 2026-12-26. Base: `git pull --rebase origin main` at `92dbca0` (PR #76, 319 entries). WebSearch (December 2026 MCP/Skills releases and Agent Plugins 1.1 / MCP Skills news) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `fastlsp` (`capysys/fastlsp`, lsp-bridge, 3 stars, MIT, created 2026-12-23, pushed 2026-12-26): Persistent background Rust LSP daemon plus four-tool MCP server and CLI for TypeScript, JavaScript, Python, Rust and Go, keeping language servers warm between post-edit checks, with impact, outline and context queries, a bundled skill and benchmark reproduction. README, license and representative source/test/config files were read.
- `cotouch` (`Malommmm/cotouch`, python-toolchain, 17 stars, MIT, created 2026-12-08, pushed 2026-12-23): Local zero-dependency, zero-LLM Python cross-layer omission checker that catches renamed backend fields still referenced in Vue/React views, MyBatis XML or scheduled jobs, shipped as an Agent Skill, stdio MCP server, hooks and pytest/JUnit/Vitest gates. README, license and representative source/test/config files were read.
- `cc-harness-studio` (`karamage/cc-harness-studio`, engineering-skills, 26 stars, MIT, created 2026-11-27, pushed 2026-12-26): Local Rust/React harness workbench compiling AGENTS.md, CLAUDE.md, skills, MCP configs and hooks into one graph IR, with a five-lane topology canvas, context-budget simulator, soft-to-hard rule compiler and sandboxed hook testbench. README, license and representative source/test/config files were read.
- `loglane` (`coreplanelabs/loglane`, delivery-workflows, 175 stars, MIT, created 2026-12-07, pushed 2026-12-26): Self-hosted OpenTelemetry-native observability on Cloudflare Workers and R2/Iceberg covering logs, traces, metrics, SQL, outliers, alerts and agent conversations/cost/tool calls, with an MCP server and three Agent Skills for coding agents. README, license and representative source/test/config files were read.
- `observability-mcp-bench` (`SigNoz/observability-mcp-bench`, build-mcp, 12 stars, AGPL-3.0, created 2026-12-01, pushed 2026-12-26): Reproducible open benchmark of seven observability MCP servers on 65 OpenTelemetry Demo incident questions with reference answer keys, grading rules, 95% intervals and archived Claude Code run evidence. README, license and representative source/test/config files were read.

De-duplication: already-catalogued repositories and lanes were excluded first. `katebelskaya/mcp-server-testkit` (19 MCP conformance checks) overlaps `mcp-assert` and `mcp-doctor`; `Yaooqinn/skillchecker` (SKILL.md spec/host lint) overlaps `ratchet`, `skillsaw` and `rulebench`; `st-n/goodfence` overlaps `snitch`, `greenlight` and `octoflow-gate`; `hoaga30/scarlint` overlaps `ratchet`, `trace2rules` and `acr`; `lifetime42/pi-retro` overlaps `cap-evolve` and `trace2rules`; `MikaStiebitz/pytest-oxide` and `alirezatheh/pytest-astgraph` overlap `failcast` on affected-test selection; `SubhodeepRoy17/evaltrace` overlaps `mcp-spy`, `aimock` and `eval-view`; `Ramasanjaya22/faultvet` overlaps `research-to-fix` on upstream-error evidence gathering; `CYNERGY-APP/paradox` overlaps `rulebench` on instruction contradiction detection; `mingzi206-gh/GemBridge`, `zhouguuyuan/praxis-mesh` and `karamage/harness-doctor` were held back as remote bridge, multi-agent workbench and config-lint overlap; `amdmsz/byesu-mcp` and `poshan0126/cnp-review` are low-signal skill/config packs. Platform-specific, domain MCPs, creative/video skills and NOASSERTION/NONE repositories were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing and again before commit. All default branches are `main`. Across the five entries, 78 evidence URLs (5 API + 73 blob links) were checked against recursive git trees; all were present. No binary build, package install, MCP handshake, daemon start, harness simulation, observability deploy or benchmark run was performed: all entries are `install: null`, `kind: reference`.

### 2026-12-27 candidate review

The review ran 2026-12-27 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261227`; checked_at, reviewed_at and all document dates are 2026-12-27. Base: `git pull --rebase origin main` at `ee6f79e` (PR #77, 324 entries). WebSearch (December 2026 MCP/Skills releases, official skills directories) and `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `mcp-use` (`mcp-use/mcp-use`, build-mcp, 11111 stars, MIT, created 2025-03-28, pushed 2026-12-23): Fullstack TypeScript/Python MCP framework adding typed tool-to-UI contracts, MCP Apps/Views, a React view pipeline, an embedded Inspector, tunneled ChatGPT/Claude testing, agent-first CLI workflows and conformance checks.
- `dagster-skills` (`dagster-io/skills`, framework-best-practices, 221 stars, Apache-2.0, created 2026-01-14, pushed 2026-12-18, default branch `master`): First-party Python data-pipeline skills (`dagster-expert`, `migrating-airflow-to-dagster`, `dagster-community-components`) with Claude Code/Cursor/Codex plugin manifests, Dagster+ MCP config and eval baselines.
- `langchain-skills` (`langchain-ai/langchain-skills`, framework-best-practices, 1414 stars, MIT, created 2026-01-22, pushed 2026-12-22): First-party Deep Agents, LangGraph, LangChain, LangSmith and Harbor benchmark skills with docs/API-reference MCP connections, skills philosophy and eval/claim CI.
- `mitmora` (`nomukii/Mitmora`, mcp-ecosystem, 104 stars, MIT, created 2026-12-15, pushed 2026-12-23): Rust interactive HTTP(S), WebSocket and TCP debugging proxy with desktop UI, CLI, sandboxed plugins and a loopback Bearer-authenticated Streamable HTTP MCP server for live traffic analysis.
- `sash` (`Fanglei-Liu/Sash`, delivery-workflows, 80 stars, MIT, created 2026-12-13, pushed 2026-12-24): Windows-native Rust CLI and four-tool read-only MCP server accelerating agent command execution, encoding-aware search and byte-plan exact edit verification, with ADRs and release-trial evals.

De-duplication: already-catalogued repositories and lanes were excluded first. `antithesishq/antithesis-skills` (332 stars, Apache-2.0) explicitly states it has been superseded by `antithesishq/antithesis-plugin` and was skipped; the plugin itself overlaps the deterministic-testing lane of `tear`. First-party candidates `axiomhq/skills`, `planetscale/database-skills`, `Shopify/Shopify-AI-Toolkit`, `webflow/webflow-skills`, `wix/skills`, `SigNoz/agent-skills` and `dash0hq/agent-skills` are valid but overlap existing observability/database/framework-skill corpora and were held as runner-ups; `warmsum/web2cli` (117 stars, MIT) is a substantive Python web-to-CLI/MCP compiler but its push stopped at 2026-12-10, outside the two-week window. `mcp-use` is distinct from `fastmcp` (Python MCP server framework) and `mcp-inspector` (reference debugger) by targeting MCP Apps/Views with a built-in Inspector. `O2eg/prompt-and-agent-engineering`, `gwevans/skills` and `Harrypatria/senior-fde` are broad guides/skill packs; `browserbase/skills`, `remotion-dev/skills`, `launchdarkly/ai-tooling`, `mastra-ai/skills`, `figma/mcp-server-guide`, `tldraw/tldraw`, `n8n-io/n8n` and `bitwarden/ai-plugins` were excluded for missing/NOASSERTION SPDX; quota bridges, computer-use clones, video/3D skills and domain MCPs were excluded as off-positioning. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, size, default branch and canonical `full_name` before writing. Across the five entries, 82 blob evidence links (plus 5 API URLs) were checked against recursive git trees; all were present. No package install, framework scaffold, plugin activation, MCP handshake, proxy start or Windows binary run was performed: all entries are `install: null`, `kind: reference`.
### 2026-12-28 candidate review

The review ran 2026-12-28 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261228`; checked_at, reviewed_at and all document dates are 2026-12-28. Base: `git pull --rebase origin main` at `57b6628` (PR #78, 329 entries). WebSearch (December 2026 MCP/Skills/Agent Plugins releases and official skills directories) plus `gh api search/repositories` and single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `wirecheck` (`NAMAN-VERMA-02/wirecheck`, python-toolchain, 7 stars, MIT, created 2026-12-12, pushed 2026-12-28): Zero-dependency static verifier for agent-written Python changes that catches invented methods, broken callers, unregistered modules, weakened tests and false "all tests pass" claims via CLI, Claude Code hook, MCP server and GitHub Action.
- `arbitra` (`inaiat/arbitra`, engineering-rules, 3 stars, MIT, created 2026-12-13, pushed 2026-12-27): Rust CLI and MCP server that turns recurring pull-request review feedback into version-controlled Markdown "traits" and checks human or AI-generated diffs against them with Tree-sitter context, SQLite caching and CI support.
- `validation-bench` (`greptileai/validation-bench`, engineering-skills, 11 stars, Apache-2.0, created 2026-12-22, pushed 2026-12-23): First-party benchmark for AI code reviewers: 168 merged pull requests with 1,046 labelled introduced bugs from 36 open-source repositories, plus Harbor tasks, grader, precision judge and reviewer harness.
- `encore-skills` (`encoredev/skills`, framework-best-practices, 33 stars, Apache-2.0, created 2026-01-08, pushed 2026-12-21): First-party Agent Skills for building and deploying TypeScript, Python, Go and Rust backends with Encore Cloud SDK, including language-specific API references and a read-only AWS/GCP deployment assessment.
- `rattle-guard` (`Krshs90/rattle-guard`, security-tooling, 6 stars, MIT, created 2026-12-22, pushed 2026-12-28): Static contract auditor for Anthropic's Rattle that detects weak contracts, skipped proofs and agent-sneaked contract weakening, with 37 rules, MCP server, LSP, skill, GitHub Action and JSON/SARIF reports.

De-duplication: already-catalogued repositories and lanes were excluded first. `capysys/fastlsp`, `githubnext/pdd-kit`, `DrCintas/quantum-safe` and `PathGuided/modulator` are already in the catalog; `microsoft/azure-skills` (1732 stars, MIT) overlaps the recorded `microsoft-skills` Azure corpus; `streamlit/agent-skills` overlaps `library-skills`' version-matched package skill discovery; `fike/uirapia` (scanner aggregation), `NHTanvir/mcp-security-scan` (MCP config scanning), `poshan0126/cnp-review` and `Mu7ic/laravel-claude-skills` (review/skill packs) overlap existing lanes; `kiteretsu903/codex-please-stop-overdefending`, `webflow/webflow-skills` and `SigNoz/agent-skills`/`dash0hq/agent-skills` were held back as rule-pack/vendor/observability corpus overlap; `JJordan0C/owlr-ai` and `gabinguo/lods` are editor UI rather than toolkit integrations; low-signal 0-2 star prototypes, creative/video skills, domain MCPs and NOASSERTION/NONE repositories were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, default branch, canonical `full_name`, size, creation date and recursive git tree before writing and checked again before commit. All default branches are `main`. Across the five entries, 98 evidence URLs (5 API + 93 blob links) were checked against recursive git trees; all were present. No binary build, package install, MCP handshake, LSP session, Harbor container, benchmark run or deployment assessment was performed: all entries are `install: null`, `kind: reference`.

### 2026-12-29 candidate review

The review ran 2026-12-29 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261229`; checked_at, reviewed_at and all document dates are 2026-12-29. Base: `git pull --rebase origin main` at `036e590` (PR #79, 334 entries). WebSearch (December 2026 MCP/Skills/Agent Plugins 1.1 releases, dedicated Python debugger MCP servers) plus `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `tricut` (`S3096/tricut`, security-tooling, 9 stars, Apache-2.0, created 2026-12-25, pushed 2026-12-29): Offline-first zero-CGO Go auditor and runtime firewall for AI coding agents and MCP servers, with a five-tier Lethal Trifecta attack graph, exact Min-Cut hardening, native Claude Code/Cursor hooks, `vet`/`fix` rollback-safe patches, an L7 MCP/LLM information-flow proxy and a fleet hub.
- `pincullis` (`Deep455-16/Pincullis`, security-tooling, 0 stars, Apache-2.0, created 2026-12-27, pushed 2026-12-29): Fail-closed local gateway pinning every approved MCP tool definition against post-approval rug pulls, plus deny-by-default path, host, argument and environment rules with cited reasons and no LLM in the decision path.
- `contextzero` (`arihaanbhambri/contextzero`, delivery-workflows, 0 stars, Apache-2.0, created 2026-12-25, pushed 2026-12-29): Local Python CLI and MCP server that diffs two build logs into grouped diagnostic counts, packs repetitive output into a character budget and emits Markdown PR summaries or CI regression gates.
- `graftdeck` (`graftdeck/graftdeck`, delivery-workflows, 6 stars, Apache-2.0, created 2026-12-12, pushed 2026-12-29): Self-hosted iOS/Android device farm on x86-64 Linux or Windows WSL2 with no Mac required, exposing about 100 MCP device tools, screen-as-text inspection, an Appium/W3C WebDriver gateway, Claude Code/Codex plugins and a PR-preview GitHub Action.
- `cra-copilot` (`komilovv77/cra-copilot`, security-tooling, 1 star, MIT, created 2026-12-20, pushed 2026-12-29): EU Cyber Resilience Act readiness for npm/Web projects producing a commit/tag-stamped CycloneDX 1.5 SBOM, OSV.dev findings, CISA KEV flags with Article 14 deadlines and Claude-based reachability triage, via CLI or GitHub Action.

De-duplication: already-catalogued repositories and lanes were excluded first. WebSearch surfaced three dedicated Python debugger MCP candidates (`lcjanke2020/py-debug-mcp`, `david-engelmann/glasspane`, `matejo-dev/PyVoyant`): `pyvoyant` is already catalogued, while `py-debug-mcp` (38-tool debugpy/DAP over SSE with an Agent Skill) and `glasspane` (DAP-to-MCP bridge for Python/C/Go) overlap the recorded `mcp-debugger` (headless DAP debugging over MCP including Python via debugpy), `mcp-ade` (nine debug adapters) and `debuganything` lanes, so both were skipped rather than over-filling one lane. `quantumsequrity/qnsqy-cbom-plugin` (post-quantum CBOM skill) overlaps `quantum-safe`; `Impto-dev/traceguard-cli` overlaps `codex-config-doctor` and `cross-code-organizer`; `remmapai/remmap-vscode` overlaps `skillspector`, `skillsaw` and `agentcheck`; `LambdaTest/embody` is a hosted device cloud whose self-hosted counterpart `graftdeck` was chosen instead; `crazy-goat/xdbg` is PHP-only Xdebug; `Abaniumbay/quality-gate` and `lixinguo1018/capcheck` are size-0 empty repositories; `NITHISH74/python-to-rust-migration` overlaps `go-anything`; `tumor/proofmill` overlaps `greenlight`/`octoflow-gate`; NOASSERTION/NONE and off-positioning domain MCPs were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only; each admitted repository was queried individually for stars, `pushed_at`, SPDX license, default branch, size, creation date and recursive git tree before writing. All five default branches are `main`. Across the five entries, 66 blob evidence links (plus 5 API URLs) were checked against recursive git trees; all were present. No binary build, package install, MCP handshake, proxy start, simulator boot, OSV query or GitHub Action was performed: all entries are `install: null`, `kind: reference`.

### 2026-12-30 candidate review

The review ran 2026-12-30 23:43 onward CST (15:43 onward UTC) on branch `feat/catalog-daily-20261230`; checked_at, reviewed_at and all document dates are 2026-12-30. Base: `git pull --rebase origin main` at `1a0567b` (PR #80, 339 entries). WebSearch (December 2026 MCP/Skills/Agent Plugins 1.1 and device-layer releases, Elephant-Goldfish / official skills directories) plus `gh api search/repositories` with single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `agent-device` (`callstack/agent-device`, delivery-workflows, 5,948 stars, MIT, created 2026-01-30, pushed 2026-12-30T15:31:49Z): Callstack's cross-platform device layer for coding agents, with a CLI, built-in MCP server and typed Node.js API over mobile, web, TV, wearable and desktop apps, accessibility snapshots, evidence capture and cross-worktree device leases.
- `pkgpls` (`lucas-gonzales-dev/pkgpls`, python-toolchain, 3 stars, MIT, created 2026-12-17, pushed 2026-12-30T14:50:37Z): Offline Linux package resolver that turns a failed command/build into the exact distro package verified against signed archives, via Claude Code/Codex hook, MCP server, CLI and GitHub Action over 22 distro/architecture combinations.
- `ai-site-check` (`kenblack322/ai-site-check`, delivery-workflows, 15 stars, MIT, created 2026-12-27, pushed 2026-12-30T15:43:10Z): Pre-launch Web verification for dead backends, no-op forms, leaked keys, AI crawler access, llms.txt, sitemap and platform limits, via npm CLI, `site-launch-check` skill, GitHub Action and a read-only 11-tool MCP server.
- `pytest-shakedown` (`mobin14012/pytest-shakedown`, python-toolchain, 3 stars, MIT, created 2026-12-22, pushed 2026-12-28T19:42:14Z): Python CLI that reproduces a flaky pytest failure from GitHub Actions locally under controlled single-axis sweeps and proves the trigger with a deterministic rerun command and HTML report.
- `pysci-auditor` (`walmfml88886666/PySci-Auditor`, python-toolchain, 32 stars, MIT, created 2026-12-26, pushed 2026-12-30T08:34:34Z): Strictly read-only Python and ML/robotics silent-bug auditor served over MCP, pairing static AST with an offline bubblewrap-sandboxed dynamic microprobe and handing evidence to the host LLM without applying fixes.

De-duplication: already-catalogued first-party repositories were excluded first, notably `google/elephant-goldfish-model` (`elephant-goldfish`) and `google/skills` (`google-skills`) surfaced by WebSearch. `graftdeck` (self-hosted iOS/Android device farm) was differentiated from `agent-device` (first-party cross-platform CLI/MCP/Node API with accessibility snapshots and device leases); `pkgtruth` (PyPI/npm hallucination), `depquiet` and `wheelgap` were kept distinct from `pkgpls` (OS-level signed-repo packages); `catscan`, `vibe-breakpoint` and `browser-pilot` were kept distinct from `ai-site-check`; `failcast`, `honest-tests` and `greenlight` from `pytest-shakedown`; and `heki`, `pyscn`, `snitch` and `honest-tests` from `pysci-auditor`. `jayanthvee/pytest-pin` (pinned pytest anti-weakening) overlaps `snitch`/`greenlight`/`octoflow-gate`/`wirecheck`; `imvamoss/flox` (Flutter runtime performance) is a runner-up near `vibe-breakpoint`; `open-mercato/open-mercato` is a 3.2 MB business-app framework rather than a toolkit integration; `G0403H/skillguard`, `AtiaAbk/repo-ready` and generic skill packs overlap existing scanner/dump lanes; NOASSERTION/NONE and off-positioning domain MCPs were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, default branch, canonical `full_name`, size, creation date and recursive git tree before writing. All five default branches are `main`. Across the five entries, 86 blob evidence links (plus 5 API URLs) were checked against recursive git trees; all were present. No CLI or MCP server was installed, no simulator, device, sandbox or GitHub Action was run, and no site check or pytest diagnosis was executed: all entries are `install: null`, `kind: reference`.

### 2026-12-31 candidate review

The review ran 2026-12-31 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20261231`; checked_at and all document dates are 2026-12-31. Base: `git pull --rebase origin main` at `556dca8` (PR #81, 344 entries). WebSearch (December 2026 MCP/Skills and Agent Plugins 1.1 releases, official skills directories) plus `gh api search/repositories` across 28 targeted queries and single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `pg-aiguide` (`timescale/pg-aiguide`, framework-best-practices, 1,901 stars, Apache-2.0, created 2025-07-23, pushed 2026-12-27): Timescale's official MCP server, Claude/Cursor plugin and Agent Skills for PostgreSQL, combining version-aware semantic search over the official manual with curated Postgres, PostGIS, pgvector and TimescaleDB playbooks.
- `siv` (`matrujillo10/siv`, engineering-rules, 16 stars, Apache-2.0, created 2026-12-23, pushed 2026-12-30): System Invariant Verification engine that extracts facts from code, schemas and infrastructure, checks architecture rules in Git hooks and CI, and uses Z3 to detect conflicting rules.
- `grasp` (`GidiGumDrop/grasp`, engineering-rules, 7 stars, Apache-2.0, created 2026-12-19, pushed 2026-12-30): Local convention-mining engine for Python, TypeScript, JavaScript, Rust and Go that writes tested rules backed by positive/negative fixtures and exposes them to agents and CI through a Claude Code plugin, hooks and an MCP server.
- `agent-migrations` (`AJambla/agent-migrations`, engineering-skills, 12 stars, MIT, created 2026-12-21, pushed 2026-12-31): Zero-dependency Python 3.10+ library of fixture-verified Agent Skills for major framework upgrades, pairing read-only deprecated-API scanners, version-pinned breaking-change references, official codemods and a hard verification gate.
- `vlie` (`vlie-dev/vlie`, lsp-bridge, 0 stars, Apache-2.0, created 2026-12-19, pushed 2026-12-31): Native JVM-free Java and Kotlin code intelligence providing compiler-accurate LSP diagnostics, navigation, formatting and verified refactorings alongside an MCP server, Agent Skills and post-edit hooks; recorded as `kind: reference` under category `lsp-bridge` following `copilot-hook-broker` and `fastlsp` so the 18 `kind: lsp` count stays accurate.

De-duplication: already-catalogued repositories surfaced by search were excluded first, notably `apify/mcpc`, `aws/agent-toolkit-for-aws`, `google/elephant-goldfish-model` and `google/skills`. `awslabs/agent-plugins` overlaps `aws-agent-toolkit`; `microsoft/azure-skills` overlaps `microsoft-skills`; `IronWade/skilllocks` and `gkganesh12/execlock` overlap `lockward`, `signet` and `pincullis`; `hidsp/dot-agents` and `hidsp/dot-agents-mcp` overlap `cross-code-organizer` and `rulebook`; `crocs/redhand` and `shade-familiar/sabotage-finder` overlap `snitch`, `saidso`, `greenlight`, `octoflow-gate` and `wirecheck`; `farrashaykar/AnywhereMCP` overlaps `mcp-gateway-registry` and `mcp-context-forge`; `xiaoyuCR7/mcp-skill-gate`, `tzusio/skill-audit`, `G0403H/skillguard` and `AtiaAbk/repo-ready` overlap `skillsaw`, `skillspector`, `agentcheck` and `mcp-doctor`; `mikomiel/review-guard` is explicitly pre-release with MCP mode unimplemented; `polylint/uncomment` is a general-purpose comment linter rather than an AI-specific toolkit; `modelcontextprotocol/ext-apps` and `modootoday/arks` are NOASSERTION; off-positioning creative, game, video, finance and domain MCP repositories were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, default branch, canonical `full_name`, size, creation date and recursive git tree before writing and checked again before commit. All five default branches are `main`. Across the five entries, 87 evidence URLs (5 API + 82 blob links) were checked against recursive git trees; all were present. No binary build, package install, MCP handshake, LSP session, Z3 check, skill run or codemod was executed: all entries are `install: null`, `kind: reference`.

### 2027-01-01 candidate review

The review ran 2027-01-01 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20270101`; checked_at and all document dates are 2027-01-01. Base: `git pull --rebase origin main` at `5242004` (PR #82, 349 entries). WebSearch (January 2027 MCP/Skills and Skills-over-MCP GA coverage) plus `gh api search/repositories` across targeted creation-window, star and keyword queries and single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `swelsp` (`THU-WingTecher/swelsp`, lsp-bridge, 24 stars, MIT, created 2026-12-18, pushed 2026-12-21, default branch `master`): Installer and hooks that bring Serena-backed semantic navigation (`get_code_overview`, `read_def`, `find_refs`) into Claude Code, Codex, OpenCode and OpenHands with paired benchmark results and 211 blobs. Recorded as `kind: reference` to preserve the 18 `kind: lsp` count.
- `goplsd` (`go-extras/goplsd`, lsp-bridge, 17 stars, MIT, created 2026-11-28, pushed 2026-12-27, default branch `master`): Per-user shared gopls daemon across Go projects and Git worktrees with native MCP tools, an editor LSP endpoint, six Agent Skills and documented scale/acceptance measurements (2,384 blobs). Recorded as `kind: reference`.
- `porism` (`yusuftayman/porism`, engineering-rules, 41 stars, MIT, created 2026-12-18, pushed 2026-12-20): Agent workflow that models business rules in TLA+ and Lean 4 with negative controls and hash-sealed traces, then pins each rule to a real test in Go/Jest/Vitest/PHPUnit as a known violation.
- `constare` (`ramnnn2006/constare`, security-tooling, 20 stars, MIT, created 2026-12-06, pushed 2027-01-01): Zero-runtime-dependency Python 3.11+ policy test runner that replays TOML tool-call cases into the real `claude` binary with a scripted local model to verify permissions, hooks and sandbox decisions.
- `hostside` (`storkme/hostside`, security-tooling, 11 stars, Apache-2.0, created 2026-12-05, pushed 2027-01-01, homepage `https://hostside.dev`): Host-side Rust broker running each agent client in a Firecracker microVM with no NIC and no default keys, mediating network and capabilities through a host allowlist proxy, capability gateway and `cap-mcp` MCP surface.

De-duplication: already-catalogued repositories and adjacent lanes were excluded first. `NAMAN-VERMA-02/wirecheck`, `PathGuided/modulator`, `Malommmm/cotouch`, `matrujillo10/siv`, `GidiGumDrop/grasp`, `githubnext/pdd-kit`, `hirosassa/lean-verify`, `AJambla/agent-migrations` and `walmfml88886666/PySci-Auditor` are already in the catalog. `luisjfeliu/mcp-lsp` and `avlemos/CodeNav` overlap `mcpls`/`symbolhop`/`chunkhound`; `nikitao13/honor` and `crz0614/rulequilt` overlap `codex-config-doctor`/`rulebook`/`woolly`/`agentlint` instruction-loading and drift lanes (held back as runner-ups); `reporot/reporot` overlaps `woolly`/`contextzero`; `skillsilk/skillsilk` and `Beso1227/quorum` overlap `skillcourier`/`skillcrew`/`signet`/`skillsaw`; `Quoravolt/quoravolt` (tree endpoint 404 on check) overlaps `tricut`/`pincullis`/`agent-airlock`; `agnogad/ohmyrust` is Rust-only and outside the Python/Web toolkit scope; `mirabase/mirabase` overlaps existing memory/context packs; `ramnnn2006/constare` and `storkme/hostside` were kept distinct from `agent-airlock`, `tricut`, `mcp-gateway-registry` and each other (policy replay tests vs VM isolation). The high-star January wave was dominated by off-positioning creative/video/3D skills, domain MCPs and bulk-generated 0-star repositories, plus NOASSERTION/NONE licenses, all excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, default branch, canonical `full_name`, size, creation date and recursive git tree before writing and checked again before commit. Three entries use `master` and two use `main`; all evidence blob links were built from the actual recursive tree and validated against it before writing. No binary build, package install, MCP handshake, LSP session, TLA+/Lean check, policy replay, microVM boot or GitHub Action was performed: all entries are `install: null`, `kind: reference`.

### 2027-01-02 candidate review

The review ran 2027-01-02 23:30 onward CST (15:30 onward UTC) on branch `feat/catalog-daily-20270102`; checked_at and all document dates are 2027-01-02. Base: `git pull --rebase origin main` at `00292fc` (PR #83, 354 entries). WebSearch (January 2027 coding-agent star momentum, Skills-over-MCP GA and official skills directories) plus `gh api search/repositories` across targeted creation-window, star and keyword queries and single-repository lookups supplied and verified candidates. Five reference-only entries were admitted across five lanes:

- `impeccable` (`pbakaus/impeccable`, framework-best-practices, 135,387 stars, Apache-2.0, created 2025-11-16, pushed 2027-01-02): Portable design-vocabulary skills plus `critique`, `audit` and 63 deterministic no-LLM slop rules installed across Claude Code, Codex, Cursor, Copilot, OpenCode and other harnesses, backed by a Rust MCP/browser engine (5,352 blobs).
- `reverse-api-engineer` (`kalil0321/reverse-api-engineer`, framework-best-practices, 18,935 stars, MIT, created 2025-12-23, pushed 2027-01-02): Python `uv tool` CLI and portable `SKILL.md` that reverse-engineers website network requests into typed API clients for Claude Code, Codex, Cursor, OpenCode and Copilot, with hidden credentials, `purge` and privacy tests (575 blobs).
- `skipatlas` (`dp28092004/SkipAtlas`, python-toolchain, 28 stars, MIT, created and pushed 2027-01-02): Local browser/CLI/GitHub Action that compares JUnit XML across CI matrix jobs to find pytest tests that never ran or began skipping on one platform, separating absent identifiers from explicit skips and incomplete matrices, with a 3,100,152-record archived JUnit study (164 blobs).
- `is-agent-ready` (`erkamyaman/is-agent-ready`, framework-best-practices, 83 stars, MIT, created 2026-12-19, pushed 2027-01-01): Rust CLI and `SKILL.md` that audit and fix a website's agent discoverability and actionability (WebMCP, A2A Agent Card, citations, static hosting) toward Cloudflare's Level 5 scanner, with a `fix/` artifact generator and before/after scans (129 blobs).
- `leanloopbench` (`Isagoge-Labs/LeanLoopBench`, lsp-bridge, 6 stars, MIT, created 2026-12-31, pushed 2027-01-02): Deterministic Python replay runner that re-enacts ten real LeanLean agent sessions across eight projects and compares `lean-lsp-mcp` with LeanWarp latency and independent verification results (113 blobs). Recorded as `kind: reference` to preserve the 18 `kind: lsp` count.

De-duplication: already-catalogued repositories surfaced by search were excluded first, notably `PathGuided/modulator`, `AJambla/agent-migrations`, `walmfml88886666/PySci-Auditor`, `capysys/fastlsp`, `kenblack322/ai-site-check`, `mobin14012/pytest-shakedown` and `hirosassa/lean-verify`. `xiaoyuCR7/mcp-skill-gate`, `yyexee/prompt-injection`, `AtiaAbk/repo-ready`, `PerryLink/dsh-skill-graft` and `ArgiSam/webSavior` overlap `skillsaw`, `skillspector`, `agentcheck`, `mcp-doctor`, `lockward`, `signet`, `ai-site-check` and `outtrue` (held back as runner-ups); `hidsp/dot-agents` and `hidsp/dot-agents-mcp` repeat the 2026-12-31 dedup against `cross-code-organizer` and `rulebook`; `eamodio/code-review-skill`, `lsgrep/engineering-playbooks`, `coder-xieshijie/dev-skills` and `okwasniewski/skills` overlap `code-review-and-quality`, `arbitra`, `validation-bench` and `pdd-kit`; `nazeeh111/blood-anything` overlaps `go-anything` and `nanolize`; `NHTanvir/awesome-remote-mcp-servers` and `buttercannfly/awesome-mcp-servers` repeat the MCP directory lane; `minpeter/iosmux`, `lusor-ai/blood-phone` and bulk-generated Web3/creative skill packs are off-positioning; NOASSERTION/NONE licenses were excluded. The five admitted entries are domain-distinct, each with a clear SPDX license, recent push, concrete agent-facing workflow and documentation.

Verification: search API stars were discovery-only (multiple queries returned inflated values); each admitted repository was queried individually for stars, `pushed_at`, SPDX license, default branch, canonical `full_name`, size, creation date and recursive git tree before writing and checked again before commit. All five default branches are `main`. Across the five entries, 85 evidence URLs (5 API + 80 blob links) were checked against recursive git trees; all were present. No binary build, package install, MCP handshake, LSP session, skill run, browser scan or GitHub Action was performed: all entries are `install: null`, `kind: reference`.
