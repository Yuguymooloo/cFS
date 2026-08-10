# CLAUDE.md

NASA cFS bundle. `cfe/`, `osal/`, `psp/`, and each `apps/*` are separate upstream
repos pinned by the bundle — don't edit them. Changes go in mission defs or a new app.

## Build

Config: `native_std`. Each config builds into its own `build-<config>/`.

```sh
make native_std.prep
make native_std
make native_std-install
cd build-native_std/exe/cpu1 && ./core-cpu1
```

Check target names against the top-level `Makefile`.

## Rules

- Mission config lives in the defs dir (`targets.cmake`, `cfe_msgids.h`,
  `cfe_platform_cfg.h`). Prep failures after a defs edit are a file in there.
- A new app needs its own `CMakeLists.txt` **and** an entry in `targets.cmake`.
- Use OSAL, not POSIX: `OS_TaskCreate`, `OS_printf`, `OS_MutSemTake`.
- Check every `int32` return against `CFE_SUCCESS`; report via `CFE_EVS_SendEvent`.
- App shape: `<App>_Main` → init → `CFE_ES_RunLoop` loop → `CFE_SB_ReceiveBuffer`.
  No explicit ES registration call — apps are auto-registered before the entry point.
- No dynamic allocation after init.
- Tables: edit the `.c` source, not the `elf2cfetbl` output.
- Never commit `build-*/`.

Match `apps/sample_app` conventions over generic C.

## Where things live (check here before grepping)

cFE core API headers — all in `modules/core_api/fsw/inc/`:
`cfe_es.h` `cfe_evs.h` `cfe_fs.h` `cfe_msg.h` `cfe_resourceid.h` `cfe_sb.h`
`cfe_tbl.h` `cfe_time.h`. `cfe.h` pulls in everything incl. OSAL, PSP, mission cfg.

Core module layout: `modules/<mod>/fsw/inc` (public), `fsw/src` (impl + private
headers), `ut-stubs`, `ut-coverage`, `eds`. Modules: `es evs fs msg sb sbr tbl
time resourceid core_api core_private`.

App layout: `config/` `eds/` `fsw/inc/` `fsw/src/` `tables/`.

Every file is prefixed with the module name. To find X, go straight to:

| Need | File |
| --- | --- |
| Command/function codes | `<mod>_fcncodes.h` |
| CMD/TLM payload defs | `<mod>_msgdefs.h` |
| CMD/TLM message structs | `<mod>_msgstruct.h` |
| Table payload defs / structs | `<mod>_tbldefs.h` / `<mod>_tblstruct.h` |
| EVS event IDs | `<mod>_eventids.h` |
| SB message IDs | `<mod>_msgids.h` |
| Perf IDs | `<mod>_perfids.h` |
| Version | `<mod>_version.h` |
| Compile-time cfg checks | `<mod>_verify.h` |
| Entry point / main loop | `<mod>_app.[ch]` |
| Command processors | `<mod>_cmds.[ch]` |
| Command dispatch (TaskPipe) | `<mod>_dispatch.[ch]` |

Config scope, narrowest to broadest — narrow may depend on broad, never reverse:
`<mod>_internal_cfg.h` (platform) → `<mod>_interface_cfg.h` / `<mod>_global_cfg.h`
(mission). Combination headers: `<mod>_msg.h`, `<mod>_tbl.h`, `<mod>_mission_cfg.h`,
`<mod>_platform_cfg.h`.

Config files ship as `config/default_<mod>_*.h`. To override, copy into the `_defs`
dir **without** the `default_` prefix — CMake prefers that copy. Don't edit the
default in place.

INTERFACE-scope headers (`fcncodes`, `msgdefs`, `msgstruct`, `tbldefs`, `tblstruct`,
`interface_cfg`, `eventids`) define the inter-processor contract. Changing them
breaks ground systems and test scripts. If EDS is enabled, these are generated from
`eds/<mod>.xml` — edit the XML, not the headers.
