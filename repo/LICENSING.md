# Licensing

## License grant

**Project:** {{PROJECT_NAME}}

**Canonical repository:** {{REPOSITORY_URL}}

For the project-owned material identified in the coverage table below, each listed copyright holder licenses its authorized material under the **GNU General Public License, version 3 only**, with the additional permission in [Mobile Store Distribution and Installation Exception 1.0](MOBILE-STORE-EXCEPTION.md).

The complete GPLv3 text is in [LICENSE](LICENSE). The exception is a separate additional permission under GPLv3 section 7. Copyright remains with the respective holders.

Files with their own license notices, upstream code, bundled assets, and dependencies retain those notices and terms. This project-level statement does not grant permissions that their copyright holders have not authorized. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Covered material and authority

Replace this table with the actual repository scope before adoption. Add one row per clearly defined group of files or rights holders; do not treat an unresolved row as permission.

| Covered path or file set | Copyright holder or authorized contributors | Authorization record | Effective source revision |
|---|---|---|---|
| {{COVERED_PATHS}} | {{COPYRIGHT_HOLDERS}} | {{AUTHORIZATION_RECORD}} | {{ADOPTION_REVISION}} |

The authorization record may point to an explicit contributor consent, a contribution made under the recorded contribution policy, or another documented grant. Preserve existing copyright notices.

## Effect of the exception

For material within its scope, the exception permits the specified mobile-store distribution arrangements and removes the stated duty to enable replacement of installed binaries or provide the associated Installation Information. Its source-disclosure, release-notice, and other conditions still apply.

Complete Corresponding Source remains GPLv3-licensed. Recipients retain the rights described in the GPL and exception to modify and redistribute the source and independently built versions. Private production signing credentials are not required; ordinary build inputs, including required entitlement declarations, remain included.

Publishers relying on the exception must package a release-specific source link and expose it through the app’s content interface. Follow [the release instructions](docs/RELEASING_SOURCE.md).

## GPL version and optional permission

This template selects GPL version 3 only. If this repository already grants “GPL version 3 or any later version,” preserve that existing grant and adapt this notice and source headers accordingly. The supplied exception specifically addresses GPLv3; do not assume that it changes the terms of a later GPL version.

The additional permission can be removed as GPLv3 section 7 permits. A copy distributed without it must comply with GPLv3 and any other applicable permissions. Conditions attached specifically to use of this exception do not add restrictions to an ordinary GPLv3 distribution that does not rely on it.

## License identifiers and automated tools

The base license identifier used by these templates is `GPL-3.0-only`. The mobile-store exception is custom text; no registered SPDX exception identifier is claimed.

Use the explicit additional-permission notice in [the adoption guide](docs/APPLYING_THE_LICENSE.md). Do not invent an SPDX `WITH` exception identifier. If the repository already uses SPDX or other license metadata, retain accurate base-license identifiers and ensure the adjacent notice and license inventory record the additional permission. Verify what the project’s license tooling actually reports.
