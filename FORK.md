# This Fork

`lantern-eight/prismarine-chunk` is a fork of [PrismarineJS/prismarine-chunk](https://github.com/PrismarineJS/prismarine-chunk)
kept for the [Mindcraft-CE Fair-Play Integration Fork](https://github.com/lantern-eight/mindcraft-ce), a Minecraft AI
player for Java and Bedrock Edition. It carries work that isn't in an upstream release yet: Minecraft 26.2, 26.3
and 26.4 chunks, and Bedrock 1.26 chunks with hashed block ids. Mindcraft installs it from a tag of the `integration` branch.

It is built on upstream `master` at `7fe2d54` (release 1.41.0, then #345 and #349, not released yet). The first
tag was on `a08dc2c`, where suisarbre's 26.3 pull request starts; the 26.4 pull request starts from `7fe2d54`, so
merging it brought the two commits between. One of them changes what every Java bot reads: #349 fixes the byte
order of sky and block light, which before was right only where a section's light was all one level. Ours is one
change to a test.

## Branches

| Branch | What it is |
|---|---|
| `master` | Upstream's `master`, exactly. Never committed to |
| `integration` | Upstream plus everything below, for both editions. Mindcraft pins its tags. Changes come in by merge only |
| `fix/<name>` | One fix of ours, cut from the branch it is offered to, as a pull request: today that is #337's |

## Changes on `integration`

| Change | From | Upstream | Edition | Leaves when |
|---|---|---|---|---|
| Maps 26.2 and 26.3 to the right chunk code, and reads and writes 26.3's light-section masks as byte arrays (from @DallasCarraher's [#334](https://github.com/PrismarineJS/prismarine-chunk/pull/334), open) | @suisarbre's PR, head `a96fd70` | [#347](https://github.com/PrismarineJS/prismarine-chunk/pull/347) open | Java | A release maps 26.3 |
| Reads 26.4 chunks: biomes stored for every block where they were stored for every 4x4x4 cell (protocol 778 on), the standalone biome update, and light masks written back as bytes without trailing zeros | @NextdoorPsycho's PR, head `1396cfd` | [#353](https://github.com/PrismarineJS/prismarine-chunk/pull/353) open | Java | A release has #353 |
| Decodes Bedrock 1.17.30 and later sub-chunks with the version-9 decoder, so an all-air (zero-bit) palette no longer eats the biome bytes after it | @Pix3lPirat3's PR, merged at `3a8c8c4` (same tree as its head `2007b26`) | [#335](https://github.com/PrismarineJS/prismarine-chunk/pull/335) open | Bedrock | A release has #335 |
| Resolves hashed state ids when one block is written into a sub-chunk, where every placed or broken block threw before, and keeps each state's NBT so the palette round-trips | @Pix3lPirat3's PR, merged at `70ab90c` (same tree as its head `9556fed`) | [#337](https://github.com/PrismarineJS/prismarine-chunk/pull/337) open | Bedrock | A release has #337 |
| Reads Bedrock 1.26 chunks, with the same code as 1.18 to 1.21; before, a 1.26 registry had no chunk code at all | @Pix3lPirat3's PR, merged at `02b4a4c` (same tree as its head `e6d587e`) | [#338](https://github.com/PrismarineJS/prismarine-chunk/pull/338) open | Bedrock | A release has #338 |
| #337's test doesn't ask a block's hash and its state id to differ: a registry may keep the hash as the state id, as the one Mindcraft uses does. Tests only | Ours, `take/current-block-ids-in-tests` (`2e8b307`) | [Pix3lPirat3/prismarine-chunk#1](https://github.com/Pix3lPirat3/prismarine-chunk/pull/1) open, to #337's branch | Bedrock | #337 has it |

The three Bedrock merges conflicted only in `test/bedrock.test.js`, where each adds a test in the same place; all
are kept. They change Bedrock code only.

#353 and #347 both read 26.3's light masks as bytes, each in its own words. Where they met (`src/pc/1.18/ChunkColumn.js`,
`src/pc/common/BitArrayNoSpan.js`, the version table in `src/index.js`) #353's form is kept: it does the same for
26.3 (it asks for protocol 777 or later, which is 26.3), and it writes a mask back as a `Buffer`, which is what the
packet's `ByteArray` field takes, where #347 wrote a plain array. A 26.3 column given the same light and masks reads
and dumps the same before and after the merge.

## Releases

| Tag | Date | What changed |
|---|---|---|
| `v1.41.0-int.1` | 2026-12-20 | First tag of `integration`: `pc26_3-combined` (`a96fd70`, Java) and `bedrock-combined` (`51132c7`, Bedrock) in one. The Bedrock branch already held the Java one |
| `v1.41.0-int.2` | 2026-12-21 | Minecraft 26.4 chunks (#353). The pull request starts from upstream `master`, so #345 and #349 come with it: #349 puts sky and block light in the right byte order on every Java version |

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
  none failing. `test/versions.js` stops at 26.1, so the suite doesn't run 26.2 to 26.4 by itself, and
  `test/light26.js` needs 26.4's data, which no npm release has: test with this project's forks of
  minecraft-data, prismarine-registry and prismarine-block copied into `node_modules`. With them,
  371 pass and none fail; and 66 more with 26.2, 26.3 and 26.4 added to `test/versions.js`. One failed until 2026-12-22:
  it asked a block's hash and its internal state id to differ, and on the registry fork they are the same number
  (`take/current-block-ids-in-tests`).

The system across all the forks is described in Mindcraft's `docs/library-forks.md`.
