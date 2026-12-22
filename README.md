# vagazin - supply chain checks for pinned builds

Modern projects rest on a deep pile of indirect packages that no person ever picked. This dependency auditor goes through your lockfiles line by line and flags the picks worth reconsidering.

## Highlights

- Vulnerability matching against a local advisory mirror
- License inventory with allow and deny lists
- Drift detection between one commit and the next
- Machine-readable output for dashboards

## Why lock data

A manifest says what you would accept. The lock record says what you got. Auditing the second avoids guessing how a resolver behaved last Tuesday, and it means two runs over the same commit agree as long as the advisory data is unchanged.

## In a pull request

The most useful vagazin mode compares the branch with its base and reports only what the change introduced. Reviewers see that a small feature added nineteen packages, one of them under a copyleft license, and can ask about it while the author still remembers why. Older problems are tracked separately so they do not block unrelated work.

## Running centrally

`vagazin daemon` starts an HTTP API on port 7742. Pipelines post their lock data there and receive a verdict. Requests are grouped, with the limit per batch set at 384 files, and larger jobs are split by the client. Sustained throughput is roughly 6,900 entries a second. History lives for 33 days, which covers a monthly review cycle with a little slack.

## Fixing findings

When vagazin sees an upgrade path, the suggestion names the direct dependency you would need to bump, since editing a transitive pin by hand rarely survives the next resolve. Where none exists, record a waiver with an owner and a deadline.

## Privacy

Package names and versions from private registries stay inside your own infrastructure. The mirror only pulls public advisory data inward; it sends nothing about your code outward.

## Licence checks in practice

Declared licences are sometimes missing or contradicted by the files inside a package. Such cases are labelled unknown and never guessed at, and you can pin a manual determination with a note explaining how you reached it. That decision follows the package version and is asked again when the version changes.

## Severity and noise

Raw advisory feeds are loud. Entries are grouped so that one flaw appearing through five paths shows as one item with five routes. Packages used only for building or testing can be weighted lower, though never hidden. You choose the threshold that fails a pipeline, and everything below it still appears in the summary for whoever wants to read it.

## Getting started locally

Run the scan from the top of a repository with no policy at all. Read the licence inventory first, since it is usually short and surprising. Then add rules one at a time.

## Status and terms

First shipped in 2023. Distributed under BSD-3-Clause. Support for additional lock formats arrives through small parser modules, and contributions of those are the easiest place to start.
