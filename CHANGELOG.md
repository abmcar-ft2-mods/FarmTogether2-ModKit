# Changelog

## 1.0.5 - 2026-12-07

- Pass the test project to `dotnet test` as a positional argument so Visual Studio Test projects still run under the .NET 10 SDK.

## 1.0.4 - 2026-12-07

- Record Steam build `26706497` as the supported interop fingerprint for every mod.
- Allow `supported-builds.json` to list the one installed build when every mod selects it.
- Update `FarmTile.IsVehicleCompatible` and `LocalPlayer.UpdateFarmTiles` to `MoveOrRecycleMode` plus the separate recycle flag, and add the third `TractorWorkInterval` argument.
- Record `FarmhandView.lastStateChangeTime` as a `double`. Drop contract entries no current plugin references: `StageParameters.IsOnline` and `MilkCharacterController.KinematicCharacterController_ICharacterController_UpdateVelocity`.
- Insert `PlantableItemDefinition` between `HarvestItemDefinition` and `CropDefinition`. `FarmResourceType.Count` is 53.
- Reference `System.Security.Cryptography.Pkcs` 8.0.2 so the locked build does not fail on the 8.0.1 advisories.

## 1.0.3 - 2026-08-25

- Move ModKit host tooling and tests to .NET 10 while keeping game-facing stubs and packaged reference assemblies on `net6.0`.
- Update the test infrastructure to `Microsoft.NET.Test.Sdk` 18.9.0 and `xunit.runner.visualstudio` 4.0.0.
- Keep reusable workflows aligned with the exact SDK selected by `global.json`.

## 1.0.2 - 2026-07-15

- Mark AutoModRange and FarmhandSpeed as compatible with Steam build `24069957` after matching its captured interop contract.
- Keep LocalInterop `GameDir` builds from also forwarding a conflicting `InteropDir` property.

## 1.0.1 - 2026-07-14

- Isolate generated mod repositories from stale packages in the global NuGet cache.
- Preserve multiple declared test projects and guard scripts as distinct build inputs.

## 1.0.0 - 2026-07-14

- Add the source-authored `FarmTogether2.GameApi.Ref` reference package.
- Add compatibility verification against locally generated interop assemblies.
- Add deterministic package tooling for supported mods.
- Add reusable GitHub Actions workflows for build and release pipelines.
- Require explicit read-only authentication when reusable workflows consume the private ModKit repository.
- Keep Hosted and LocalInterop restores on one locked package graph while selecting the correct compile-time reference source for each mode.
- Publish immutable, attested Releases only after candidate assets and repository evidence pass verification.
- Stage and verify matching plugin DLL and PDB files, then replace both with rollback on deployment failure.
