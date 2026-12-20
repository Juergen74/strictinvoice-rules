# StrictInvoice rule packages

Signed rule packages for [StrictInvoice](https://github.com/Juergen74/StrictInvoice):
the schemas, Schematron rules and code lists of each ZUGFeRD release, unchanged,
published by FeRD under the Apache License 2.0. The format and the checks are
described in StrictInvoice's `docs/RULE_PACKAGES.md`.

## Download

The release [`catalogue`](../../releases/tag/catalogue) holds `catalogue.json`,
`catalogue.sig` and one signed `zugferd-<release>.zip` per release.
StrictInvoice's rule store (`RuleStore`) reads them; anyone can check a package
against the official FeRD ZIP by the SHA-256 of each file in its manifest.

## How packages get here

1. Every Monday, `update.yml` looks for a ZUGFeRD release in
   [phive-rules](https://github.com/phax/phive-rules) that has no package in
   `packages/`. phive-rules keeps the official German ZIP of each release.
2. It builds the package with StrictInvoice's `rule-package` tool, checks that
   every profile is `Ready` with the current engine, that every official
   example is valid, and compares StrictInvoice with Saxon-HE on altered copies
   of the examples. It finds the oldest released engine that loads the package
   the same way.
3. It opens a pull request with the unsigned package in `packages/` and its
   report in `reports/`. A release that needs engine work gets a pull request
   with the report only, and nothing to publish.
4. Merging the pull request runs `publish.yml`: every package is signed with
   the key in the secret `STRICTINVOICE_SIGNING_KEY`, loaded once more, and
   uploaded with a new signed catalogue.

Run `update.yml` by hand with a release, such as `2.6.0`, to build one again.
