# Scripts

## Supported research publication tool

`research_publish.py` is the fail-closed, one-way projection from a checkout of `sguzman/ai-research-reports` into **build-derived** Hugo research content.

The canonical repository remains the only editorial source of truth. Marginalia does not commit generated research copies as ordinary source content. During the site build, the workflow checks out the exact canonical corpus commit recorded in the root `research-source.txt`, removes the migration-era `content/posts` mirror from the ephemeral workspace, and materializes only publication-gated packages beneath `content/research/`.

A package is eligible only when all of the following are true:

- canonical `status` is `ready` or `published`;
- `draft: false`;
- `editorial_profile` is one of the approved profile classes;
- the package has an article-local `CHANGELOG.md`;
- `editorial.duplicate_review.status` is `reviewed` or `not-applicable`;
- local assets stay beneath the package's canonical `assets/` directory and exist;
- publishable source contains no unsupported Mermaid/unfenced diagram source or broken fence structure.

Untouched legacy `published` metadata is therefore not sufficient by itself to put an article on the site.

Examples for local inspection:

```bash
python scripts/research_publish.py --source ../ai-research-reports --slug example-article
python scripts/research_publish.py --source ../ai-research-reports --slug example-article --write
python scripts/research_publish.py --source ../ai-research-reports --all --write
```

`--all --write` resets `content/research/` before projection so an article removed from the publication gate cannot survive as stale generated output. The generated directory is ignored by Git and is intended to exist only locally or inside the Pages build workspace.

The GitHub Pages workflow also quarantines the historical `content/posts/` mirror from the build. Those files remain in repository history for provenance, but they are not deployed. If the publication gate yields zero articles, the homepage renders an **Articles coming soon** state.

## Direct publication (no scheduled polling)

The website tracks an explicitly approved, immutable canonical Git commit in `research-source.txt`. The Pages workflow has no scheduled trigger. A push or merged pull request to Marginalia's `main` starts production deployment immediately; a pull request validates the proposed snapshot without deploying.

Editorial operator procedure:

1. Complete review and merge the eligible article or withdrawal into the canonical repository.
2. Resolve the exact approved canonical commit SHA on `sguzman/ai-research-reports`'s main branch.
3. Update Marginalia's root `research-source.txt` to that full 40-character SHA followed by a newline; commit and merge the change into Marginalia main. This is the direct deployment request. Existing GitHub repository write access is sufficient; no cross-repository dispatch token or polling is required.
4. Verify the triggered Pages run succeeds, the article (or withdrawal) appears in the deployed tree, and `research-source-revision.txt` in the deployed root matches the requested SHA. Only then record the corresponding canonical lifecycle transition to published, if applicable.

The production workflow also supports manual dispatch on main to rebuild the same pinned snapshot, not to silently select a newer canonical commit. Metadata-only published confirmations need not cause another website update. Never update the pointer merely to publish an unreviewed article; the existing publication gate still applies. To roll back, explicitly select a previously reviewed canonical snapshot, accounting for any later withdrawals.

## Legacy migration tooling

The following predate the current publication boundary and should be treated as legacy migration/cleanup utilities rather than trusted publishing automation:

- `ai_reports_sync.py`
- `ai_reports_publish.py`

In particular, legacy tooling may rewrite source metadata or infer publication state from the existence of blog files. That behavior is intentionally excluded from the current pipeline.

Do not wire legacy scripts into GitHub Actions. The Pages workflow builds only the build-derived research projection plus non-legacy site infrastructure.
