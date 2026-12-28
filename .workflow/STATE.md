# Session state

## Next session: start here

- **Stage:** planning. The specification and the plan's Baseline segment are approved.
- **Working on:** nothing; the next piece of work hasn't been named yet.
- **Next step:** name the next work (e.g. one of the plan's known open issues, or a new feature through the specification) and plan it as a new segment.

## Open questions

_None._

## Waiting on me

- Rotate the nuget.org API keys pasted into the conversation for `0.1.0-alpha.6` and `0.1.0-beta.1` (both put on a logged command line; the first one was refused as invalid on 2026-12-28).
- Confirm the pre-Prettier copies in `./.workflow/.temp/showroom-format/` and `./.workflow/.temp/showroom-beta3/` can be deleted.

- Confirm the `TODO.gitignore.md` note is resolved (`PLAN.md` › Known open issues).
- Confirm the repo-skill reports in `./.workflow/.temp/` are applied, so they can be deleted.

## Running

_Nothing._

## History

- 2026-11-04: `SPEC.md`, `PLAN.md` and `STATE.md` drafted from the existing documentation; budget "small, maintenance"; HARD RULES 1–2 added at your request (golden digests, permanent `DNS` codes).
- 2026-11-04: specification approved ("Approve").
- 2026-11-04: plan Segment 1 (Baseline) approved ("Approve").
- 2026-11-04: Glossary terms "Property format" and "Enum style" added to `CONTRIBUTE.md`.
- 2026-11-04: documentation clean-up (plan approved in plan mode): `AGENTS.md` points into `SPEC.md` instead of restating it; stale facts fixed in `AGENTS.md`; duplicates trimmed from `README.md`, `CONTRIBUTE.md` and `src/DotNetSchema/README.md`. A stop (Prettier on `AGENTS.md` without a pre-format copy) was reported and cleared ("go on").
- 2026-11-16: showroom updated to `@ofzza/showroom` 0.1.0-alpha.2 (`tsshowcase.json` → `showroom.json`, `dotnet` stack adapter), documented in `README.md`, `PUBLISH.md`, `AGENTS.md` and `SPEC.md`, rebuilt into the gitignored `showroom/`, and published to GitHub Pages by the new `showroom.yml` workflow on every push to `master`; `ci.yml` runs `showroom check` on ubuntu. Checkpoint: "Approve and commit".
- 2026-11-16: release `0.1.0-alpha.5` cut on `master` (your choice, instead of `develop`; the only packaged change since `0.1.0-alpha.4` is the trimmed package README); pre-publish checks and consumer smoke test passed.
- 2026-11-16: fast path: each `README.md` links to its own page in the showroom (the root one to the showroom), as `../tsschema` does; Prettier also aligned the tables of three READMEs it hadn't formatted before.
- 2026-11-18: fast path: showroom bumped to `@ofzza/showroom` 0.1.0-alpha.3 (new trust gate): the whole-document example in `src/DotNetSchema/README.md` became a `jsonschema` showcase (with the `PersonRole` definition it referenced added); `showroom.yml` builds with `--trust` in a read-only job and deploys from a second one; `ci.yml` checks with `--trust` (`--no-trust` for fork pull requests), both checked out without credentials; README, PUBLISH, AGENTS and SPEC updated. Checkpoint: "Approve and commit".
- 2026-11-18: release `0.1.0-alpha.6` published to nuget.org from `develop` (through `/ig-repo publish`; the only packaged change since `0.1.0-alpha.5` is the package README); pre-publish checks and consumer smoke test passed.
- 2026-11-18: stop: the `0.1.0-alpha.6` release commit and tag landed on `master` (the branch had been switched mid-session) instead of `develop`. Resolved at your choice ("Commit on master", "Please resume"): `develop` fast-forwarded to `master`; released as a GitHub prerelease.
- 2026-12-25: stop: `npx --yes prettier@3 --check showroom.json` run (could have downloaded Prettier; nothing was downloaded). Reported; cleared ("Resume").
- 2026-12-25: fast path: showroom bumped to `@ofzza/showroom` 0.1.0-beta.3: `showroom.json`'s `project` became an object (`path`), with `ignore` moved into it; `ci.yml` and `showroom.yml` pins bumped; `AGENTS.md` trigger row updated.
- 2026-12-28: release `0.1.0-beta.1` cut on `develop` through `/ig-repo publish` (your choice of version; no packaged change since `0.1.0-alpha.6`, the package is identical bar the version), following `PUBLISH.md`'s order (your choice); pre-publish checks and consumer smoke test passed.
- 2026-12-28: release `0.1.0-beta.1` published to nuget.org from `master` (836b588, tag `v0.1.0-beta.1`); `develop`, the tag and `master` pushed; showroom deployed. `git push --follow-tags` skipped the lightweight tag, so it was pushed explicitly.
