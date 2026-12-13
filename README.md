<!--
SPDX-License-Identifier: AGPL-3.0-or-later
Commercial license available
© Concepts 1996–2026 Miroslav Šotek. All rights reserved.
© Code 2020–2026 Miroslav Šotek. All rights reserved.
ORCID: 0009-0009-3560-0851
Contact: www.anulum.li | protoscience@anulum.li
SCPN Magnetic Cusp Core — README
-->

<div align="center">
  <img src="docs/assets/repo_header.png"
       alt="Opposing field-line bundles form magnetic cusps around a central region.">
</div>

# SCPN Magnetic Cusp Core

[![CI](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/ci.yml)
[![CodeQL](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/codeql.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/codeql.yml)
[![Pre-commit](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/pre-commit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/pre-commit.yml)
[![Security audit](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/security-audit.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/security-audit.yml)
[![Docs](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/docs.yml/badge.svg?branch=main)](https://github.com/anulum/scpn-magnetic-cusp-core/actions/workflows/docs.yml)
[![OpenSSF Scorecard](https://api.scorecard.dev/projects/github.com/anulum/scpn-magnetic-cusp-core/badge)](https://scorecard.dev/viewer/?uri=github.com/anulum/scpn-magnetic-cusp-core)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24912859.svg)](https://doi.org/10.5281/zenodo.24912859)
[![License: AGPL-3.0-or-later](https://img.shields.io/badge/License-AGPL--3.0--or--later-blue.svg)](LICENSE)
[![Commercial license available](https://img.shields.io/badge/Commercial_license-available-success.svg)](mailto:protoscience@anulum.li?subject=SCPN%20Magnetic%20Cusp%20Core%20Commercial%20License)
[![Sponsor](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/anulum)
[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-anulum-ffdd00?logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/anulum)

Governed device-family repository for magnetic-cusp fusion systems within
the SCPN Reactor Systems Research Group. This repository is the designated
owner of device-level truth for the `cusp` configuration of the SCPN Phase
Orchestrator reactor registry (magnetic cusp).

**Evidence maturity: `computational_prototype`** (per-capability; ADR 0002).
Two capabilities are implemented: the device configuration model —
validated parameter objects with documented consistency estimates,
canonical serialisation, and a data-only SPO registry pin
(evidence: `VALIDATION.md#device-configuration-model`) — and the
diagnostic and clock semantics model — synthetic channel and clock
declarations aligned fail-closed with the pinned SPO observability
catalogue (ADR 0003, evidence:
`VALIDATION.md#diagnostic-and-clock-semantics`). No parameter set or
channel describes any real machine or diagnostic; the claim inventory
is empty and verified by the domain validator.

## Scope

This repository owns, for the magnetic-cusp device family:

- the device boundary: plant and experiment truth, lifecycle, and
  configuration policy for devices confining plasma with opposed magnetic
  fields whose point and line cusps form a magnetohydrodynamically stable,
  everywhere-convex boundary, with confinement set by the balance between
  high-beta interior, narrow sheath-scale loss apertures at the cusps, and
  cusp-loss transport;
- cusp-geometry semantics (spindle and picket-fence classes, point-cusp and
  line-cusp loss-aperture declarations) as configuration facets;
- diagnostic semantics, reference frames, and clock identity declarations;
- actuator-response model boundaries and the declared safety envelope;
- the device-owned CONTROL adapter specification;
- the binding to the SCPN Phase Orchestrator reactor registry
  (version `1.0.0`, digest
  `786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090`);
- the machine-readable domain manifest `reactor-domain.json` and the derived
  Studio portfolio descriptor (integration state `not_federated`).

## Explicit exclusions

- **Polywell-style electrostatic confinement**: `SCPN-IEC-CORE`. The SCPN
  registry classifies `polywell` under the magnetic-open family for its
  cusp topology, but the portfolio standard intentionally assigns the
  device to the electrostatic owner because its energy and reaction
  workflow is an electrostatic potential well; this repository owns purely
  magnetic cusp confinement only.
- **Magnetic mirrors** (axial mirror-force confinement): `SCPN-MIRROR-CORE`.
- **Levitated dipole**: `SCPN-LEVITATED-DIPOLE-CORE`.
- **Solver mathematics and validation evidence**: `SCPN-FUSION-CORE` until
  an exact surface passes the reactor family migration gate; no solver code
  exists in, or was copied into, this repository.
- **Typed signal semantics and comparability**: `SCPN-PHASE-ORCHESTRATOR`
  (review-only output; never actuation).
- **Control admission and action formation**: `SCPN-CONTROL` is the sole
  software authority that forms an admitted `ControlAction`.
- **Machine protection**: independent systems retain the final veto.
- **Portfolio presentation, identity, entitlement, and execution gating**:
  `SCPN-STUDIO`.

## Non-claims

This repository is not machine-ready, not safety-certified, and not
reactor-ready. It contains no implemented solver, no controller, no
benchmark result, no experimental correlation, no dataset, and no published
artefact, and no parameter set describes or validates any real machine. Cusp-geometry and fuel-cycle choices are configuration
facets, not separate claims. No capability has reached any
evidence-maturity state beyond `computational_prototype`.

## Installation

The package needs Python 3.12 or later and has no runtime dependencies. It is
installed from this repository; it is not on PyPI yet.

```bash
python3 -m venv .venv
. .venv/bin/activate
python -m pip install "scpn-magnetic-cusp-core @ git+https://github.com/anulum/scpn-magnetic-cusp-core.git@v0.1.0"
```

For an environment whose every download is checked against a hash, install
from a checkout of the release tag. The build back-end comes from its own
hash-locked set first, and the package is then built without build
isolation, so pip fetches nothing unhashed:

```bash
git clone --branch v0.1.0 https://github.com/anulum/scpn-magnetic-cusp-core.git
cd scpn-magnetic-cusp-core
python -m pip install --require-hashes -r requirements-build.txt
python -m pip install --no-build-isolation --no-deps .
```

## Quick start

Validate a synthetic spindle-cusp configuration and evaluate the on-axis
field of one of its coils at the midplane between the pair, with the
configured 10 kA, 0.4 m radius and 0.6 m separation. The parameter set
describes no real machine; the registry pin is the one this repository
binds to.

```python
from scpn_magnetic_cusp_core import configuration_from_record, loop_axis_field_t

record = {
    "identifier": "cusp",
    "geometry": {
        "kind": "spindle",
        "coil_count": 2,
        "coil_radius_m": 0.4,
        "coil_separation_m": 0.6,
    },
    "drive": {"coil_current_ka": 10.0, "opposed_neighbour_currents": True},
    "registry": {
        "version": "1.0.0",
        "digest_sha256": "786d9542ce76c56dd7748fa948b17efed6c073525e527ce90e6d5e29a2d00090",
    },
}
configuration = configuration_from_record(record)
print(configuration.digest_sha256())
print(f"{loop_axis_field_t(current_ka=10.0, radius_m=0.4, axial_m=0.3) * 1e3:.2f} mT")
```

It prints the configuration digest and the single-loop field at the
midplane:

```text
3a508cb9d7573481ff344ce0d413185b260e87e9d779cc94ac8ddaf4dcf0ea6e
8.04 mT
```

`tests/test_readme_quick_start.py` runs this example and compares its output
with the text above.

## Architecture

The five-surface boundary and the position of this repository in the SCPN
ecosystem are defined in [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) and
fixed by
[`docs/adr/0001-repository-boundary.md`](docs/adr/0001-repository-boundary.md).
The threat model is in [`docs/THREAT_MODEL.md`](docs/THREAT_MODEL.md); the
CONTROL adapter contract is in
[`docs/CONTROL_ADAPTER_SPECIFICATION.md`](docs/CONTROL_ADAPTER_SPECIFICATION.md).

## Validation

Every gate currently active in this repository is listed in
[`VALIDATION.md`](VALIDATION.md). The local sequence is:

```bash
make lint        # ruff check + ruff format --check
make typecheck   # mypy --strict src tools tests conftest.py
make test        # pytest with 100 % statement and branch coverage on src/ and tools/
make validate    # domain manifest, descriptor, inventory, and workflow checks
make preflight   # the full fail-closed gate sequence
```

## Security

See [`SECURITY.md`](SECURITY.md) for the supported states and the private
reporting route (<protoscience@anulum.li>).

## Licensing

AGPL-3.0-or-later for the public repository, with a commercial licence
available (see [`NOTICE.md`](NOTICE.md)). Licence texts are under
[`LICENSES/`](LICENSES/); machine-readable licensing metadata follows
REUSE 3.x (`REUSE.toml`).

## Citation

Citation metadata is provided in [`CITATION.cff`](CITATION.cff). Every release
is archived on Zenodo under the concept DOI
[10.5281/zenodo.24912859](https://doi.org/10.5281/zenodo.24912859), which always
resolves to the latest version. The source archive of version 0.1.0 has the
version DOI [10.5281/zenodo.24912860](https://doi.org/10.5281/zenodo.24912860).

<p align="center">
  <a href="https://www.anulum.li">
    <img src="docs/assets/protoscience_logo.png" height="44" alt="PROTOSCIENCE">
  </a>
  <br><br>
  <a href="https://www.anulum.li">
    <img src="docs/assets/anulum_logo.png" height="70" alt="ANULUM">
  </a>
  &nbsp;&nbsp;&nbsp;&nbsp;
  <a href="https://www.anulum.li">
    <img src="docs/assets/fortis_studio_logo.jpg" height="70" alt="Fortis Studio">
  </a>
  <br>
  <em>Developed by <a href="https://www.anulum.li">ANULUM</a> / Fortis Studio under PROTOSCIENCE</em>
</p>

## Text and data mining reservation

The rightsholder, Miroslav Šotek (ANULUM), expressly reserves the use of the
works in this repository for text and data mining, including the collection of
this content for, and its use in, training, fine-tuning or evaluating machine
learning and artificial intelligence models, in accordance with Article 4(3) of
Directive (EU) 2019/790 and the national provisions transposing it.

No permission for such use has been granted beyond what the licence in
`LICENSE` grants. This reservation does not change that licence: uses the
licence permits remain permitted on its terms, including its attribution and
share-alike conditions.

Reservation made on 2026-10-19. Requests for permission: contact the
rightsholder through the contact listed in this repository.
