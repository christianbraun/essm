# christianbraun/essm is a staging repo for upstream PRs

Upstream environmentalscience/essm has been quiet since December 2022, but it is not archived, and the long-term goal (integration with SymPy) is more credible coming from the original project. So this repo is a staging area, not a diverging fork: work lands here first and goes upstream as PRs that stay compatible with upstream's history. Ownership decisions such as the version number, PyPI releases and gh-pages publishing stay with the upstream maintainers; we propose, they decide.

## Considered Options

- **Hard fork** that drifts from upstream: rejected, because it splits the user base and weakens the case for SymPy integration.

## Consequences

- Repo-specific files (agent config, these ADRs) live on this repo's own branches and stay out of upstream PRs.
- CI publishing jobs run only on environmentalscience/essm.
- The modernisation builds on ok-lch's PR #106 and goes upstream as one new PR, agreed with ok-lch, referencing #106 and closing #91.
