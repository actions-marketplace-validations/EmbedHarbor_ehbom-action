# ehbom SBOM Validator

[![Validate action](https://github.com/EmbedHarbor/ehbom-action/actions/workflows/test.yml/badge.svg)](https://github.com/EmbedHarbor/ehbom-action/actions/workflows/test.yml)
[CLI](https://github.com/EmbedHarbor/ehbom) · [Discuss](https://github.com/EmbedHarbor/ehbom/discussions) · [Security](SECURITY.md) · [Apache-2.0](LICENSE)

Run [ehbom](https://github.com/EmbedHarbor/ehbom) on a CycloneDX JSON or SPDX JSON / JSON-LD file in a pull request. Review the decision, profile results and check counts in the GitHub job summary. The action reads one file on the runner and leaves it unchanged.

## See a completed check before setting up CI

In this [example run](https://github.com/EmbedHarbor/ehbom/actions/runs/52205852837), both firmware SBOMs pass the action's format checks. A separate `jq` step in the [workflow](https://github.com/EmbedHarbor/ehbom/blob/main/.github/workflows/firmware-example.yml) shows that the newer SBOM no longer lists the bootloader. The workflow also verifies that both files return `BLOCK` when all profiles run in advisory mode.

[Review the comparison without signing up or uploading files](https://embedharbor.com/examples/firmware-sbom-diff/?utm_source=github&utm_medium=referral&utm_campaign=release_review&utm_content=action) · [Join the five-team trial](https://github.com/EmbedHarbor/ehbom/discussions/17)

## Check a pull request

Save this workflow as `.github/workflows/sbom.yml`. For a first run, copy [the synthetic example](https://github.com/EmbedHarbor/ehbom-action/blob/main/tests/author.json) to `sbom.cdx.json` in your repository root. The workflow checks the format of this file on each pull request.

```yaml
name: Check SBOM
on: pull_request

permissions:
  contents: read

jobs:
  sbom:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false
      - uses: EmbedHarbor/ehbom-action@v1
        id: verify
        with:
          sbom: sbom.cdx.json
          profile: format
```

Use the published action in consumer repositories. Pin it to a reviewed full commit SHA when you need an immutable reference. Keep the workflow on `pull_request` with read-only permissions and use a trusted, fixed file path. The action needs no token, write access, repository secrets or EmbedHarbor account.

With the example file, open the job summary and look for **ALLOW** and **Format VALID**. To check your own SBOM, replace `sbom.cdx.json` with its path.

## Try all profiles in advisory mode

Replace the validation step above with this step to review CISA, BSI and CRA findings before enforcing a decision.

```yaml
      - uses: EmbedHarbor/ehbom-action@v1
        id: verify
        with:
          sbom: sbom.cdx.json
          profile: all
          fail-on-block: 'false'
```

The same example now returns **BLOCK**, with nine failed checks, four warnings and two items for review. The step succeeds and `steps.verify.outputs.gate` still reports `BLOCK`. A HOLD or an execution error still fails the step. Run `ehbom validate sbom.cdx.json --profile all` locally for details. See the [CLI walkthrough](https://github.com/EmbedHarbor/ehbom/blob/main/docs/walkthrough.md) for interactive repair and undo.

To enforce the result, remove `fail-on-block`. If you omit both settings, the action runs all profiles and fails the step on BLOCK.

## Inputs

| Input | Default | Meaning |
| --- | --- | --- |
| `sbom` | Required | Workspace-relative path to a regular, nonempty file up to 20,000,000 bytes. Symlinks, reparse points, Git metadata, absolute paths and parent traversal are rejected. |
| `profile` | `all` | Select `format`, `cisa`, `bsi`, `cra` or a comma-separated list such as `cisa,cra`. Format checks always run. |
| `fail-on-block` | `'true'` | Set to `'false'` for advisory mode. Only a completed BLOCK becomes a successful step. |
| `sarif` | `'false'` | Set to `'true'` to produce a local SARIF 2.1.0 file for completed checks. |

## Decisions and outputs

| CLI decision | CLI exit code | Default step | Advisory step |
| --- | --- | --- | --- |
| ALLOW | 0 | Pass | Pass |
| BLOCK | 1 | Fail | Pass |
| HOLD, unsupported or incomplete | 3 or 4 | Fail | Fail |
| Invalid input path, integrity failure, timeout or execution error | No usable assessment | Fail | Fail |

A recognized document with an invalid schema can return BLOCK. Some profiles then report `FORMAT_REJECTED` or `NOT_ASSESSED`. Even ALLOW applies only to the selected checks. Review warnings, assessment gaps and evidence before making a compliance decision.

| Output | Value |
| --- | --- |
| `gate` | `ALLOW`, `BLOCK` or `HOLD` |
| `exit-code` | Original CLI code, including `1` in advisory mode |
| `report-path` | Absolute path to the local JSON summary under the runner temporary directory |
| `sarif-path` | Local SARIF path when requested and complete, otherwise empty |

Use these paths within the same job. Execution errors may leave all outputs empty. To consume results before enforcing BLOCK, use advisory mode and check the gate explicitly.

## Choose what to share

The action never uploads artifacts, posts comments or requests code scanning permissions. Its job summary contains the decision, profile statuses and counts. The JSON file also includes CLI and contract metadata. Neither includes file paths, document contents or component identifiers.

Optional SARIF includes the repository-relative file name, rule IDs, severity and status for failed checks, warnings and items requiring review. Findings refer to a file as a whole. The temporary detailed assessment used to create SARIF is deleted after processing. Review paths and findings before sharing SARIF.

To retain only the JSON summary for one day, replace the validation step above with these steps. Anyone who can access the artifact can see its counts and decision.

```yaml
      - uses: EmbedHarbor/ehbom-action@v1
        id: verify
        with:
          sbom: sbom.cdx.json
          fail-on-block: 'false'
      - uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: ehbom-summary
          path: ${{ steps.verify.outputs.report-path }}
          if-no-files-found: error
          retention-days: 1
      - name: Enforce the decision
        if: steps.verify.outputs.gate != 'ALLOW'
        run: exit 1
```

## Runner and supply chain

Linux, macOS and Windows on x64 and ARM64 require Bash and Python 3.10+ (`python` on Windows, `python3` elsewhere). No Python packages are required. Use isolated runners for untrusted pull requests. A self-hosted runner must allow execution in its temporary directory and HTTPS access to GitHub release assets.

Each invocation downloads the matching [ehbom v0.1.1 archive](https://github.com/EmbedHarbor/ehbom/releases/tag/v0.1.1). It verifies the SHA-256 digest against [checksums shipped with the action](SHA256SUMS) before extracting the executable. Maintainers verify the signed release provenance when updating these pins. Validation then runs locally using standard input. The SBOM is never included in a network request.

## Track releases

Which SBOM revision did a product version capture? [Explore the release inventory workflow](https://embedharbor.com/solutions/sbom-lifecycle-management/?utm_source=github&utm_medium=referral&utm_campaign=ehbom&utm_content=action_teams). The action runs independently and keeps the SBOM on the runner.

### From a passing check to a release decision

A pull request can pass validation while the release folder contains the wrong inventory. [Check the firmware and SBOM against a delivery manifest](https://embedharbor.com/resources/use-cases/verify-firmware-sbom-pair/?utm_source=github&utm_medium=referral&utm_campaign=release_review&utm_content=action_pair) or [try swapping the inventory locally](https://github.com/EmbedHarbor/.github/tree/main/examples/firmware-sbom/).

For a release review, [compare the evidence available at two dates](https://embedharbor.com/resources/use-cases/reconstruct-release-evidence/?utm_source=github&utm_medium=referral&utm_campaign=release_review&utm_content=action_evidence). These are separate review steps. The Action checks the supplied SBOM on the runner and does not sign the release, upload the files or approve shipment.

## Contribute

Use a synthetic example for [issues](https://github.com/EmbedHarbor/ehbom-action/issues) and tests. Run `python3 -B -m unittest discover -s tests -v` from the checkout. Set `TEST_RELEASE_DIRECTORY` to the directory containing the matching CLI archive for the additional offline integration test. See [release verification](RELEASING.md) for the full procedure.
