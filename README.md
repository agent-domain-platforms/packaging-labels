# SVG label copy editing, PDF export and EAN-13 verification

Revise approved wording, position and font size on a single editable SVG packaging label. Export PDF and verify dieline margins, minimum text size, and the expected EAN-13 from rendered pixels.

agent-domain-packaging 0.1.0a3 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

## Existing-tool integration example

[Independent PyMuPDF and ZXing-C++ PDF readback](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/pymupdf-zxing-label/) provides runnable source, tested versions and explicit interoperability limits. [Example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/pymupdf-zxing-label) is maintained in the canonical repository separately from this unchanged release snapshot. This is a maintainer-authored integration, not an official upstream extension or endorsement.

## Supported inputs

- Single-label SVG in millimetres with an axis-aligned rounded rectangular dieline, editable Helvetica text and one EAN-13 region
- External ApprovalSpec v1 JSON with approved wording, geometry and expected barcode

## Compose operations

- Apply approved wording and placement, export a candidate PDF, and confirm the revision after the SVG and PDF checks pass.
- Check the approved minimum font size in source text and exported glyphs, then correct the candidate if validation fails.

The [CLI reference and worked examples](packages/packaging/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/packaging/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/1f7bba9144adb5e41258e6be2a3da390a6bb956a/docs/platforms/packaging.md) describes release verification.

### Profile limits

- Missing external approval specification or expected barcode
- PDF-only artwork, outlined or raster text, or SVG with external resources, clipping, hidden or transparent content, or stylesheets
- Requests to edit the dieline or barcode, or handle multiple panels or SKU batches
- Spot-colour or ICC workflows, physical barcode grading, or production approval

## Install a verified release

Use Python 3.12 or 3.13 with compatible native PDF and barcode dependencies.

Download the wheel or npm archive and compare its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.3/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.3/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_packaging-0.1.0a3-py3-none-any.whl
adp-packaging describe
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_packaging-0.1.0a3-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.3/agent_domain_packaging-0.1.0a3-py3-none-any.whl) | `c06c02e5081863d0fa012e6699a87fc69bbffcd65da59c43295b25a8002fb82e` |
| [agent_domain_packaging-0.1.0a3.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.3/agent_domain_packaging-0.1.0a3.tar.gz) | `6d0fc4590f3264d18045f8100c06a7199fc47a9ad78061b75ace84e872a9372d` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.3)

## Test this checkout

Use Python 3.12 or 3.13 with compatible native PDF and barcode dependencies.

```sh
cd packages/packaging
python -m pip install .
python -m unittest discover -s tests -v
```

See the [package README](packages/packaging/README.md) for setup, the [domain index](capabilities.json) for machine-readable release information, and the [optional Skill](skills/ean13-label-editing/SKILL.md) for agent guidance.

## Source and contributions

The checked-in package source, tests and fixtures come from the tagged monorepo release. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/packaging. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain packaging --output new-output-directory
```

The generated checkout is under packaging-labels in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/packaging/THIRD_PARTY_NOTICES.md)
