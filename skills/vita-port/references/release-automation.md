# Packaging gates, reproducible dependencies, and release automation

A VPK that installs is not a release. This file covers the gap: gates that check what a package
contains, dependencies a stranger can reconstruct, and CI that publishes or explicitly does not.
Everything here is drawn from two shipping ports that do it in source — `Yannis100/tp-vita`
(2026-11, the port this skill was written alongside) and `CBOC-Vita-Lab/galaxy-vita` (2026-12) —
plus one unofficial release with public source, `gt5juanpiquer-star/Burnout-3-Takedown-Vita`.

## 1. Three gates, three different questions

`check_vpk.py` answers "will this install and show a bubble". It cannot answer the other two, and
conflating them is how a package that installs perfectly still must not be shipped.

| Gate | Question | Fails on |
|---|---|---|
| `check_vpk.py` | will it install? | wrong title-id shape, SELF header, LiveArea PNG sizes or colour type, malformed `template.xml` |
| `check_vpk_contents.py` | may we ship it? | a Sony module (`libshacccg.suprx`, `libatrac9.suprx`, …) or a disc image (`.iso`/`.ciso`/`.gcm`/`.rvz`/`.wia`) inside the archive; no `eboot.bin` at all |
| `verify_release_vpks.py` | is it the build its name says? | an artifact published under the wrong title id — e.g. the timing-instrumented build attached as the release |

Vendor all three into the repository rather than calling them from this skill. A release workflow
that references `~/.roo/skills/.../check_vpk.py` works on your machine and fails in CI on a missing
file, so the repository must own the gates it runs:

```
tools/check_vpk.py
tools/check_vpk_contents.py
tools/verify_release_vpks.py
```

Both ports keep `data/...` entries inside the VPK (crash-symbol tables, shader caches). Those are
fine; the content gate must allow data and refuse modules and game images, which is exactly the
distinction `check_vpk.py` does not make.

**Test each gate negatively.** A gate that has only ever passed is untested. Build a synthetic dirty
VPK once and confirm the gate exits non-zero with a message naming the offending file; feed the
title-id gate its two arguments swapped and confirm it reports which one is wrong. `tp-vita` records
doing exactly that, which is why its release notes can claim the gates work.

## 2. Reproducible dependencies: commit the delta, not the tree

Most Vita ports are built against a *modified* upstream checkout — a game port against its
decompilation, an engine port against its renderer. The dependency then exists only in the
developer's working tree, and the repository is missing the only thing that makes it build.

`tp-vita` is the worked example of the failure and the fix:

- The port requires a Dusklight checkout at `../dusklight` that already contains its modifications.
  Those were **546 uncommitted lines across 18 files plus one local commit on a branch the upstream
  repository does not publish** (its 25 published branches contain no `vita`). No fresh clone could
  be built, by anyone, including CI.
- The fix is to carry the **delta** as a patch series and reconstruct the tree from public sources:

```
patches/dusklight/0001-vita-borealis-fatal-hook.patch     # the local commit, never pushed
patches/dusklight/0002-vita-port-local-changes.patch      # the working-tree delta
tools/fetch_dusklight.sh                                  # clone the pin, assert, apply
```

Rules that make this trustworthy, all of them checkable:

1. **Pin the base and assert the submodules.** `fetch_dusklight.sh` clones upstream at a recorded
   commit, then reads back `extern/aurora` and `extern/borealis` and exits non-zero if either is not
   the recorded revision. A submodule that silently floats is a different renderer, not a newer one.
2. **Fail loudly when a patch stops applying.** `git apply --check` first, then exit with "the pin or
   the patch series was changed; regenerate the patches, do not skip them". A skipped patch produces
   a tree that builds and ships a different program.
3. **Refuse to patch a dirty tree.** If the destination has local changes, stop rather than layer on
   top of an unknown state.
4. **Prove the reconstruction, once, with a file-level diff.** `diff -r` excluding `.git` between the
   reconstructed tree and the tree the published artifacts were built from must report **zero
   differing files**. Hash each modified file as well; comparing patch text is not enough, because
   `git diff` output depends on `core.abbrev`.
5. **Assert a shape in CI, not just a version.** Print the pin and the submodule revisions, then
   `test "$(git -C ../dusklight status --porcelain | wc -l)" -eq 19`. A skipped or double-applied
   patch changes that count; a hash of the tree would too, but it changes on every legitimate edit,
   so the count is the cheap tripwire.

Nothing upstream is vendored this way: the repository holds only its own delta, which is what a
NOTICE file should already be claiming. Check the licences of the base you patch: Dusklight is CC0,
Aurora and Borealis are MIT, so a patch series is unproblematic. Volcanoes of licence text
(`licenses/` inside the VPK) are a separate obligation — see section 4.

## 3. Fresh-clone verification: the test nobody runs until CI does

The claim to make is not "it builds on my machine" but "a stranger can clone this repository,
reconstruct the pinned dependency tree from committed files alone, obtain the same patched tree, and
pass the packaging and content gates". That is a sequence, so test the sequence:

```sh
git clone https://github.com/<owner>/<repo>.git /tmp/stranger && cd /tmp/stranger
./tools/fetch_dusklight.sh /tmp/stranger_dsk      # from committed files only
diff -r --exclude=.git /tmp/stranger_dsk /path/to/known-good-tree   # expect no output
./tools/fetch_deps.sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DTPV_PACKAGE=ON
cmake --build build --target <name>-release.vpk-vpk -j"$(nproc)"
python3 tools/check_vpk.py         build/<name>-release.vpk
python3 tools/check_vpk_contents.py build/<name>-release.vpk
python3 tools/verify_release_vpks.py build/<name>-release.vpk build-timing/<name>-release.vpk
```

Do this **after pushing** and from a distinct directory, not from your working tree: that is the only
version of the test that exercises the committed state. `tp-vita` did it and found that the trees
matched byte for byte, which is the evidence its README states.

## 4. Build-variant identity, and the licences inside the VPK

Distinct title ids per variant, so two builds can sit on one console and an artifact is attributable:
`tp-vita` uses `TPLG00001` (release) and `TPLG30001` (timing-clean), with the variant encoded in the
digit field because a title id must be 4 letters plus 5 digits.

A VPK that links LGPL libraries must ship their notices. `Burnout-3-Takedown-Vita`'s packaging script
adds `licenses/` members for **vitaGL, vitaShaRK and FFmpeg** and says in the source comment that they
are "obligatorios al distribuir el ejecutable" — mandatory when distributing the executable. Copy that
habit: if the link line contains an LGPL component (FFmpeg, vitaShaRK), the package carries its
licence text, and the content gate is not the place to enforce it.

## 5. Unofficial-port conventions (from a public release)

`Burnout-3-Takedown-Vita` is a full-source unofficial port of a commercial Xbox game. Its README and
its release announcement are a good template for the *end-user* contract, and every element below is
visible in the source repository:

- **No game data, ever.** The README's first line is that it includes none and that you need your own
  PAL Xbox ISO. The port converts at install time (`extract-xiso`, then `ffmpeg` for the XMV videos),
  which also means the build is not reproducible without the user's own disc.
- **State the exact accepted input.** The README names the edition, the region and the SHA-1 of
  `default.xbe` (`0c1a7e6f…836d`), so a wrong dump fails with a clear message instead of a mysterious
  crash. This is the "state assumptions about the user's files" rule, made checkable.
- **List what actually works and what does not.** The announcement lists the working modes and says
  plainly that performance is not stable on every track and that there is no Xbox Live.
- **Prerequisites are exact.** HENkaku/Ensō, `libshacccg.suprx` in `ur0:data/` installed via
  ShaRKBR33D, about 4 GB free on `ux0:`, plus optional NoTrpDrm for system trophies.
- **Package the extras that make it feel native:** digital manual in `sce_sys/manual/` as one folder
  per language (`01` English, `03` Spanish — the console shows its own language's folder and falls
  back to the root), a trophy pack, a LiveArea opening video, and a `defecto/` folder of first-run
  defaults the game copies into `ux0:data/<name>/` (including a prewarmed vitaGL shader cache, which
  the source comments say exists because "sin ella la primera carrera da tirones" — without it the
  first race stutters).
- **Ship the patched dependencies as patches**, not as binaries: `patches/vitaGL-burnout3.patch`
  against a named vitaGL commit, and an FFmpeg build script. The same rule as section 2.

## 6. GitHub Actions for a Vita release

`galaxy-vita`'s `.github/workflows/release.yml` is the reference for the release side, and it is
small enough to read in full. What it does, and why each part matters:

- Triggers on tag push `v*`, and also on `main` when `cboc-release.json` or the VPK changes. On a tag
  the tag names the version; on `main` the version inside `cboc-release.json` is published once as
  `vX.Y`.
- **Skips a version already published** (`gh release view "$tag"`), so a re-run does not duplicate.
- **Checks the package against its release record**: the `sha256` in `cboc-release.json` must equal
  the committed VPK's hash, or the job fails. This is the guard that stops a release from shipping an
  artifact nobody verified.
- Release notes come from `docs/RELEASE-NOTES-<version>.md`, falling back to the top `# Version`
  section of the changelog.
- Publishes with `gh release create … --latest` and attaches the VPK, an install zip
  (`git archive`), the release record and `SHA256SUMS`.

`tp-vita`'s workflow covers the case galaxy-vita does not: it **builds** both deliverable VPKs and
attaches them, with a second trigger that must not publish. The rules below are the ones a workflow
for this skill should satisfy, each of which was a real defect in a first draft:

| Rule | Why |
|---|---|
| A tag push builds both VPKs and attaches them to that tag's release | a published release is backed by an artifact the workflow produced |
| `workflow_dispatch` produces run artifacts and publishes nothing | a build can be checked without creating a release |
| Do not declare an input no step reads | an `attach_to_release` boolean that nothing consumes is a switch that does nothing; delete it or wire it |
| Never call a text-gap checker on `build/CMakeFiles/<tgt>.dir/<tgt>.elf` | no such file exists; `check_text_gap.py` takes an ELF and CMake already runs it as a `POST_BUILD` hook on `$<TARGET_FILE:…>` |
| Assert the dependency reconstruction (pin, submodules, patched-file count) before building | a silently different tree builds and ships a different program |
| Pin the renderer package explicitly (`vdpm install "vitaGL <version>"`) | the port consumes a prebuilt `libvitaGL.a`; a channel update silently swaps the renderer |
| Verify with the vendored gates, then stage with release names and emit `SHA256SUMS.txt` | the notes and the artifacts must agree on names and digests |
| Mark prereleases `prerelease: true` while the port is not playable | an honest label is cheaper than a correction |

Two limits to state in the workflow, not only in the README: nothing built there has been run on a
Vita, and a CI-built VPK is not claimed to behave like a locally built one unless that was tested.
`tp-vita` writes both into the comments at the top of the file and into its release notes.

## 7. Release notes that survive scrutiny

The lead sentence decides whether the notes are trusted. `tp-vita` v0.1 opens with "First public
build. It boots, renders and reaches gameplay. It is not playable, and nothing here has run on a real
Vita." Then a table of what it does not do, install steps, a table of the two VPKs with their title
ids, and credits. Verify the published assets by re-downloading and matching `SHA256SUMS.txt`; do not
assume the upload preserved the local bytes.

`Burnout-3-Takedown-Vita` labels its release "preview release" and names the limitation (unstable
performance on some tracks, no Xbox Live). Both are the same discipline at different stages: say what
the artifact is not.

## 8. Sources, labelled

Every claim in this file and in `references/runtime.md` section 5d comes from one of these. They are
listed with their kind, because a release announcement and a source tree carry different weight: a
repository can be read and checked, an announcement is a claim you are repeating.

| URL (exact) | Kind | What it was used for |
|---|---|---|
| https://github.com/CBOC-Vita-Lab/galaxy-vita | source code + release announcement | `release.yml` structure and its sha256 guard; `docs/BUILDING.md` packaging members; `docs/PERFORMANCE.md` mode table; `docs/TECHNICAL.md` 3-core layout and shader pack |
| https://github.com/devnoname120/vita_cpu_tweaks | source code, MIT | prefetcher benchmark table, ACTLR/PL310 values, 3.60–3.74 range, `enable = once` safety net, ARM errata 765569 and 752271 |
| https://github.com/GrapheneCt/ThreadOptimizer | source code, MIT | `sceKernelCreateThreadForUser` hook, priority/affinity/stack rewrite, CRC16 name match, `CapUnlocker` + `ioPlus` requirement |
| https://github.com/GrapheneCt/VVNZRunner | source code, **no licence file** | Venezia RPC bridge and suspend lock, SPRAM/DMA payload limits, `VNZ_CORES` = 8, firmware prop layout |
| https://github.com/GrapheneCt/vitaAL | source code, **no licence file** | OpenAL 1.1 hardware path, 4-buffer limit, mono/stereo 8/16-bit, 0–192 kHz |
| https://github.com/fish47/FFmpeg-vita | source code, LGPL-2.1+ | `--enable-vita`, `--target-os=vita`, `aac_vita`/`mp3_vita`/`h264_vita`, CDRAM allocator contract |
| https://github.com/gt5juanpiquer-star/Burnout-3-Takedown-Vita | source code + release announcement | unofficial-port conventions, `licenses/` obligation, manual/trophy/`defecto/` packaging, patched-dependency practice |
| https://www.reddit.com/r/vitahacks/comments/1y2nyzu/ps_vita_developers_why_arent_the_venezia/ | community discussion | the developed Venezia measurements in `references/runtime.md` 5d; fetched via arctic-shift, the post itself was removed by moderators |
| https://www.reddit.com/r/VitaPiracy/comments/1ydedsv/release_burnout_3_takedown_vita_081_unofficial/ | release announcement | what a public release states: working modes, prerequisites, "preview release", no Xbox Live |

Two cautions about citing these:

- **A removed or edited post can still be read in an archive and must be labelled as such.** The
  Venezia thread carries `removal_type: moderator` in the archive record; its content is quoted because
  it is substantive and measurable, not because it is endorsed. Attribute it to the discussion and the
  date.
- **Two of these repositories ship no licence file.** Their source is readable and useful for
  understanding the hardware, but "no licence" is not "public domain": do not vendor their code into a
  port, and do not present a build that links them as redistributable without asking the author.
  `vita_cpu_tweaks` (MIT) and `ThreadOptimizer` (MIT) are the two that grant terms explicitly.
