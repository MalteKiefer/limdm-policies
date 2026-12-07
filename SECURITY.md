# Security policy

## Reporting a vulnerability

Report vulnerabilities privately, by e-mail to
[security@limdm.com](mailto:security@limdm.com) or through
[GitHub private vulnerability reporting](https://github.com/MalteKiefer/limdm-policies/security/advisories/new).
Do not open a public issue, pull request or discussion for it.

## Release integrity

Every release bundle is listed in `SHA256SUMS`, which carries an Ed25519 signature over
`"limdm policies v1\n"` plus the sums. The signing key is used only for this repository;
the public key (hex) is `bec532c1c28c55305cd939baec3fd5622b89101788cf5a5d7eedd29413419a95`.
Releases run only from signed `v*` tags and wait for the owner's approval in the
`policy-release` environment.
