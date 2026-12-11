# Building {{PROJECT_NAME}}

This is a build-documentation template. Replace the placeholders with instructions verified against the source archive for the release. Do not publish a binary whose corresponding build guide still contains unresolved placeholders.

## Release identity

- Application version: {{APP_VERSION}}
- Source revision or protected release tag: {{SOURCE_REVISION}}
- Source archive: {{SOURCE_ARCHIVE_URL}}
- Intended build outputs and variants: {{BUILD_OUTPUTS}}

## Build environment

| Item | Exact version or supported range | Installation or acquisition instructions |
|---|---|---|
| Operating system | {{BUILD_OS}} | {{BUILD_OS_NOTES}} |
| Compiler or language runtime | {{COMPILER_OR_RUNTIME_VERSION}} | {{COMPILER_OR_RUNTIME_SETUP}} |
| Platform SDK and build tools | {{SDK_AND_BUILD_TOOLS}} | {{SDK_SETUP}} |
| Build system and wrapper | {{BUILD_SYSTEM_VERSION}} | {{BUILD_SYSTEM_SETUP}} |
| Other required tools | {{OTHER_BUILD_TOOLS}} | {{OTHER_TOOLS_SETUP}} |

## Obtain and prepare the source

{{SOURCE_PREPARATION_STEPS}}

Document submodules, Git LFS objects, generated code inputs, build-time downloads, and dependency lockfiles where used. Identify required dependency source and preserve its license notices. Include all required ordinary configuration and entitlement declarations.

## Configure and build

{{BUILD_CONFIGURATION_STEPS}}

{{BUILD_COMMANDS}}

{{BUILD_OUTPUT_LOCATIONS}}

Document every build input needed to produce the corresponding application code. If the application uses a remote service, distinguish configuration needed to compile it from credentials needed to use that service. Provide a documented way to build without the publisher’s private production credentials.

## Local signing and package differences

{{LOCAL_SIGNING_STEPS}}

The instructions must explain any ordinary developer signing used for a locally built package. The exception does not require the publisher’s production signing keys, platform account credentials, or device-unlocking methods, and does not require enabling replacement of the installed binary on the recipient’s target device.

Document any expected difference between the locally built program and a store-processed artifact, such as production signatures, encryption, or store-generated metadata. These differences do not excuse omission of source or required build inputs.

## Build verification record

- Source archive or revision verified: {{VERIFIED_SOURCE}}
- Environment used: {{VERIFIED_ENVIRONMENT}}
- Commands executed: {{VERIFIED_COMMANDS}}
- Result and output identifiers: {{VERIFIED_RESULT}}
- Known limitations: {{KNOWN_BUILD_LIMITATIONS}}
