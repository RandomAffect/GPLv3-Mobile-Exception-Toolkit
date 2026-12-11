# GPLv3 mobile-store exception: repository documentation kit

This kit applies the supplied **Mobile Store Distribution and Installation Exception 1.0** to a GPLv3 repository. It is prepared documentation, not a record that any repository or contributor has already adopted the exception.

The intended model is GPL version 3 only with additional permissions for mobile-store binaries, including no obligation to enable replacement of the installed binary. Publishers relying on the exception must supply complete, release-matched source and build materials and package an accessible source notice with the app.

## Contents

| File under `repo/` | Purpose |
|---|---|
| `LICENSE` | Unmodified GNU GPL version 3 text. |
| `MOBILE-STORE-EXCEPTION.md` | Operative sections 1–6 from the supplied draft, unchanged. |
| `LICENSING.md` | Repository grant, scope, base-version choice, and exception notice. |
| `CONTRIBUTING.md` | Explicit contribution terms covering both GPLv3 and the exception. |
| `THIRD_PARTY_NOTICES.md` | Dependency inventory, original notices, and compatibility evidence. |
| `BUILDING.md` | Template for the build instructions accompanying each source release. |
| `docs/APPLYING_THE_LICENSE.md` | Adoption steps, existing-contributor authorization, README text, and source-header examples. |
| `docs/RELEASING_SOURCE.md` | Source archive, release packaging, accessible retrieval, and maintenance instructions. |
| `release-content/source/SOURCE.txt` | Version-specific source-notice template for the release package. |
| `.github/PULL_REQUEST_TEMPLATE.md` | Contribution and dependency-license confirmation checklist. |

The `reference/` directory preserves the attached draft byte for byte. The repository exception extracts its operative text; its draft-status paragraph, publication notes, and reference list are not part of that extracted grant. Their application guidance is covered in this kit. No operative clause has been revised.

## Apply the kit

1. Read [the adoption guide](repo/docs/APPLYING_THE_LICENSE.md).
2. Confirm the existing repository’s GPL version notice and the copyright authority for covered material. The templates default to **GPLv3-only**, following the supplied draft. Preserve existing “or any later version” grants when applicable.
3. Review the exception as supplied. It remains derived from draft legal wording; this kit does not represent legal sign-off.
4. Replace every `{{PLACEHOLDER}}` with actual project, rights-holder, repository, scope, and build information. Release-specific fields are filled separately for each release.
5. Copy the appropriate new files into the repository. Merge the contribution policy and pull-request checklist with existing files; merge the README snippet into the existing README. Do not overwrite upstream notices or unrelated project documentation.
6. Commit the adopted licensing documents and authorized source-header updates together. Follow [the release guide](repo/docs/RELEASING_SOURCE.md) when packaging a binary.

## Values to supply

| Value | Used for |
|---|---|
| Project name and copyright holders | Root notice and source headers. Use actual ownership records. |
| Covered paths and authorization records | Identify which files receive the additional permission. |
| GitHub owner, repository, and canonical URL | Repository and release references. |
| Release version, source revision, and archive URL | The source notice bundled with a particular release. |
| Toolchain, dependency, build, and local-signing instructions | Rebuilding the corresponding program without private production credentials. |

The app must implement the accessible **Content → License and Source** view described in the release guide. Adding these documentation files alone does not create that interface.

## Governing references

GPLv3 [section 1](https://www.gnu.org/licenses/gpl-3.0.html#section1) defines Corresponding Source, [section 6](https://www.gnu.org/licenses/gpl-3.0.html#section6) addresses object-code distribution, and [section 7](https://www.gnu.org/licenses/gpl-3.0.html#section7) governs additional permissions and their removal. The exception applies only where the relevant copyright holders grant it.
