# Contributing to the profile README

Thank you for your interest in contributing. This repository only holds the GitHub profile README. Useful contributions are corrections: a broken link, or a number that no longer matches its source repository.

Issues and pull requests are welcome: bug fixes, reproducibility reports,
new baselines, documentation and accessibility improvements.

## Development setup

```bash
git clone https://github.com/yagneshkumarkoduru/yagneshkumarkoduru.git
```

There is nothing to build.

## Running the tests

Preview the Markdown (for example on GitHub or in your editor) and check
that every link resolves.

## Changing numbers

Each headline number must match the README and evidence files of the
linked repository. Cite the artifact path in your pull request.

## Evidence rules

These rules apply to every number in the README, docs, figures
and paper drafts. A pull request that adds or changes a number without them
will not be merged.

1. **Committed artifact.** The number must come from a file committed to the
   repository (JSON, CSV or log in the linked repository), written by a committed script.
   Do not type numbers into docs by hand; regenerate them.
2. **Seed, command and environment.** Record the seed(s), the exact command
   line and the environment (OS, language and key package versions, CPU, GPU,
   board or toolchain) in the artifact or right next to it.
3. **One evidence label.** Label each result as exactly one of:

| Label | Use it when the number comes from |
| --- | --- |
| **measured** | a run on real data, real hardware, a GPU, a QPU or open-source CAD tools |
| **simulation** | a physics, cycle or cost model; not hardware |
| **model** | an analytical, op-count or synthesis estimate |
| **synthetic** | synthetic benchmark data or synthetic streams |

4. **Keep negative results.** If a change makes a number worse, or shows a
   claim does not hold, report it and update the docs. Add the new artifact
   next to the old one instead of deleting history.
5. **Report spread.** When several seeds or runs exist, report mean and
   spread, and say how many runs.
6. **No private data.** Artifacts must not contain secrets, tokens, absolute
   local paths (such as `C:\Users\...` or `/home/...`) or personal data.

## Style

- Short sentences, one project per table row.
- Keep the table readable on a narrow screen.

## Accessibility (docs and figures)

Follow [ACCESSIBILITY.md](https://github.com/yagneshkumarkoduru/.github/blob/main/ACCESSIBILITY.md). In short:

- every image in Markdown gets alt text that states what the figure shows and
  its main takeaway, not just its title;
- plots use a colour-blind-safe palette and never carry information by colour
  alone (also vary line style, marker or direct labels);
- figure text, including ticks and legends, stays readable (about 10 pt or
  more at display size);
- numbers go in Markdown tables rather than images of tables where possible;
- headings stay hierarchical (one `#` title, then `##`, `###`).

## Proposing changes

1. For anything larger than a typo or small fix, open an issue first (bug
   report, feature request or reproducibility report) so the approach can be
   agreed before you spend time on it.
2. Fork the repository and create a branch from `main`
   (for example `fix/short-description` or `exp/short-description`).
3. Keep each pull request focused on one change. Use clear commit messages in
   the imperative mood ("Add seed sweep for ...").
4. Run the tests above and make sure CI passes.
5. Open the pull request and fill in the template, including the evidence
   table for any number you add or change.
6. Be patient: this is a one-person project and review is best effort.

## Code of Conduct and security

Everyone taking part is expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md). Report security problems privately as
described in [SECURITY.md](SECURITY.md), never in a public issue.

## License

By contributing you agree that your contribution is licensed under the
CC BY 4.0 license that covers this repository (see [LICENSE](LICENSE)).
