## v2.3.1
- Fix "manifest contained the following unknown keys: allowBugReporter" warning: this flag has needed to live under `flags.allowBugReporter` rather than the manifest root since Foundry 0.8.3, but it was left at root since the initial commit. Not actually V13-specific — every Foundry version's manifest validator flags it
- Add a `bugs` URL pointing at this fork's issue tracker (required by the Bug Reporter module alongside the flag)

## v2.3.0
- Restore Foundry V13 compatibility (compatibility.minimum lowered from 14 to 13; verified against 13.351, maximum raised to 14 so V14 worlds keep working)
- No functional code changes were required: sheet registration already used the `foundry.applications.apps.DocumentSheetConfig` V13-era API and actor/item sub-types are declared via the V11+ `documentTypes` manifest field, both of which are unchanged between V13 and V14
- Re-pointed `url`/`download`/`manifest`/`readme`/`changelog` in module.json at this fork's own repository so installs and update checks resolve correctly

## v2.2.0
- Update crew-layout guides for shared receiving-operator Power Core pools and separate shield/Auxiliary Power commitments
- Update initiative guidance for Core's next-round reversible combat-tracker bonus
- Route Imperium Maledictum allocation descriptions through Core's shared singular/plural allocation terminology
- Inherit Captain-card category colours from Core's universal card contract instead of duplicating chat-only theme declarations
- Resolve shared accuracy descriptions from adapter values and include percentile units in weapon and strike-craft chat summaries

## v2.1.2
- Fix module not loading on Forge-hosted instances (remove last cross-module ES import of core from the entry script)
- Explicitly classify buttons as type `button` in handlebars templates to prevent unintended form submission behavior

## v2.1.1
- Fix NPC Overview tab showing duplicate stats and armour (header already contains these)

## v2.1.0
- Fix Forge compatibility: access core APIs via globalThis.ShipCombat._api instead of relative ES imports

## v2.0.0
- Initial v14 release
- Fix UI elements broken by v14
- Fix README settings description

## v1.0.0
- Initial v13 release
