# Contributing to cricketlogic

Thanks for your interest. This guide applies to every public repository in [cricketlogic](https://github.com/cricketlogic) that doesn't have its own CONTRIBUTING.md. If a repository has its own, that one takes precedence.

CricketLogic builds open-source cricket analytics. The public project is [cricketlogic](https://github.com/cricketlogic/cricketlogic), a Python engine that turns Cricsheet ball-by-ball data into a DuckDB warehouse.

## Pick an issue

| label | meaning |
|---|---|
| `good first issue` | Small and self-contained, with a clear "done" list. A good way to learn the codebase. |
| `help wanted` | Larger work the maintainer would welcome help with. A good next step after a first merge. |
| `integration` | Connects a project to another tool, framework or package registry. |

Pick a track:

- [Python core and tests](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22&type=issues)
- [No code: docs, data licence notes and write-ups](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3Adocumentation&type=issues)
- [Integrations: packaging and connecting the engine to other tools](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3Aintegration&type=issues)
- [Bigger pieces, after your first merge](https://github.com/search?q=org%3Acricketlogic+is%3Aissue+is%3Aopen+label%3A%22help+wanted%22&type=issues)

Before you start:

1. **Comment on the issue to claim it**, so nobody duplicates the work. If you go quiet for a couple of weeks, someone else may pick it up.
2. Take one issue at a time. Good first issues are kept for newcomers; once you've had one merged, try a `help wanted` issue.
3. If the issue is unclear, or you want a different approach, ask in the issue first.

When an issue gives a size, it's a rough guide: **S** is under two hours, **M** about a day, **L** several days.

## Make the change

1. Fork the repository and branch from `main`.
2. Keep the change to one issue, and add or update tests for any behaviour change.
3. Run the test and lint commands in the repository README (for cricketlogic: `pytest` and `ruff`) before you push.
4. Open a pull request that links the issue (`Fixes #123`) and says what you changed and how you tested it.

Pull requests written with help from a coding agent are welcome. You're responsible for the change: read it, run it, be ready to answer review questions, and mention that an agent helped.

## Credit

- Your merged pull requests show on the repository's contributors page and on your own GitHub profile.
- Each project has a contributor team with triage access on public repositories. Invitations are considered once someone has at least 4 merged pull requests in this organization; that's a minimum, not a promise.

## Standing out

None of this is required, but it helps your work count:

- **Make it findable.** Star the projects you use, work from a fork, and follow the people whose code you reviewed or who reviewed yours.
- **Help in the open.** Reproduce a reported bug, confirm a fix works, or review someone else's pull request.
- **Put it on your CV.** Link the merged pull requests, not just the repo, and say what changed. For example: *Added unit tests and CI to cricketlogic, an open-source Python engine that loads cricket ball-by-ball data into DuckDB (link to PR).*
- **Write about it.** A short post about a real problem you solved, posted wherever you write, is worth more than a list of PRs. Link it in the issue you worked on.

## Security issues

Please don't post vulnerability details in public issues. Open an issue asking for a private contact, without the details, and the maintainer will follow up.

## License

By contributing, you agree that your contributions are licensed under the license of the repository you're contributing to.
