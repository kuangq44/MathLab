# Exact density of two-fault locating-dominating codes of type B in the infinite square grid

Shuai Zhang (Beijing Forestry University) and Shuhao Zhang (Beijing Technology and Business University), 2026-12-09.

**Theorem:** The minimum density is 19/42. A periodic construction of index 42 matches an exhaustive integer boundary-potential certificate on 5×5 windows.

- [All versions (concept DOI 10.5281/zenodo.25001802)](https://doi.org/10.5281/zenodo.25001802)
- [Published version 1 and DOI](https://doi.org/10.5281/zenodo.25001803)
- [Manuscript PDF](https://zenodo.org/records/25001803/files/manuscript.pdf?download=1)
- [Complete LaTeX, certificate and reproduction ZIP](https://zenodo.org/records/25001803/files/Paper4_LDB_19_42_20261209.zip?download=1)

SHA256 of version 1 manuscript.pdf: `588c5737d229c831a6aa4f0999f283c73726ea24fbaa5f894fea3c5499b4848c`

SHA256 of version 1 reproduction ZIP: `9d67529e0c0623110c448f5885277149c17ce59330ceea0281c3c517c0940734`

## Reproduction

Extract the published ZIP, enter `reproduction/`, and run:

```sh
python audit_upper.py
g++ -O3 -std=c++17 audit_lower.cpp -o audit_lower
./audit_lower
```

Keep assertions enabled. The expected checks are 5,878 fault pairs with no collisions; 34,947 admissible 4×4 patterns with minimum residual 0; 9,692,705 admissible 5×5 patterns with minimum residual 32; and equality at all 42 periodic representatives. The complete proof and AI contribution disclosure are available in the Zenodo release. This is a computer-assisted preprint; it has not undergone external peer review. Published release: CC BY 4.0.

## Revision status

Version 2 (10 December 2026) revises the exposition, typesetting, data availability and author-led research/AI assistance disclosure. The mathematical theorem and verification materials are unchanged. The revision is staged at Zenodo and awaits final publication; the links and checksums above refer to the published version 1. The concept DOI links to the latest published version.
