# Notes for agents working in this repository

This is a configured fork of Marlin 2.1.2 for a CR-10 V2 with a BigTreeTech SKR 3 (STM32H723VG). The README describes the build. Changes to the configuration are marked `//DM` and listed in `Marlin Modifications.txt`.

## Commits and published text

- No AI attribution anywhere: no co-author trailers naming an assistant, no "generated with" lines, no session links or session trailers, in commit messages, pull request, issue or release text, or code and workflow comments.
- Commits use the configured identity, which is GitHub's noreply address. Never set a personal email for this repository.
- Turn on the hooks in each clone with `git config core.hooksPath .githooks`. They run `scripts/attribution-check.sh` on every commit message and push.
- The Attribution workflow (`.github/workflows/attribution.yml`) runs the same check on every push and pull request.
