# garveth

Clock page CLK2612230255C, published 2026-12-23 02:55 UTC.

garveth reads the release notes of open source libraries and produces a short digest for the engineers who depend on them. It separates breaking changes from routine fixes, flags deprecations that will need attention within a quarter, and keeps a running list of decisions the team still needs to make.

## The problem

Small teams that rely on dozens of libraries tend to miss important changes. A release note hides a renamed function, a deprecation buried under a list of bug fixes, or a minimum version bump that quietly breaks a build on the next machine. garveth reads the notes so that someone on the team does not have to read every one.

## Input

garveth takes a file of release notes that the team collects, either pasted from project pages or saved from a changelog file in a repository. Each entry names the library, the version, the date, and the notes themselves. The tool does not fetch pages on its own. Collecting the notes is a deliberate step, which keeps the digest reproducible and avoids surprises from a page that changes between runs.

## Classification

Every line of a release note is sorted into one of four groups: breaking, deprecated, fixed, or other. The sorting uses a set of phrase patterns that the team can extend. A line that says removed or renamed is treated as breaking. A line that says will be removed in a later version is treated as deprecated, and the digest records the version named in the warning.

Lines that do not match any pattern are placed under other. Teams often find that this group contains the most useful surprises, so the digest lists them in full rather than summarizing them.

## The digest

The digest is a short document with a section for each group. Breaking changes appear first, each with the library name, the version, and a one line summary. Deprecations follow, with the removal version and the number of days until that version is due. Fixes are listed in a compact table, and other items appear at the end.

garveth also prints a count of libraries that have no new release, so the team knows that the silence was checked rather than forgotten.

## Decision list

Some changes require a decision rather than a code edit. Should the team move to a new major version, or wait for the first patch? Does a removed option affect any internal tool? The decision list stores these questions with a date, an owner field, and a status. Items that stay open for more than two digests are highlighted, because open questions tend to stay open unless someone looks at them.

## Limits

garveth reads text. It does not run tests, and it cannot tell whether a breaking change touches code the team actually uses. A line that says a function was removed will be reported even if the team never called that function. The digest is a reading aid, and the team still needs to check its own usage before deciding what to do.

The phrase patterns are English only. Release notes written in other languages will land in the other group, which is safe but less helpful.

## Running it

Run garveth digest with the notes file and the date range. The default range is the previous fourteen days. Use the --all flag to include every entry in the file, which is useful when a new team member needs to catch up on the state of the dependencies.

## Keeping the list tidy

Archive decisions once they are settled, rather than deleting them. A record of why a library was pinned to an old version is often more valuable than the pin itself, especially when someone asks months later why an upgrade was postponed.

## Contributing patterns

New patterns should come with a sample line from a real release note and the group it belongs to. The test file holds dozens of such samples, and any change to the patterns must keep every sample in its expected group. Keep the patterns short and readable, because a long regular expression is hard to review and easy to break.
