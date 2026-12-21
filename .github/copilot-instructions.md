# Copilot instructions

## Project

SE2 Data Bridge is a standalone Space Engineers 2 prototype intended to
provide other plugins with a generic interface for storing and retrieving
custom game data.

Keep the interface independent of any particular consumer, including
Storage Monitor. Do not claim persistence, synchronization, or lifecycle
behavior works until it has been tested.

## Branches and game versions

- `main` targets the retail game.
- `multiplayer-playtest` targets the multiplayer Playtest.
- Keep corresponding features and fixes in sync across both branches,
  adapting each to its game version and preserving branch-specific game
  references, session discovery, and packaging.
- Build each variant against its matching installed game assemblies.
- Use separate worktrees when useful. Before switching branches, commit
  relevant changes rather than stashing them; ask for approval to commit.
  Never include unrelated user changes.
- Do not commit, push, publish, or create releases without approval.

## Game API investigation

Use Keen's PrototypeEngineers skill at
`%USERPROFILE%\prototype-engineers-skill\prototype-engineers\SKILL.md`
and its relevant references for SE2 integration and prototyping.

Its published guidance targets retail. Independently verify Playtest APIs
and behavior against the installed Playtest assemblies. Treat game internals
and Harmony hooks as version-sensitive.

## Data safety and lifecycle

- Custom data must correspond to the exact world snapshot loaded. Never
  substitute newer data when loading an older save or autosave.
- Investigate writing plugin data into each game's save container using
  its save/load listener mechanisms. Verify registration, save timing,
  failure handling, and snapshot consistency before relying on them.
- Explicitly handle missing, incompatible, or damaged data. Do not silently
  load data from another save or overwrite existing data.
- Investigate block identity and data ownership across copy/paste,
  blueprints, grid splits, and multiplayer. Do not assume identities survive
  these operations.
- Test behavior when the prototype or a consuming plugin is unavailable.
- Use disposable test worlds and backups for destructive or rollback tests;
  never modify existing saves without permission.
- Prefer versioned, namespaced data so multiple plugins can coexist and
  future formats can be migrated safely.

## Research starting points

Static inspection of retail 4.1.1.97 and Playtest 4.2.0.1565 found
`IWorldSessionSaveGameListener` save/load callbacks and additional-file
access through the save container serializer and deserializer. Playtest
autosaves use self-contained slots. These findings do not establish that a
plugin can register a listener or capture data consistently.

The inspected grid split implementation serializes and clones entity bundles.
Blueprints also use entity bundles and containers. Investigate entity mapping,
blueprint data transport, and multiplayer authority rather than assuming
these mechanisms preserve custom data automatically.

## Launchers and validation

The existing launchers are under:

`E:\Tools\Coding\SourceTree Clones\C#\Space Engineers\launch folders`

- Use the matching retail or multiplayer build for each launcher.
- Before deploying to a launcher, ask whether the user wants a separate
  temporary test launcher. Do not overwrite an existing test folder.
- Preserve launcher configuration, other plugins, and existing plugin
  settings. Use a plain, unversioned plugin folder name.
- Verify deployed files against the matching build or package.
- A running game may lock DLLs. Never terminate it; if copying fails, ask
  the user to save and close the game before retrying.
- Ask before launching the game or changing a normal launcher.
- Builds and automated checks are not in-game tests. Report which variant,
  multiplayer behavior, and lifecycle scenarios remain untested.
