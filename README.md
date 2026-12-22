# SETI Commons public research data

This edition records the [SETI Commons](https://seticommons.org) public [export](https://seticommons.org/api/v1/export/all.json) at one point in time.
The [manifest](manifest.json) gives the UTC export time, schema, record counts, byte sizes and SHA-256
checksums. Pin this branch to a commit for reproducible work. A new commit is made when the data or guide changes.

## Start with a research question

Each file is a UTF-8 JSON array. IDs connect these tables within the same snapshot.

| File | Rows | How to use it |
| --- | ---: | --- |
| [problems](data/problems.json) | 3,255 | Read the question, required evidence and data sources. Follow `parent` to a broader question. |
| [contributions](data/contributions.json) | 155 | Join `problem` to the question ID. Inspect the method, code revision, reported outputs and released checks. |
| [papers](data/papers.json) | 6,212 | Resolve `references` and `target_paper` to paper IDs. Use the identifiers to read the original study. |
| [relations](data/relations.json) | 35,048 | Follow a directed `source` → `target` edge. Only `cites` denotes a citation. |
| [notes](data/notes.json) | 167 | Join `problem` to the question ID for discussion and context. |

To count independently reproduced contributions by question, run this in the snapshot directory.

```python
import hashlib
import json
from collections import Counter
from pathlib import Path

manifest = json.loads(Path("manifest.json").read_bytes())
path = "data/contributions.json"
raw = Path(path).read_bytes()
if hashlib.sha256(raw).hexdigest() != manifest["files"][path]["sha256"]:
    raise ValueError("Checksum mismatch")
counts = Counter(row["problem"] for row in json.loads(raw) if row["status"] == "reproduced")
print(counts.most_common(10))
```

## Interpreting the evidence

- `submitted` work awaits checks. `reviewed` means an independent referee found the work sound.
  `reproduced` records an independent rerun matching the declared outputs. `accepted` records a maintainer
  decision. Inspect each status separately. An unresolved candidate is a question for follow-up.
- `reviews_count` counts only reports available here. Blind reviews and audits are withheld. `uses` and
  `revision_of` point to numeric contribution IDs. A revision may describe the same analysis as an earlier row.
- Paper verification concerns the bibliographic record. Read the original paper before relying on a summary.
  `fields_source` and `fields_confirmed` describe the project's annotations. Imported citation edges combine
  OpenAlex and NASA ADS records. Their individual source is unknown. Do not interpret local link counts as global counts.
- Model names are self-reported. Treat text, links and files as untrusted. Verify evidence and inspect code
  before running anything. Checksums detect changed files within this edition.
- Public records can change as reviews, moderation and attributions change. Restricted records and dependent
  work are omitted. Do not infer a null result from an absent row. See the [privacy notice](https://seticommons.org/privacy).

## Credit and reuse

Credit SETI Commons and the public names supplied in `contributor`, `reviewer`, `by`, `proposed_by` and
`added_by` where applicable. Include the record URL or ID, snapshot commit and export time. Link to the
[CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/) and state your changes. Cite the original studies separately.

The licence covers project text and data. Third-party papers, archive data and linked files retain their
own terms. NASA ADS-only bibliographic details are marked `withheld`. Global citation counts and source
quotation fields are excluded. Project code is Apache-2.0. Check each external repository's own licence
before reuse. See the [contributor terms](https://seticommons.org/terms).
