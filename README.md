# LiMDM policy library

Policies and packs that LiMDM servers import into their library. A policy is one library item
(for example SSH hardening or a compliance level), a pack bundles policies into a blueprint
template (for example a CIS Level 1 workstation).

Releases publish one bundle `limdm-policies_<N>.json` with `SHA256SUMS` and an Ed25519
signature. LiMDM servers fetch the newest release, verify the signature with the built in
policy key and refuse older versions. Nothing is applied automatically: an admin imports a
policy or pack in the console, and updates are offered as a diff.

Documentation: [Policy library](https://docs.limdm.com/).
