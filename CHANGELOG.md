# Changelog

## Version 0.1.7-beta

- Fixed stale impact scores after updating characterization factors in an existing custom LCIA method. LCA-Modeller clears lca-algebraic’s score and expression caches when factors change and preserves them when the factors are unchanged.

## Version 0.1.6-beta

- Switched to the published `lca-algebraic[bw25]` package for Brightway 2.5 and removed the Git override for `lca-algebraic-bw25`.
- Support for Python 3.11–3.13. Uses Premise 2.5.2 on Python 3.11 and Premise >2.7.1 on Python 3.12 and 3.13.

## Version 0.1.5-beta
LCA-Modeller now builds the foreground system more efficiently:
- Premise activities are now defined by separate branches for each year, with a single interpolation layer at the top, avoiding overly complicated sympy expressions.
- Inventory modifications of existing ecoinvent activities can now be represented as correction exchanges (`foreground_modifications: overlay` option in configuration file), rather than copying the entire activity into the foreground. This reduces the size of the foreground system and improves performance.
- Other minor improvements and fixes (removal of the IAM later switch, faster creation of custom lcia methods, etc...).

## Version 0.1.4-beta
Migrating to lca-algebraic-bw25/brigthway25

## Version 0.1.3-beta
Minor changes:
- Hotfix for wurst library versioning issue (compatibility with bw2)

## Version 0.1.2-beta
Minor changes:
- fixing lca-algebraic version to 1.2.x
- default value for float parameters is set to zero
- 'tags' is now used instead of 'custom_attributes' for ventilating impacts by phase, subsystem, etc... The latter remains available.

## Version 0.1.1-beta
- Fixed GitHub Actions workflow to ensure successful release process.
- Correction of system platform dependency issues

## Version 0.1.0-beta
- First beta release
