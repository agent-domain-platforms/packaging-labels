# SVG label copy editing, PDF export and EAN-13 verification

Check left and right EAN-13 quiet zones in the rendered label PDF. Generate two SKU variants from one template and check each approval separately.

agent-domain-packaging 0.1.0a4 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

## Existing-tool integration example

[Independent PyMuPDF and ZXing-C++ PDF readback](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/pymupdf-zxing-label/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/pymupdf-zxing-label) separately from this release snapshot.

## Supported inputs

- Single-label SVG in millimetres with an axis-aligned rounded rectangular dieline, editable Helvetica text and one EAN-13 region
- External ApprovalSpec v1 JSON with approved wording, geometry and expected barcode
- A horizontal EAN-13 with explicit quiet-zone checks or two separately approved SKU records

## Compose operations

- Check left and right EAN-13 quiet zones in the rendered label PDF.
- Experimental — Generate two SKU variants from one template and check each approval separately.
- Apply approved wording and placement, export a candidate PDF, and confirm the revision after the SVG and PDF checks pass.
- Check the approved minimum font size in source text and exported glyphs, then correct the candidate if validation fails.

The [CLI reference and worked examples](packages/packaging/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/packaging/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/4b6ef1711a040f9af9815b120792714997d471dc/docs/platforms/packaging.md) describes release verification.

### Choose another workflow in these cases

- Missing external approval specification or expected barcode
- PDF-only artwork, outlined or raster text, or SVG with external resources, clipping, hidden or transparent content, or stylesheets
- Freeform barcode editing, multiple panels or batches beyond the two-SKU profile
- Spot-colour or ICC workflows, physical barcode grading, or production approval

## Install a verified release

Use Python 3.12 or 3.13 with compatible native PDF and barcode dependencies.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_packaging-0.1.0a4-py3-none-any.whl
adp-packaging describe
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_packaging-0.1.0a4-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/agent_domain_packaging-0.1.0a4-py3-none-any.whl) | `7ce1dca166c6a621b1c354cf25c6f250497fe0d3b14c65b1ffd4d1485d0bd478` |
| [agent_domain_packaging-0.1.0a4.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.9/agent_domain_packaging-0.1.0a4.tar.gz) | `83ec8bfba519fc98a711aebe3c3df3dc7a3d3d49535de1a70dd28a8199af281b` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.9)

## Test this checkout

Use Python 3.12 or 3.13 with compatible native PDF and barcode dependencies. Start at the root of the checkout.

```sh
cd packages/packaging
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/packaging/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information. See the [optional Skill](skills/ean13-label-editing/SKILL.md) for agent guidance.

## Source and contributions

The checked-in package source, tests and fixtures come from the tagged monorepo release. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/packaging. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain packaging --output new-output-directory
```

The generated checkout is under packaging-labels in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/packaging/THIRD_PARTY_NOTICES.md)
