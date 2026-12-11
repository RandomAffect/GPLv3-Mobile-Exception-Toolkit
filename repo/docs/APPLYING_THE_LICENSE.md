# Applying the mobile-store exception to an existing GPLv3 repository

The repository files in this kit are templates until the relevant rights holders adopt them. Follow these steps without replacing existing notices indiscriminately.

## 1. Establish the current license and covered material

Read the actual license notices and source headers. Determine whether the existing grant is GPL version 3 only or GPL version 3 or any later version. A short repository label is not enough to resolve that distinction.

The supplied draft selected GPLv3-only. If the repository already grants GPLv3-or-later rights, preserve those grants. The mobile-store permission can be stated as an additional permission when GPLv3 is used; do not rewrite existing grants as GPLv3-only without appropriate authority. Existing compliant recipients retain their existing rights. [GPLv3 section 2](https://www.gnu.org/licenses/gpl-3.0.html#section2) and [section 14](https://www.gnu.org/licenses/gpl-3.0.html#section14)

Populate the coverage table in [LICENSING.md](../LICENSING.md). Identify project-owned files, outside contributions, upstream code, generated files, and assets. Exclude material whose rights have not been resolved.

## 2. Record authority to grant the exception

A maintainer can grant the exception only for material for which it has the necessary authority. Obtain permission from existing contributors or other rights holders where needed; adding a repository file alone does not change their grants. [GPLv3 section 7](https://www.gnu.org/licenses/gpl-3.0.html#section7)

For an existing contribution, a recorded authorization can use this text, filled with the actual person, material, and revision:

> I, {{RIGHTS_HOLDER}}, confirm that I own or am authorized to license the material identified as {{AUTHORIZED_MATERIAL}} in {{PROJECT_NAME}}. I grant Mobile Store Distribution and Installation Exception 1.0, as contained in MOBILE-STORE-EXCEPTION.md at {{EXCEPTION_REVISION}}, as an additional permission for that material under GNU GPL version 3. This grant does not withdraw any license permissions already given. I retain copyright unless a separate agreement states otherwise.

Keep the authorization record and link it from the coverage table. Record the exception’s exact revision or hash so the text being authorized is unambiguous. The contribution policy applies to future submissions under that policy; it does not retroactively supply missing permissions.

## 3. Install the license files

1. Keep the full GPLv3 text in the existing canonical license file. The kit supplies an unmodified copy as `LICENSE`; if the repository uses `COPYING`, retain that name and adjust the links consistently.
2. Add `MOBILE-STORE-EXCEPTION.md` separately. Its operative sections 1–6 are copied unchanged from the attached draft. Review that text before adopting it; this documentation is not legal sign-off.
3. Add the completed `LICENSING.md` and `THIRD_PARTY_NOTICES.md` files.
4. Merge the contribution terms and pull-request checklist into the repository’s existing equivalents.
5. Add or complete `BUILDING.md` and the release-source documentation.

Do not edit the GPLv3 license document to insert the exception. GPLv3 section 7 allows separate additional terms and requires the relevant source files to state them or identify where to find them. [GPLv3 section 7](https://www.gnu.org/licenses/gpl-3.0.html#section7)

## 4. Mark the authorized source files

Preserve existing copyright and license notices. Add an exception notice only to material authorized to receive it. Use the appropriate comment syntax for the language.

### GPLv3-only example

```text
Copyright (C) {{COPYRIGHT_YEARS}} {{COPYRIGHT_HOLDERS}}

This file is licensed under the GNU General Public License, version 3 only,
with the additional permission in Mobile Store Distribution and Installation
Exception 1.0. See LICENSE and MOBILE-STORE-EXCEPTION.md in the repository root.
```

### Existing GPLv3-or-later example

```text
Copyright (C) {{COPYRIGHT_YEARS}} {{COPYRIGHT_HOLDERS}}

This file is licensed under the GNU General Public License, version 3 or,
at your option, any later version. When distributed under GPL version 3,
the additional permission in Mobile Store Distribution and Installation
Exception 1.0 applies to the material authorized to receive it.
See LICENSE, MOBILE-STORE-EXCEPTION.md, and LICENSING.md in the repository root.
```

If a file contains mixed-origin material, identify which portions receive the exception. Do not replace an upstream header with a blanket project notice.

### SPDX metadata

Do not use an invented registered exception identifier or an unvalidated `WITH` expression. For an existing SPDX-labeled file, retain the accurate base identifier and add the human-readable additional-permission notice nearby. For example, only where the existing base grant is GPLv3-only:

```text
SPDX-License-Identifier: GPL-3.0-only
Additional permission: Mobile Store Distribution and Installation Exception
1.0, as provided in MOBILE-STORE-EXCEPTION.md, applies to this authorized file.
```

The SPDX line identifies the base license; the following notice supplies the custom permission. Automated metadata consumers must also account for that notice. If the project requires a single machine-readable expression, define and validate a suitable custom combined license reference in its chosen tooling instead of assuming a registered exception exists.

## 5. Add a README license section

Merge this snippet into the repository’s README after filling the project scope. Adjust the base-version wording if preserving an existing GPLv3-or-later grant.

```markdown
## License

Project-owned code identified in [LICENSING.md](LICENSING.md) is licensed
under the [GNU GPL version 3 only](LICENSE), with the additional permission
in [Mobile Store Distribution and Installation Exception 1.0](MOBILE-STORE-EXCEPTION.md).

The exception permits the specified mobile-store binary distribution and
installation restrictions while requiring complete corresponding source,
build materials, and an accessible source notice packaged with each release.
Third-party material retains its own notices and applicable terms.
```

## 6. Review and commit the adoption

- Confirm the coverage table and contributor permissions match the files being changed.
- Preserve existing license grants and all applicable copyright notices.
- Check every distributed dependency against the full GPLv3-plus-exception model.
- Replace project and rights-holder placeholders; retain only clearly labeled per-release template fields where appropriate.
- Review the diff and commit the licensing documents and authorized header changes together. Identify the adoption revision in the coverage record.
- Follow [RELEASING_SOURCE.md](RELEASING_SOURCE.md) before distributing a binary under the exception.

The exception remains an optional additional permission; downstream distributors may remove it as GPLv3 section 7 permits. Conditions specific to invoking it do not become new restrictions on ordinary GPLv3 distribution.
