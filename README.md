# ErythroCraft — Central Issue Tracker

**One public reporting place for all ErythroCraft Minecraft projects.** Source repositories can remain **private**.

## Open a report

- [Report a bug](https://github.com/Hinterix/ErythroCraft-Issue-Tracker/issues/new?template=bug_report.yml)
- [Report a compatibility problem](https://github.com/Hinterix/ErythroCraft-Issue-Tracker/issues/new?template=compatibility_report.yml)
- [Suggest a feature](https://github.com/Hinterix/ErythroCraft-Issue-Tracker/issues/new?template=feature_request.yml)

Select the **project** in the form. Both published and unreleased Minecraft projects are included. Public listings do not imply that a project has been released.

### Supported project selection

- Forge Fixes
- NeoForge Fixes
- Fabric Fixes
- Early Core
- Early Core Probe
- Loader Core
- ClassloaderFix
- FunctionalGPU API
- Pickup Arrows 2
- Underground API / Underground Biomes 2
- Multi Resource Framework (MRF)
- No Sneaking While Eating
- Other ErythroCraft Minecraft project

## Guidelines

1. Search for an existing report before opening a new one.
2. Use the appropriate form and provide exact versions, steps, and expected behavior.
3. When reporting conflicts, test the affected mods separately when possible.
4. **Never share access tokens, authentication details, private repository contents, or unredacted logs.**
5. Be respectful. A submission does not guarantee a fix or release.

## Version-specific fixes

Some ErythroCraft projects, including Forge Fixes, address bugs that are **still present in specific Minecraft/loader versions**, even if those bugs were fixed officially in later versions. Fixes are not added to versions where the underlying issue is already resolved.

## Privacy and source code

This repository is **public only for issue reporting and community feedback**. Each project's source code may remain in private repositories. Do not include proprietary source files in reports.

**Maintained by ErythroCraft / Hnterix.** Not affiliated with Mojang Studios, Microsoft, Minecraft Forge, NeoForge, or Fabric.

## Label management

Repository labels are centrally defined in [`.github/labels.json`](.github/labels.json).
A GitHub Actions workflow [Sync issue labels](.github/workflows/sync-labels.yml) creates missing labels and updates existing labels whenever the list changes on `main`; it can also be started manually in **Actions → Sync issue labels → Run workflow**.

It does not delete labels removed from the list. Issue forms automatically assign the appropriate `type:*` label. Project labels are available for triage; selecting a project in the issue form does **not** automatically add the project label (that would require additional automation).
