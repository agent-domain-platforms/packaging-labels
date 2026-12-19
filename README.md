# SVG label copy editing, PDF export and EAN-13 verification

Edit approved copy in a supported SVG label. Check glyph bounds and decode the existing EAN-13 barcode in the rendered PDF before accepting a revision.

## Can a readable barcode still fail?

Both label PDFs decode to the same EAN-13. The marked PDF fails both quiet zones and cannot be committed. This example uses synthetic inputs.

[clean.pdf](examples/verified/packaging/sample/clean.pdf) · [blocked.pdf](examples/verified/packaging/sample/blocked.pdf) · [How to fit longer text at the approved font minimum and read the PDF barcode](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/skills-v0.1.7/examples/decisions/packaging) · [Check results](examples/verified/packaging/sample/workflow-result.json) · [How it works](examples/verified/packaging/README.md)

Check left and right EAN-13 quiet zones in the rendered label PDF. Generate two SKU variants from one template and check each approval separately.

agent-domain-packaging 0.1.0a5 is an experimental alpha. This source distribution is maintained from the [Agent Domain Platforms monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms) and uses the same package and public release archives.

[Input limits and commands](packages/packaging/README.md) · [Agent guide](skills/ean13-label-editing/SKILL.md) · [Machine-readable index](capabilities.json)

## Check your inputs

Use [first-check.json](first-check.json) to compare your files with this version's supported inputs.
The [online guide](https://agent-domain-platforms.github.io/agent-domain-platforms/tasks/packaging/#your-files) also links to the release and examples.
Before opening files, run the version check in the JSON guide. Stop if
`/result/version` is missing or differs from
`0.1.0a5`.

For a local trial, start with these synthetic source files. Source digests in the JSON guide cover the
originals. Use fresh copies and review all conditions before running each command.

- [examples/label.svg](packages/packaging/examples/label.svg) → refill-label.svg. Copy this editable 100 × 120 mm SVG unchanged as refill-label.svg. Keep its object IDs and use the matching synthetic ApprovalSpec.
- [examples/approval.json](packages/packaging/examples/approval.json) → refill-approval.json. Copy this ApprovalSpec unchanged as refill-approval.json and pair it with examples/label.svg. Stop if the canvas or declared object IDs belong to a different label.

## Check the example offline

Use Python 3.12 at the root of this checkout. These commands show requirements and compare the bundled files with the saved receipt. They need no package installation.

```sh
python tools/try_workflow.py packaging --plan
python tools/try_workflow.py packaging --verify examples/verified/packaging/sample
```

### Repeat the workflow with the release archive

Check the native PDF and barcode requirements in the package guide. Use a fresh output directory. The run downloads and checks the archive, installs dependencies temporarily and writes local files. It uploads nothing.

```sh
python tools/try_workflow.py packaging --out trial-packaging
python tools/try_workflow.py packaging --verify trial-packaging
python tools/try_workflow.py packaging --summary trial-packaging
```

The summary checks the bundled run locally. It leaves out personal paths and file contents. You can [report an outcome or a blocker](https://github.com/agent-domain-platforms/agent-domain-platforms/issues/new?template=workflow.yml). Reports are public. Omit private files, paths and personal details. Agents need user permission to post.

## Existing-tool integration example

[Independent PyMuPDF and ZXing-C++ PDF readback](https://agent-domain-platforms.github.io/agent-domain-platforms/integrations/pymupdf-zxing-label/) provides runnable source, tested versions and explicit interoperability limits. The maintainers publish the [example source](https://github.com/agent-domain-platforms/agent-domain-platforms/tree/main/integrations/pymupdf-zxing-label) separately from this release snapshot.

## Supported inputs

- Single-label SVG in millimetres with an axis-aligned rounded rectangular dieline, editable Helvetica text and one EAN-13 region
- External ApprovalSpec v1 JSON with approved wording, geometry and expected barcode
- A horizontal EAN-13 with explicit quiet-zone checks or two separately approved SKU records

## Compose operations

- Compare label font sizes against one approval and inspect PDF evidence.
- Experimental. Check two SKU and EAN-13 pairs for a repeated code.
- Check left and right EAN-13 quiet zones in the rendered label PDF.
- Experimental — Generate two SKU variants from one template and check each approval separately.
- Apply approved wording and placement, export a candidate PDF, and confirm the revision after the SVG and PDF checks pass.
- Check the approved minimum font size in source text and exported glyphs, then correct the candidate if validation fails.

The [CLI reference and worked examples](packages/packaging/README.md) show how to pass state, validation, artifact and operation references between commands. The [capability contract](packages/packaging/capability.json) defines the exact request and response fields. The [platform overview](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/97a2e0eb0d74e0ac1db9382f36e0e327d1e75ee8/docs/platforms/packaging.md) describes release verification.

### Choose another workflow in these cases

- Missing external approval specification or expected barcode
- PDF-only artwork, outlined or raster text, or SVG with external resources, clipping, hidden or transparent content, or stylesheets
- Freeform barcode editing, multiple panels or batches beyond the two-SKU profile
- Spot-colour or ICC workflows, physical barcode grading, or production approval

## Install a verified release

Use Python 3.12 or 3.13 with compatible native PDF and barcode dependencies.

Download the Python wheel listed below. Check its SHA-256 against the [published checksums](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/SHA256SUMS) and [release manifest](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/release-manifest.json). Run these commands in an activated virtual environment. Adjust the archive path to match its download location.

```sh
python -m pip install ./agent_domain_packaging-0.1.0a5-py3-none-any.whl
adp-packaging describe
```

| Archive | SHA-256 |
| --- | --- |
| [agent_domain_packaging-0.1.0a5-py3-none-any.whl](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_packaging-0.1.0a5-py3-none-any.whl) | `46cb4cb819e0e15b9da39dbb3e67886addc5e6eb6a5bc351413b7060ba457f8a` |
| [agent_domain_packaging-0.1.0a5.tar.gz](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/download/v0.1.0-alpha.10/agent_domain_packaging-0.1.0a5.tar.gz) | `a378327782141c7840f27eae4e9eb0246e7694acfd03ab970cd2329614d0ea22` |

[Canonical release](https://github.com/agent-domain-platforms/agent-domain-platforms/releases/tag/v0.1.0-alpha.10)

## Test this checkout

Use Python 3.12 or 3.13 with compatible native PDF and barcode dependencies. Start at the root of the checkout.

```sh
cd packages/packaging
python -m pip install . pytest
python -m pytest -q
```

See the [package README](packages/packaging/README.md) for setup and the [domain index](capabilities.json) for machine-readable release information.

## Source and contributions

Package code, capability data, tests and fixtures come from the tagged release. The [reviewed setup guide](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/19b845fbe2f8b7c17875456193a65ed743322352/packages/packaging/README.md) may contain later documentation fixes. Contribute changes to the [canonical monorepo](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/CONTRIBUTING.md) under packages/packaging. The [source manifest](source-manifest.json) records source commits and file digests. To regenerate, use the recorded version of the [generator](https://github.com/agent-domain-platforms/agent-domain-platforms/blob/main/tools/build_domain_distributions.py) in a canonical checkout with the referenced tags and run the following from its root. Replace new-output-directory with a path that does not exist.

```sh
python tools/build_domain_distributions.py --domain packaging --output new-output-directory
```

The generated checkout is under packaging-labels in the output directory. Generation uses local Git objects.

[Apache-2.0 license](LICENSE) · [Package third-party notices](packages/packaging/THIRD_PARTY_NOTICES.md)
