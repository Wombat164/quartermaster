# Contributing

Quartermaster is a personal project, but issues and PRs are welcome (no support guarantee).

## Dev setup

Requires **Python 3.13+** and [uv](https://docs.astral.sh/uv/).

```sh
git clone https://github.com/Wombat164/quartermaster.git && cd quartermaster
uv sync --extra dev
uv run pytest                 # 212 tests
pre-commit install            # gitleaks + the lint/type/test gate on commit
```

## The gate (CI runs all of these -- keep them green)

```sh
uv run ruff format .          # format
uv run ruff check .           # lint
uv run mypy                   # strict type-check
uv run pytest                 # tests, incl. the golden set (the v1 quality gate); CI adds -n auto --dist loadgroup
uv run python tools/bom.py check   # the runtime-AI inventory (docs/ai.toml) is complete
uv run bandit -q -r src       # security lint
uv run pip-audit              # dependency CVEs
```

## House rules

- The authoritative design is `docs/plan-final.md`; record any plan-affecting choice in
  `DECISIONS.md` (newest-first) so code and plan never drift.
- Money is integer **EUR cents**, never float. Money/parse code carries property tests (hypothesis).
- Untrusted email/listing text is **data, never instructions**; deterministic-only sources
  (SerpApi, eBay) must never reach an LLM (`assert_llm_allowed`).
- New extraction/fitment behaviour should add a labeled case to the golden set
  (`tests/test_golden.py`), which gates CI.
- `DRY_RUN` stays default-true; never wire autonomous spending without the human-approval gate.

## Releases and bills of materials

Each release carries three CycloneDX 1.6 bills of materials next to the wheel and sdist: `qmaster-VERSION.sbom.cdx.json`
(software components), `.cbom.cdx.json` (cryptography) and `.aibom.cdx.json` (runtime AI), plus `SHA256SUMS` covering
every file. The SBOM generator is pinned by version and hash in `requirements-release.txt`
(`uv pip compile requirements-release.in --generate-hashes --python-version 3.13 -o requirements-release.txt`).
`docs/ai.toml` lists the runtime AI (the Anthropic messages API) and what data it receives; change it in the same
pull request as any code that adds or alters an AI call. Quartermaster has no code of its own that signs or
exchanges keys (TLS is delegated to the Python standard library and httpx), so there is no `docs/crypto.toml` and its
CBOM states that. `tools/bom.py` and `tools/crypto_check.py` are shared scripts: do not edit them here.
