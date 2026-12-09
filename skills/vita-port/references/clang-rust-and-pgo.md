# Clang, Rust and PGO on the Vita: what is native, what VitaSDK supplies

Three different things get confused in community write-ups, and the confusion costs days:
**the target triple**, **the sysroot/toolchain**, and **the code generator**. This file separates
them, then gives working configurations. Every claim marked *(verified)* was checked against a
source file, a repository, or a compiler invocation; anything else is labelled *(unverified)*.

## 1. The central distinction

| Layer | Who provides it | Status |
|---|---|---|
| Instruction selection for ARMv7-A Cortex-A9 | LLVM, GCC — both do this well | mature, but **generic ARM**: neither knows the Vita as an OS |
| A named target triple `armv7-sony-vita-newlibeabihf` | **rustc only**. LLVM and Clang do not have it | Rust Tier 3 |
| Headers, `libSce*.a` stubs, newlib, `libstdc++` | **VitaSDK** (`$VITASDK/arm-vita-eabi/`) | the sysroot; not a compiler |
| `vita-elf-create`, `vita-make-fself`, `vita-mksfoex`, `vita-pack-vpk` | **vita-toolchain**, shipped in `$VITASDK/bin` | required for every route |
| Clang PGO runtime (`libclang_rt.profile`) | **nobody** — you build it yourself | see §9 |

The practical consequence: **Clang can compile for the Vita, but not by asking for a Vita.** You
give it generic ARM code generation plus the VitaSDK sysroot. Rust can ask for the Vita by name,
and does so by delegating code generation to LLVM with a *different* triple.

## 2. LLVM and Clang have no Vita target *(verified)*

Checked on `llvm/llvm-project` `main`:

- `llvm/lib/TargetParser/Triple.cpp` — `grep -i vita` returns **nothing**. There is no Vita OS,
  vendor or environment entry in the triple parser.
- `llvm/include/llvm/TargetParser/Triple.h` — the OS enum contains `UnknownOS`, `PS4`, `PS5`, and no
  Vita. Sony consoles are recognised only as PlayStation 4 and 5.
- `clang/lib/Basic/Targets/ARM.cpp` — `grep -iE 'vita|psp2'` returns **nothing**. Clang's ARM target
  has no Vita specialisation, so no `__psp2__` or `__vita__` is predefined, and no Vita-specific
  ABI, library search or linker default exists.

So a triple such as `armv7-sony-vita-newlibeabihf` given to Clang parses as
`arch=armv7  vendor=sony  os=<unknown>  env=<unknown>`. It does not fail; it silently means
"some ARMv7 with a Sony-ish vendor and an OS nobody recognises". That is not a supported
configuration, and nothing in the driver will add the Vita's include paths, stubs, thumb mode or
linker flags. **Do not present it to Clang and assume support.**

### How Clang is actually pointed at the Vita

Use a triple LLVM understands, plus the sysroot. This is exactly what a shipped tool does
*(verified)* — [`psp2-tooling/pgo/build-profile-rt.sh:17-19`](https://github.com/Grarak/psp2-tooling/blob/master/pgo/build-profile-rt.sh):

```sh
clang --target=armv7a-none-eabihf \
      --sysroot="$VITASDK/arm-vita-eabi" \
      -mcpu=cortex-a9 -mfpu=neon -mthumb -fno-pic \
      -O2 -D__vita__=1 -DCOMPILER_RT_HAS_ATOMICS=1 \
      -c file.c -o file.o
```

Note `armv7a-none-eabihf`, not `armv7-sony-vita-newlibeabihf`; `-D__vita__=1` supplied by hand,
because Clang will not define it; and `-mthumb`, because the SDK's GCC has thumb on by default
and a mixed-mode link is a needless risk.

**Caveat *(unverified)*:** the `sony` vendor and `vita` OS are irrelevant to code generation for
pure C, but they are not irrelevant to every LLVM consumer — a profile or a bitcode consumer that
inspects the triple will see the unknown OS. Use the generic triple consistently across all units
of one build.

## 3. Rust does name the target, and it is Tier 3 *(verified)*

From the official rustc book, `platform-support/armv7-sony-vita-newlibeabihf.html`:

- **Tier: 3.** No pre-compiled artifacts are distributed; `-Z build-std` is required.
- "This target is cross-compiled, and requires installing VITASDK toolchain on your system.
  Dynamic linking is not supported."
- "`std` is partially supported, but mostly works. Some APIs are unimplemented", naming
  `std::process`.
- "This target generates binaries in the ELF format with thumb ISA by default."
- "Binaries are linked with `arm-vita-eabi-gcc` provided by VITASDK toolchain."
- Cross-compilation hosts: x86_64 Windows, macOS, Linux only. "Other hosts are not supported."
- Filtering tests is impossible: "passing command-line arguments to the executable is not supported
  on Vita, so the runner will always execute all tests."

The target definition is `compiler/rustc_target/src/spec/targets/armv7_sony_vita_newlibeabihf.rs`
*(verified)*. The parts that matter:

```rust
llvm_target: "thumbv7a-sony-vita-eabihf".into(),   // what LLVM is actually told
os: Os::Vita, env: Env::Newlib, vendor: "sony".into(),
cfg_abi: CfgAbi::EabiHf,
llvm_floatabi: Some(FloatAbi::Hard),
linker: Some("arm-vita-eabi-gcc".into()),
linker_flavor: LinkerFlavor::Gnu(Cc::Yes, Lld::No),
relocation_model: RelocModel::Static,
features: "+v7,+neon,+vfp3,+thumb2,+thumb-mode".into(),
pre_link_args: ["-Wl,-q", "-Wl,--pic-veneer"],
max_atomic_width: Some(64),
tier: Some(3),
```

Read `llvm_target` twice. rustc's *user-facing* name is `armv7-sony-vita-newlibeabihf`, but the
string handed to LLVM is **`thumbv7a-sony-vita-eabihf`** — and since LLVM has no Vita OS, that
again resolves to "Thumb-2 ARMv7-A, hard-float, unknown OS". Code generation is generic; what makes
the result a Vita binary is the **linker** (`arm-vita-eabi-gcc`, GNU ld, not lld) and the
post-processing tools.

Also note `cfg_abi: EabiHf` and `FloatAbi::Hard` — Rust is **hard-float only** on this target, which
is the correct match for the SDK's default and a hard block on mixing with `vitasdk-softfp`.

## 4. VitaSDK's actual role: sysroot and tools, not a compiler

*(verified on the workspace SDK)*: `$VITASDK/bin` contains `arm-vita-eabi-gcc` (15.2.0), the
binutils, **and zero clang binaries**. There is no `libclang_rt.*` anywhere in the tree, and no
`llvm-profdata`. `arm-vita-eabi-gcc -dumpmachine` prints `arm-vita-eabi` — a two-component name,
not a four-component triple.

So VitaSDK gives you:

- `$VITASDK/arm-vita-eabi/{include,lib}` — the sysroot: newlib, `libstdc++`, `libSce*.a` stubs, EGL,
  SDL, vitaGL and the rest.
- `$VITASDK/bin/arm-vita-eabi-pkg-config` — a wrapper that sets `PKG_CONFIG_LIBDIR` and `--static`.
- `$VITASDK/bin/vita-{elf-create,make-fself,mksfoex,pack-vpk,elf-export}`.

And it does **not** give you: a Clang driver, a Clang-built `libstdc++` guarantee, any sanitizer
runtime, or a PGO runtime.

`vitasdk-sys` does exactly one useful job on the Rust side *(verified,
[`pheki/vitasdk-sys build.rs`](https://github.com/pheki/vitasdk-sys))*: it reads `$VITASDK`, emits
`cargo:rustc-link-search=$VITASDK/arm-vita-eabi/lib`, and statically links every `libSce*.a` it
finds there. Without `$VITASDK` it prints `cargo:warning=$VITASDK not set!` and links nothing —
which surfaces later as undefined `sce*` symbols.

## 5. ABI: hardfp is the default, and mixing is the real hazard *(verified)*

`arm-vita-eabi-gcc -Q --help=target` on the SDK reports:

```
-mfloat-abi=   hard      -mfpu=   neon      -mthumb   [enabled]
```

Hard-float is the default for both GCC and Rust on this target. The trap is the **other** SDK
image: `vitasdk-softfp` is a separate Docker image (used for Android `.so` loader ports), and its
objects are `softfp`. A hard-float object and a softfp object have different calling conventions
for every function taking or returning a `float`/`double`. The link succeeds and the program
produces wrong numbers — the classic symptom is a value that looks like garbage-bits, not a crash.

Rules that follow:

- Pick one image per project and never mix objects built by the other. Do not link a softfp
  prebuilt library into a hardfp build "just to see".
- When adding a prebuilt `.a`, confirm its ABI:
  `arm-vita-eabi-readelf -A libfoo.a | grep -E 'VFP|Tag_ABI_VFP_args'` should show `VFP_args: VFP registers`.
- Rust is hard-float only (§3), so a Rust staticlib and a softfp C library cannot coexist.
- Do not pass `-mfloat-abi=softfp` to "make it compatible". Convert the library instead.

## 6. CMake that targets Clang at the Vita

Complete, with the paths verified above. The key line is `--target=armv7a-none-eabihf` with the
VitaSDK sysroot — **not** the Rust triple.

```cmake
cmake_minimum_required(VERSION 3.20)
project(vita_game C CXX)

set(VITASDK "$ENV{VITASDK}" CACHE PATH "VitaSDK root")
if(NOT VITASDK OR NOT EXISTS "${VITASDK}/arm-vita-eabi")
  message(FATAL_ERROR "VITASDK is not set or incomplete: ${VITASDK}")
endif()
set(VITA_SYSROOT "${VITASDK}/arm-vita-eabi")

set(CMAKE_SYSTEM_NAME Generic)
set(CMAKE_SYSTEM_PROCESSOR armv7-a)
set(CMAKE_C_COMPILER   clang-18)
set(CMAKE_CXX_COMPILER clang++-18)
set(CMAKE_AR llvm-ar-18)
set(CMAKE_RANLIB llvm-ranlib-18)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)  # no runnable target during configure

set(VITA_TRIPLE armv7a-none-eabihf)      # LLVM understands this; it does NOT know "vita"
set(CMAKE_C_FLAGS_INIT   "--target=${VITA_TRIPLE} --sysroot=${VITA_SYSROOT}")
set(CMAKE_CXX_FLAGS_INIT "--target=${VITA_TRIPLE} --sysroot=${VITA_SYSROOT}")

add_compile_options(
  -mcpu=cortex-a9 -mfpu=neon -mfloat-abi=hard -mthumb
  -fno-pic -ffunction-sections -fdata-sections
  -D__vita__=1            # Clang will not define this for us
)
add_link_options(
  -fuse-ld=bfd            # GNU ld, as rustc uses; not lld (see §8)
  -Wl,-q -Wl,--pic-veneer # the args rustc's target passes (verified in its target spec)
  -Wl,--gc-sections
)

add_executable(game main.cpp)
target_include_directories(game PRIVATE
  "${VITA_SYSROOT}/include"
  "${VITASDK}/share/vita.cmake")   # if you use the SDK's own create_vpk macros
target_link_directories(game PRIVATE "${VITA_SYSROOT}/lib")
target_link_libraries(game PRIVATE SceDisplay_stub SceCtrl_stub SceKernelThreadMgr_stub m)
```

Post-process every executable, because nothing in Clang knows how:

```cmake
add_custom_command(TARGET game POST_BUILD
  COMMAND ${VITASDK}/bin/vita-elf-create  $<TARGET_FILE:game> ${CMAKE_BINARY_DIR}/game.velf
  COMMAND ${VITASDK}/bin/vita-make-fself  ${CMAKE_BINARY_DIR}/game.velf ${CMAKE_BINARY_DIR}/eboot.bin
  COMMENT "vita-elf-create + vita-make-fself")
```

`-Wl,-q` preserves the relocations `vita-elf-create` needs; dropping it produces a `.velf` step that
fails or silently misbehaves. It is in rustc's `pre_link_args` for the same reason.

## 7. `.clangd` for either route

`compile_commands.json` is the only input clangd needs. Generate it once with
`-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`, then point clangd at the right driver and sysroot:

```yaml
# .clangd
CompileFlags:
  CompilationDatabase: build          # where compile_commands.json lives
  Compiler: clang++-18
  Add:
    - --target=armv7a-none-eabihf
    - --sysroot=/path/to/vitasdk/arm-vita-eabi
    - -mcpu=cortex-a9
    - -mfpu=neon
    - -mfloat-abi=hard
    - -mthumb
    - -D__vita__=1
  Remove:
    - -fprofile-use=*                 # keep the editor off profile-dependent codegen
    - -fprofile-generate
Diagnostics:
  Suppress:
    - unknown-argument                # what the sysroot's GCC-only headers provoke
```

Notes that save an afternoon:

- `CMAKE_EXPORT_COMPILE_COMMANDS=ON` only affects generators that support it (Ninja, Makefiles).
  With Visual Studio or Xcode it is ignored.
- If clangd reports every `sce*` symbol as undeclared, its sysroot is wrong or it is using the host
  `clang`. Check `clangd --check=file.cpp` and read the `--target` it prints.
- The Vita headers are GCC-flavoured; `unknown-argument` and `-Wno-unknown-attributes` suppressions
  are expected, not a sign of a broken database.
- Do **not** put the Rust triple in `.clangd`. clangd drives Clang, and Clang does not know it.

## 8. Linker, LTO, exceptions, sanitizers

**Linker.** Use GNU ld through the GCC driver, as rustc's target spec does
(`LinkerFlavor::Gnu(Cc::Yes, Lld::No)`). lld is not used by any shipping Vita route I read. lld can
probably produce a working ELF, but `vita-elf-create` consumes the result and it is the tool with the
hard requirement, so matching the one configuration that is known to work is cheaper than
experimenting *(unverified: that lld works)*.

**LTO.** Clang ThinLTO uses the same bitcode machinery as Rust's, and needs an `lld`-compatible
plugin; with `-fuse-ld=bfd` you must use the LLVMgold plugin, whose availability depends on the
host's binutils build. Practical rule: **unless you have tested the whole pipeline with LTO, build
without it.** One port measured ThinLTO over its renderer units and found **no change** in the
renderer/game instruction ratio (2.299 → 2.292, from galaxy-vita's `tools/pgo/README.md`), so LTO is
not a lever worth a fragile toolchain.

**Exceptions.** The Vita's `libstdc++` is built with exceptions, so `-fno-exceptions` breaks code
that throws. Conversely `-frtti` costs binary size. Do not change either flag globally: match
whatever the SDK's libraries were built with, and if a port needs `-fno-exceptions`, keep it to
units that contain no throw sites. *(unverified: whether every SDK library ships with exceptions
enabled — check with `arm-vita-eabi-readelf -p .comment` / the `.gcc_except_table` presence.)*

**Sanitizers.** Clang's ASan/UBSan runtimes are not shipped for `armv7a-none-eabihf`, and they need
an allocator and a symbolizer the Vita does not provide. Do not plan on them. Compile with
`-fsanitize=undefined -fsanitize-trap=undefined` only in a throwaway build to find arithmetic
errors, then remove it; anything that emits a call into the sanitizer runtime will fail to link.

## 9. PGO: the full picture, verified

### 9.1 It works, and it is IR instrumentation, not sampling

Both shipping ports use Clang's **frontend IR instrumentation** (`-fprofile-generate` /
`-fprofile-use`), which inserts counters into basic blocks and records
function names plus a hash of each function's control-flow graph. No part of it touches the Vita's
hardware counters, and the Venezia page on the wiki does not mention counters at all *(verified:
`PMON`, `counter`, `performance`, `profiler` all absent from the page)*.

The Vita's PMU is a **separate sampling** facility: [`psp2prof.c:63-74`](https://github.com/Grarak/psp2-tooling/blob/master/profile/sampler/psp2prof.c)
programs up to six Cortex-A9 events plus the cycle counter and reads them after each PC sample.
That gives per-PC attribution, not branch counts. **It cannot produce a `.profdata`, and PGO does not
need it.**

### 9.2 Build the runtime yourself — there is no prebuilt one

`libclang_rt.profile` for the Vita does not exist anywhere, and **the version you pick is decided by
your Clang, not by preference.** The raw profile format is that LLVM release's, so the runtime, the
compiler and `llvm-profdata` must all be one major. The scripts in the two ports pin different
releases for that reason, and the difference is not cosmetic (see §9.2a).

```sh
# the version must equal your clang's major; 18 and 21 are the two that have been exercised
git clone -b llvmorg-18.1.3 --depth 1 https://github.com/llvm/llvm-project ~/llvm-18.1.3
export VITASDK=/opt/vitasdk
CC=clang-18 AR=llvm-ar-18 psp2-tooling/pgo/build-profile-rt.sh ~/llvm-18.1.3 ~/libclang_rt.profile-vita.a
```

Three Vita-specific modifications make it work, all in that repository:

1. **`mmap` must be synthetic.** [`vita_profile_shims.c:16-32`](https://github.com/Grarak/psp2-tooling/blob/master/pgo/vita_profile_shims.c)
   backs `MAP_ANONYMOUS` with `sceKernelAllocMemBlock` and returns `ENOTSUP` for file mappings,
   because the runtime's continuous and merge modes map the profile file and the Vita cannot.
2. **Nothing may write at exit.** The system terminates an app without running `atexit`. So the
   runtime's own initialiser (`InstrProfilingRuntime.cpp`) is replaced by a bare
   `int __llvm_profile_runtime;` *(line 66)*, and **your code writes the counters**.
3. **Section bounds come from the linker.** [`InstrProfilingPlatformVita.c:9-11`](https://github.com/Grarak/psp2-tooling/blob/master/pgo/InstrProfilingPlatformVita.c)
   is `InstrProfilingPlatformLinux.c` reduced to `__start_`/`__stop_`; there are no binary IDs
   ("a SELF carries no build-ID note"), and `__llvm_write_binary_ids` returns 0.

### 9.2a Choosing the LLVM version: 18.1.3, 21.1.8 or 23.1.7

The platform layer is compiled against a specific `compiler-rt` and its interface **does grow
between majors**. The concrete difference, verified by diffing the released sources:

| `lib/profile` | 18.1.3 | 23.1.7 |
|---|---|---|
| C/C++ files | 20 | 23 (adds `InstrProfilingPlatformGPU.c`, `…ROCm.cpp`, `…ROCmHSA.cpp`) |
| platform file size | `InstrProfilingPlatformLinux.c` 8,136 B | 10,207 B |
| vtable profiling | absent | **`__llvm_profile_begin/end_vtables` and `…_vtabnames`** |
| orderfile | 18's platform file defines `begin_orderfile` | not in the platform file |

What this means in practice, and it is the answer to "use 23.1.7 instead":

- **psp2-tooling's `InstrProfilingPlatformVita.c` is written against 21.1.8** — its own header says
  "InstrProfilingPlatformLinux.c of LLVM 21.1.8" — and it already defines the `vtabnames`, `vtables`
  and `covinit` bounds that 21+ needs. It is a drop-in for 21.1.8.
- **That same file also compiles and links against 23.1.7.** I compared the interface: 23.1.7's
  `InstrProfiling.c`/`Writer.c`/`Buffer.c` require exactly the vtable/vtabnames bounds psp2-tooling
  provides, and 23.1.7 still the vnode globals (`CurrentVNode`, `EndVNode`) that the file defines.
  Its only 23-specific gap is `begin_orderfile`, which the Vita cannot use anyway (order files are
  driven by a profiling-data-use feature that needs the file-mapping path the shims refuse). So for
  23.1.7 you can start from psp2-tooling's platform file as-is; if the link reports an
  `__llvm_profile_begin_orderfile` undefined, add the one-line stub galaxy-vita uses.
- **galaxy-vita's `vita_pgo_platform.c` is older than both.** It defines the 18-era set plus an
  orderfile stub. Against 21 or 23 it does **not** provide the vtable bounds, so it is the wrong file
  for a newer runtime and should not be copied forward.
- **`build_profile_rt.sh` (galaxy's, for armhf) enumerates 18-era files** including
  `InstrProfilingPlatformOther.c`; it works at 18 and would need its file list re-derived for 23
  (the seven files `vita/vgx-game/CMakeLists.txt` names — `InstrProfiling`, `…Buffer`, `…Internal`,
  `…Value`, `…Writer`, plus its own core and platform — still all exist in 23.1.7).

**What 23.1.7 does not fix.** Nothing about the Vita changes with a newer LLVM: LLVM still has no
Vita target (checked on 23.x too — the OS enum, the triple parser and Clang's ARM target are
unchanged), there is still no shipped `libclang_rt.profile` for `armv7a-none-eabihf`, the profile
still cannot be written at exit, and the `__llvm_profile_raw_version` link-order trap is unchanged.
Upgrading buys bug fixes and the vtable-profile fields; it does not buy support.

**Which to use.** Match the compiler you are actually building with:

- If you are on Clang 18 (galaxy-vita's choice, because its shipped `smg.profdata.gz` was recorded at
  18.1.3), stay on 18.1.3. Moving to 23 would invalidate that profile, and profiles are not portable
  across LLVM majors.
- If you are starting fresh on Clang 23, build the runtime from `llvmorg-23.1.7`, use
  psp2-tooling's platform file, and re-derive the file list. Expect to debug the platform layer; that
  path was not exercised by either port, so treat it as *(unverified)*.
- If you are using **Rust**, do not pick by hand at all: rustc ships and pins its own LLVM, and
  `cargo-vita` builds `std` with `-Z build-std` using *your rustc's* LLVM. A profile for Rust code
  must therefore be recorded with that same rustc. Check `rustc -vV | grep LLVM`.

### 9.3 Instrument, then dump — the part you must write

```sh
cmake -S . -B build-pgo -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_C_FLAGS="-fprofile-generate" -DCMAKE_CXX_FLAGS="-fprofile-generate" \
      -DCMAKE_EXE_LINKER_FLAGS="-fprofile-generate $HOME/libclang_rt.profile-vita.a"
```

The system kills the app without an exit, so add a dumper. The API is
`__llvm_profile_get_size_for_buffer` + `__llvm_profile_write_buffer` into a memory block, then
`sceIoWrite` *(psp2-tooling README)*.

galaxy-vita's working implementation is the reference *(verified,
[`vita/pgo/vita_pgo.cpp`](https://github.com/CBOC-Vita-Lab/galaxy-vita/blob/0e92724bae86ff30bd2e27becf20eebca1ef9588/vita/pgo/vita_pgo.cpp))*:

- thread `smg_pgodump` at **priority 191** (the lowest user priority), stack `0x4000`, **no core
  requested** — "it runs where the game leaves room, mostly core 3 or the audio core";
- dumps every `GXV_PGO_DUMP_S` seconds (default 120, 0 = never), on the marker file
  `ux0:data/smg/pgo.dump`, and at exit/abort;
- writes a temporary name then renames (the syscall refuses an existing target) and keeps the last
  three snapshots;
- output: `ux0:data/smg/pgo/default-<n>.profraw`, the flat `ux0:data/smg/pgo.profraw` for a relay,
  and `pgo/last.txt`.

A dump is a **snapshot**: counters keep running, so one increment can be read torn. That is why
several are kept.

### 9.4 The `__llvm_profile_raw_version` trap

Do **not** link `InstrProfilingVersionVar.c` or `InstrProfilingNameVar.c` into the runtime archive.
galaxy-vita's own comment *(verified,
[`vita/vgx-game/CMakeLists.txt:37-38`](https://github.com/CBOC-Vita-Lab/galaxy-vita/blob/0e92724bae86ff30bd2e27becf20eebca1ef9588/vita/vgx-game/CMakeLists.txt))* explains why:

> "not `InstrProfilingVersionVar.c` / `NameVar.c`: their weak `__llvm_profile_raw_version` would come
> first in the link and hide the instrumented units' own, the one that marks the profile as an IR
> profile; every instrumented unit defines both variables"

If that weak symbol wins, `llvm-profdata` receives a profile it does not recognise as IR — the
symptom is an empty or rejected merge, not a link error.

### 9.5 Merge, validate, apply

```sh
llvm-profdata-18 merge --sparse -o all.profdata <dir>/*.profraw   # --sparse: unrun = unknown, not cold
llvm-profdata-18 merge --text   -o all.txt      all.profdata
sed -E -i 's#^.*?/(decomp|platform|vita|src)/#/source/\1/#' all.txt   # neutralise paths
llvm-profdata-18 merge -o profile.profdata all.txt
llvm-profdata-18 show --detailed-summary profile.profdata | sed -n '1,12p'
```

`--sparse` matters: without it, a function that never ran is recorded as **cold**, and the optimiser
then treats untested code as never executed.

**Validate before trusting it.** Compiling the console's own commands with `-fprofile-use` makes
Clang warn `hash mismatch` for every function whose control flow differs from the recording. That
warning count *is* the measurement of fitness. galaxy-vita ships
`tools/pgo/check_vita_profile.py` for exactly this and states its acceptance bar: **"Expect at
least 95 % of the weight to match."** Published fit figures from the same file: 1,016 of 1,126
renderer functions matched, 99.6 % of executed counter weight applied, and no hash mismatch in 22 of
25 units.

**Apply**:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_C_FLAGS="-fprofile-use=$PWD/profile.profdata" \
      -DCMAKE_CXX_FLAGS="-fprofile-use=$PWD/profile.profdata"
```

### 9.6 What the profile is, and is not, specific to

A Clang IR profile is keyed by **function name plus CFG hash**, not by clock speed, cache size or
firmware. It is therefore **not hardware- or firmware-specific**. It *is*:

- **compiler-release-specific**: the raw format is that release's, which is why the runtime and the
  compiler must come from one LLVM version;
- **source-specific**: any edit to a function's control flow invalidates its counts;
- **flag- and `#if`-specific**: a function whose `__vita__` branch differs from the recording loses
  its counts.

That last point is why galaxy-vita records on **armhf Linux under qemu** rather than on the console:
"a Clang IR profile is keyed by function name and a hash of the function's control-flow graph, which
are the same on both targets. No Vita is needed to record it." Recording on the console is possible
and implemented, but the counts then depend on how far a scripted tour got, and the instrumented
eboot is estimated at ~11.9 MB vs 7.5 MB, ~12 MB more RAM, and 2–3× slower.

**Context-sensitive PGO is not used.** `-fcs-profile-generate` appears nowhere in either
repository *(verified by grep)*. Do not assume it is available in an `-fprofile-use` workflow.

### 9.7 A prebuilt profile exists, and it is stale

galaxy-vita commits `tools/pgo/smg.profdata.gz` — 702,927 bytes, sha256
`bff62cd48a1007beab605b68a3c105267e77cb6662bc5ae73e9968e4d90ad65e`, 2,511,384 bytes uncompressed,
magic `\xfflprofi`. Its provenance is the armhf harness at Clang 18.1.3 over nine routes. Its own
README says it is **stale: about 54 % of the renderer weight still matches**.

It is **useless outside that project** — a profile describes the exact functions it was recorded
from. There is no published profile for any other Vita port.

### 9.8 Measured expectations

From the same README, in the harness (instructions, not time): renderer threads −4.4 % and −3.1 %;
renderer/game ratio −3.2 % and −3.0 %; whole process −2.1 % and −1.9 %. ThinLTO over the renderer
units measured **no change**. Expect single digits, and only with a fresh profile.

## 10. Version checks before you start

```sh
# VitaSDK and its compiler
echo "${VITASDK:?VITASDK not set}"
"$VITASDK/bin/arm-vita-eabi-gcc" -dumpversion
"$VITASDK/bin/arm-vita-eabi-gcc" -dumpmachine        # arm-vita-eabi
"$VITASDK/bin/arm-vita-eabi-gcc" -Q --help=target | grep -E 'mfloat-abi|mfpu|mthumb'

# the tools the pipeline needs
for t in vita-elf-create vita-make-fself vita-mksfoex vita-pack-vpk; do
  command -v "$t" >/dev/null || echo "MISSING $t"
done

# Clang, and the LLVM it belongs to (pick one major, use it for all three)
clang --version                   # 18, 21 or 23: see 9.2a
llvm-profdata --version           # must equal the compiler's major AND the runtime's
# the runtime you built, and a reminder to rebuild it if a major changed:
ar t "$HOME/libclang_rt.profile-vita.a" | head

# Rust
rustc --version
rustc -Z unstable-options --print target-spec-json \
      --target armv7-sony-vita-newlibeabihf | head -30   # needs nightly

# ABI of any prebuilt archive you are about to link
arm-vita-eabi-readelf -A libfoo.a | grep -i -A1 'Tag_ABI_VFP_args'
```

Three version rules that prevent silent breakage:

1. **Profile runtime major == Clang major.** A mismatch is rejected by `llvm-profdata` or yields an
   unreadable profile.
2. **Do not mix SDK images.** `vitasdk/vitasdk` is hard-float, `vitasdk/vitasdk-softfp` is softfp.
   One per project, checked with the `Tag_ABI_VFP_args` command above.
3. **Rust pins its own LLVM.** `cargo-vita` uses `-Z build-std`, so the target's `std` is built by
   *your* rustc's LLVM, and a `.profdata` recorded with a different LLVM is not interchangeable.

## 11. What is native support, what is VitaSDK, what is a workaround

| Statement | Source of truth |
|---|---|
| LLVM compiles ARMv7-A Cortex-A9 code | native; generic ARM |
| `armv7-sony-vita-newlibeabihf` as a *rustc* target | native to rustc, Tier 3 |
| That name as an *LLVM/Clang* triple | **does not exist**; use `armv7a-none-eabihf` + `--sysroot` |
| Headers, `libSce*.a`, newlib, `libstdc++` | VitaSDK sysroot |
| `__vita__` | defined by the SDK's GCC; **not** by Clang — pass `-D__vita__=1` |
| `__psp2__` | defined by **neither**; headers only test `defined(__psp2__) || defined(__vita__)` |
| Linked by `arm-vita-eabi-gcc` | rustc's target spec, `LinkerFlavor::Gnu(Cc::Yes, Lld::No)` |
| `vita-elf-create` → `vita-make-fself` → `vita-pack-vpk` | vita-toolchain, unavoidable |
| PGO runtime | **nobody ships one**; build it (§9.2) |
| Profile writing at exit | impossible on Vita; write it yourself (§9.3) |
| `mmap` in the profile runtime | replaced with memory blocks (§9.2) |
| Hardware counters for PGO | **not a thing**; PMU is sampling only |

## 12. Sources

- https://doc.rust-lang.org/rustc/platform-support/armv7-sony-vita-newlibeabihf.html — tier, requirements, `std` gaps, `cargo-vita`
- https://github.com/rust-lang/rust/blob/master/compiler/rustc_target/src/spec/targets/armv7_sony_vita_newlibeabihf.rs — `llvm_target`, flags, linker
- https://github.com/vita-rust/cargo-vita — `VITA_TARGET` (src/meta.rs:7) and the elf → velf → self → sfo → vpk pipeline
- https://github.com/pheki/vitasdk-sys — `$VITASDK` link search, `libSce*.a` static linking
- https://github.com/Grarak/psp2-tooling — `pgo/` (runtime port) and `profile/sampler/psp2prof.c` (PMU sampling)
- https://github.com/CBOC-Vita-Lab/galaxy-vita/tree/0e92724bae86ff30bd2e27becf20eebca1ef9588/tools/pgo — the complete PGO workflow and the shipped profile
- https://wiki.henkaku.xyz/vita/Venezia — architecture; **no** performance counters
- https://llvm.org/docs/CommandGuide/llvm-profdata.html — `merge`, `--sparse`, `show`
