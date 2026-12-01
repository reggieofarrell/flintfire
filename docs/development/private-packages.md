# Shared tooling packages

The exact `@casadega-development/repo-tooling` development dependency and RuleSync sources use the
public Casadega mirror at `packages.casadega.dev`. Run `npm ci` and `npm run rules:install` to
restore pinned versions. Both use the checked-in package and source locks.

For a tooling update, review the release, update the exact dependency and the RuleSync source
together, run `npm run rules:sync`, and verify the generated files. The existing cooldown still
applies to unrelated packages.
