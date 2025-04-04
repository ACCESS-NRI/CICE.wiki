Welcome to the ACCESS-CICE wiki!

# Versions

Versions in this repository follow the upstream version, with a modify for any fork specific commits.

e.g. 

`CICE6.6.0-1` is ACCESS version 1 based on the upstream version `CICE6.6.0`

# Updating

To update from upstream, any local commits need to be re-applied on top of the upstream commits. e.g. cherry-pick the access specific commits which are needed onto the desired upstream version

For a release, make a new branch with the name `<upstream-version>-x` and version the release `<upstream-version>-0`, the represent the first access release based on <upstream-version>. For changes without updating from upstream (or updating between upstream releases), add the changes to this same branch and increment the access version only.
