# Releasing binaries with matching source and build materials

Use this procedure for every original or derivative application release relying on Mobile Store Distribution and Installation Exception 1.0. Its requirements apply in addition to the retained GPLv3 obligations.

## 1. Identify the released source

Record the application version, build identifier, and exact source revision. Use an immutable revision or a release tag managed so it is not moved. Identify the full commit in the release record where available.

Prepare an explicit Corresponding Source archive for that release. Do not assume a repository homepage, a moving branch, or an automatically generated archive contains everything required.

Check the archive for:

- All project source and modifications corresponding to the binary.
- Build and packaging scripts, wrappers, configuration, required entitlement declarations, and relevant dependency lockfiles.
- Build instructions and toolchain versions in `BUILDING.md`.
- Submodule contents, Git LFS objects, generated-source inputs, and generation procedures where used.
- Source for included components when required by the GPLv3 Corresponding Source definition, together with their notices.
- The GPLv3 license, exception text, and applicable copyright and third-party notices.

GPLv3 defines exclusions such as System Libraries and certain unmodified general-purpose tools. Record applicable exclusions rather than treating every dependency as automatically included or automatically excluded. [GPLv3 section 1](https://www.gnu.org/licenses/gpl-3.0.html#section1)

## 2. Verify a build from the archive

Extract the published source archive into a clean working location and follow `BUILDING.md`. Record the environment, commands, and outputs. Resolve missing ordinary build inputs before publishing the binary.

The exception does not require production signing keys or a mechanism to replace the installed binary on the recipient’s device. It does require the corresponding application code and ordinary build inputs. Include entitlement declarations and configuration needed to build; distinguish them from private platform authorization secrets.

Document local developer signing where used. Record expected differences caused by private production signatures, encryption, or store-generated metadata; byte-identical reproduction of those elements is not required by this exception.

## 3. Publish release-specific source links

For a GitHub-hosted release, publish the explicit source archive as a release asset and identify the source commit in the release notes. Publish or include the matching build instructions. Copy the resulting actual URLs into the source notice; a repository homepage alone is insufficient.

Provide recipients access at no additional charge and without terms inconsistent with GPLv3. Keep the source and build materials available as required by the distribution method used. Do not substitute a universal three-year rule for the requirements of the actual GPLv3 method. [GPLv3 section 6](https://www.gnu.org/licenses/gpl-3.0.html#section6)

Where GPLv3 section 6(d) applies, provide clear directions next to the binary download identifying the corresponding source location. A notice only inside the binary does not replace that requirement.

## 4. Package the source notice and licenses

Fill `release-content/source/SOURCE.txt` with this release’s actual values. During packaging, place the following files in the application’s logical content directory:

| Packaged relative path | Source |
|---|---|
| `content/source/SOURCE.txt` | Completed release-specific notice. |
| `content/source/LICENSE.txt` | Exact copy of the repository’s canonical GPLv3 license. |
| `content/source/MOBILE-STORE-EXCEPTION.md` | Exact exception text applying to the release. |
| `content/source/THIRD_PARTY_NOTICES.md` | Applicable release notices, with any additionally required license files. |

The package’s physical resource path can vary by platform; the app must present these documents through its own accessible **Content → License and Source** view. A file hidden only in a private installation directory is insufficient. Users must be able to read and retrieve the source notice and its release-specific link.

The source archive itself may be hosted separately; the notice and license files must accompany the release. If the source notice is generated during the build, include its template, generation procedure, and release-metadata inputs in the Corresponding Source arrangement. Avoid a circular requirement that a committed file contain the hash of the very commit that includes it.

Likewise, do not require an archive to contain its own checksum. Record the source-archive checksum in release metadata or insert it into the shipped notice after the source archive is created. Keep the notice template and generation procedure in the source archive.

## 5. Release record and final checks

Record these items in the GitHub release notes or an accompanying release manifest:

- Application version and build identifier.
- Source revision and archive URL.
- Matching build-instructions location.
- Binary and source-archive checksums where used.
- Applicable exception version and licensing-document revision.

Check the source link from the actual packaged application, and verify the archive can be retrieved without extra payment or incompatible terms. Confirm that the app exposes the notice through its own accessible content interface. Verify that the license and exception copies match the adopted repository versions.

Retain earlier release archives and repair broken source links. Replacing the source for an old binary with the latest development source does not satisfy the version-matching requirement.
