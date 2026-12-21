# This Fork

`lantern-eight/prismarine-chunk` is a fork of [PrismarineJS/prismarine-chunk](https://github.com/PrismarineJS/prismarine-chunk)
kept for the [Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a Minecraft AI
player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet: Minecraft 26.2 and 26.3
chunks, and Bedrock 1.26 chunks with hashed block ids. Mindcraft installs it from a tag of the `integration` branch.

It is built on upstream `master` at `a08dc2c` (release 1.41.0 and CI changes), where suisarbre's 26.3 pull request
starts. The three Bedrock pull requests are merged on top of that. Nothing of ours is on it. Upstream `master` has
moved since (#345, and #349, a light-level fix); taking it is a later merge, not part of the first tag.

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Upstream plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from upstream `master`, offered upstream as a pull request. None yet |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Maps 26.2 and 26.3 to the right chunk code, and reads and writes 26.3's light-section masks as byte arrays (from @DallasCarraher's [#334](https://github.com/PrismarineJS/prismarine-chunk/pull/334), open) | @suisarbre's PR, head `a96fd70` | [#347](https://github.com/PrismarineJS/prismarine-chunk/pull/347) open | Java | A release maps 26.3 |
| Decodes Bedrock 1.17.30 and later sub-chunks with the version-9 decoder, so an all-air (zero-bit) palette no longer eats the biome bytes after it | @Pix3lPirat3's PR, merged at `3a8c8c4` (same tree as its head `2007b26`) | [#335](https://github.com/PrismarineJS/prismarine-chunk/pull/335) open | Bedrock | A release has #335 |
| Resolves hashed state ids when one block is written into a sub-chunk, where every placed or broken block threw before, and keeps each state's NBT so the palette round-trips | @Pix3lPirat3's PR, merged at `70ab90c` (same tree as its head `9556fed`) | [#337](https://github.com/PrismarineJS/prismarine-chunk/pull/337) open | Bedrock | A release has #337 |
| Reads Bedrock 1.26 chunks, with the same code as 1.18 to 1.21; before, a 1.26 registry had no chunk code at all | @Pix3lPirat3's PR, merged at `02b4a4c` (same tree as its head `e6d587e`) | [#338](https://github.com/PrismarineJS/prismarine-chunk/pull/338) open | Bedrock | A release has #338 |

The three Bedrock merges conflicted only in `test/bedrock.test.js`, where each adds a test in the same place; all
are kept. They change Bedrock code only, so a Java bot reads chunks as it did on `a96fd70`.

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v1.41.0-int.1` | 2026-12-20 | First tag of `integration`: `pc26_3-combined` (`a96fd70`, Java) and `bedrock-combined` (`51132c7`, Bedrock) in one. The Bedrock branch already held the Java one |

## Working Here

- **Remotes:** `origin` is this fork, `upstream` is PrismarineJS/prismarine-chunk.
- **Upstream moved:** `git fetch upstream`, `git push origin upstream/master:master`, then merge `master` (or the
  new release tag) into `integration`. A row upstream has merged is marked "merged upstream" and taken out at the
  next tag.
- **A new fix:** branch `fix/<name>` from `upstream/master` with a test, then `git merge --no-ff fix/<name>` into
  `integration` and add its row here in the same merge. Offer it upstream once a Mindcraft release has it.
- **Someone else's pull request:** `git fetch upstream pull/<n>/head:pr/<n>`, merge `pr/<n>` into `integration`,
  add a row naming the head commit taken. If the pull request moves on, merge its new head.
- **Release:** tag the `integration` tip `v<package version>-int.<n>` (annotated, never moved; `<n>` starts at 1 for each upstream version and counts up), add a row
  under Releases, push the branch and the tag, then point Mindcraft's `package.json` at the tag.
- **Testing:** `npm install`, then `npm test` (`standard`, then mocha). Everything runs offline. Before the
  first tag: 331 passing at `a96fd70` (the Java branch), 339 at `51132c7` (with the Bedrock pull requests),
  none failing.

The system across all the forks is described in Mindcraft's `docs/library-forks.md`.
