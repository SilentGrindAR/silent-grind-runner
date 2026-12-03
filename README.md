# silent-grind-runner

Public GitHub Actions runner for the Silent Grind channel factory. **No code and no data here** — every job checks out
the private repo with `RUNNER_PAT`, runs there, and pushes the results back to it. Public repos get free Actions
minutes and artifact storage, so the channel never stops on a free-plan limit.

Secrets (set once by the private repo's `bootstrap-runner.yml`, never printed): `RUNNER_PAT`, `PIXABAY_API_KEY`,
`PEXELS_API_KEY`, `COVERR_API_KEY`, `YT_TOKEN_JSON`, `LINKED_SKILLS_TOKEN`.
