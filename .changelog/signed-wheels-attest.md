---
changelogs: minor
---

Python packages published through PyPI Trusted Publishing now carry PEP 740 attestations: the action signs each distribution with Sigstore and uploads it with `twine upload --attestations`. Set the new `pypi-attestations` input to `false` to turn this off.
