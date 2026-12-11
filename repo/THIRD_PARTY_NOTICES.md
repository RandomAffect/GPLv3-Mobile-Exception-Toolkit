# Third-party components and notices

Populate this inventory with every distributed third-party component, model, and asset. An empty or placeholder inventory is not a finding that the release has no third-party material.

## Component inventory

| Component and version | Source or upstream URL | License and notices | How used or distributed | Compatibility with the exception-based release | Evidence or permission |
|---|---|---|---|---|---|
| {{COMPONENT_AND_VERSION}} | {{UPSTREAM_URL}} | {{COMPONENT_LICENSE}} | {{DISTRIBUTION_ROLE}} | {{COMPATIBILITY_ASSESSMENT}} | {{COMPATIBILITY_EVIDENCE}} |

Retain the full notices required by each component. Add them below or link to copies included in the source and binary packages as required.

## Required notices

{{REQUIRED_THIRD_PARTY_NOTICES}}

## Review rule

The project’s exception applies only to material whose copyright holders authorized it. A dependency may be compatible with plain GPLv3 yet lack the permissions needed for the project’s exception-based binary distribution. Resolve that issue before relying on the exception for a combined release.

Permissively licensed components still have applicable conditions, such as preservation of notices. Record and satisfy them. For a component treated as a GPLv3 System Library or an external build tool, record that reasoning rather than silently omitting it from the inventory.

Where the Corresponding Source definition requires component source, include it in the source package or provide it through the documented, compliant source-distribution arrangement. A package name or moving upstream link is not a substitute for required source.
