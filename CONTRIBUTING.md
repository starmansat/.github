# Contributing to StarmanSat repositories

Thanks for taking the time. These guidelines apply to every StarmanSat repository that does not have its own `CONTRIBUTING.md`.

## Before you start

- **Found a bug or a broken link?** Open an issue with what you expected, what happened, and how to reproduce it.
- **Want to change something bigger?** Open an issue first so we can agree on the approach before you write code.
- **Found a security problem?** Do not open an issue. Follow [SECURITY.md](SECURITY.md).

## How we work

The same principles we use with clients apply to our code.

- **Operations first.** A change is judged by whether it makes the next pass safer and the next anomaly shorter. Say who is affected and how.
- **Show the evidence.** A pull request states what was tested and how, with the inputs and assumptions, so a reviewer can repeat it.
- **Open and handed over.** Prefer open, standard tools. Document as you go, so the next person can own what you built.
- **Short, reviewed increments.** Small pull requests that do one thing are reviewed faster and are easier to roll back.

## Pull requests

1. Branch from `main`. Name the branch for the change, for example `fix-pass-plan-timezone`.
2. Keep the change focused. Unrelated cleanups go in their own pull request.
3. Run the repository's build, tests and linters before you push. The README says how.
4. Fill in the pull request template: what changed, how you verified it, and how to roll it back.
5. A maintainer reviews every pull request before it merges. We squash on merge, so `main` reads as one line per change.

## Commit messages

Write the subject as an instruction, under 72 characters: `Add conjunction risk trend to daily report`. Use the body to explain why the change was needed.

## Never commit

- Credentials, tokens or keys of any kind.
- Client data, telemetry, ephemerides or imagery, unless the repository is the approved place for it.
- Anything covered by export control or a client agreement. If you are not sure, ask before you push.
