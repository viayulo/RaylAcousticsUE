# Unreal Engine project rules

## Project settings

- UE `5.9` (`<version>`), C++20. Default `<name>` and test prefix `<tests>` to the `.uproject` basename.
- All maps require One File Per Actor (OFPA).
- Linear Git history, no LFS locking.
- Resolve `UE_ROOT` in order from gitignored `AGENTS.local.md`, `$env:UE_ROOT`, `%USERPROFILE%/Epic Games/UE_<version>`,
  then `C:/Program Files/Epic Games/UE_<version>`. If required but missing, stop and ask. Never scan disks.

## Boundaries

- Edit `UE_ROOT`, `Config/*.ini`, or third-party plugins only on explicit request.
- Limit engine searches to specific modules or headers. Exclude `Binaries/`, `Intermediate/`, `Saved/`,
  `DerivedDataCache/`, `.vs/`, `.idea/`, `__ExternalActors__/`, and `__ExternalObjects__/`.
- Ask before destructive Git operations or history rewrites. Stop and ask on rebase conflicts. Never change LFS rules.

## Assets and Editor

- Access `.uasset`, `.umap`, and external actor/object files only via Editor, Editor Python, or commandlets.
  Prefer Unreal MCP for inspection when connected.
- Verify actors in the Editor before selective staging, reverts, or conflict resolution.
  Never infer identity from hashes or assume `Actor->GetPackage()` is the level.
- Before scripted asset changes, run `git status`, scope targets, and remind the user to pull and coordinate shared edits.
  Preview batches with `--dry-run` or logs.
- For OFPA, save only modified actor packages unless the level itself changes.
- For art, Blueprint, Material, Niagara, UI, or Editor Python, leave `Source/` and `Config/` untouched.
  Give exact graph nodes, pin types, and Details paths.
- Keep raw DCC files outside `Content/`. No production references to `/Game/Developers/` or `Engine/Content/`.

## C++ and plugins

- Strict IWYU. Never include `CoreMinimal.h`, `Engine.h`, `UnrealEd.h`, or `Slate.h`. Verify nontrivial APIs in engine headers.
- Preserve `BuildSettingsVersion.Latest`, `EngineIncludeOrderVersion.Latest`, and `PCHUsageMode.UseExplicitOrSharedPCHs`.
- Prefer `{}` unless it changes overload resolution or conflicts with UHT.
- Prefer `UE_LOGFMT` and UBT collection expressions. Omit boilerplate headers.
- For exports, prefer `#define UE_API <MODULE>_API` after all includes and `#undef UE_API` at EOF.
- Flag contract conflicts before changing behavior and `CoreRedirects` impact before reflected renames or moves.
  Never suppress deprecations.
- After verification, update only affected sections of existing `Plugins/<Name>/Docs/` files.

## C++ verification

- `Build.bat <name>Editor Win64 Development -Project="<uproject-path>" -WaitMutex -FromMsBuild`
  Stop on Editor-locked DLLs. No Live Coding after header or UHT changes.
- `UnrealEditor-Cmd.exe "<uproject-path>" -ExecCmds="Automation RunTests <tests>" -TestExit="Automation Test Queue Empty"`
  `-unattended -nopause -nop4 -nosplash -stdout -FullStdOutLogOutput`.
- Add `-NullRHI` unless tests require rendering. Add `-NoSound` for pure C++/solver tests only. Report zero matches.
