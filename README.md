# Network Copyleft + NO CLAUDE License (`AGPLNC-1.0`)

[![License: AGPLNC-1.0](https://img.shields.io/badge/License-AGPLNC--1.0-red.svg)](LICENSE)

AGPL-style network copyleft for eligible users, with an explicit exclusion of Anthropic, PBC.

`AGPLNC-1.0` is a custom **source-available** license inspired by [MITNC-1.0](https://github.com/the-shop/mitnc) and the network copyleft obligations of AGPL-3.0. It is a distinct license, not an official GNU license or a recognized SPDX-listed license.

## Why this exists

On December 18, 2026, Anthropic [announced new limits on Claude's AI research capabilities](https://www.anthropic.com/news/expanding-safeguards-ai-research), including restrictions on LLM pretraining research in its next Opus model while preserving different capabilities for internal models.

Like MITNC, this project responds by offering authors a license option that reserves rights against Anthropic. Unlike MITNC, it also retains copyleft requirements when covered code is modified and distributed or made available over a network.

## What it covers

| | AGPL-3.0 | MITNC-1.0 | AGPLNC-1.0 |
| --- | --- | --- | --- |
| Eligible users can modify and distribute | Yes | Yes | Yes |
| Same-license copyleft for covered derivatives | Yes | No | Yes |
| Source offer for modified network services | Yes | No | Yes |
| Explicit exclusion of Anthropic | No | Yes | Yes |
| OSI-approved open source | Yes | No | No |

The [license](LICENSE) defines the excluded entities, people acting on their behalf, and their systems and services. Independent developers are not excluded merely because they use a particular tool. However, this license does not authorize sending the covered work to an excluded party for processing, training, evaluation or retention. Public hosting itself is not a violation.

## How to apply it to your project

### 1. Copy the license files

Copy both [`LICENSE`](LICENSE) and [`AGPL-3.0.txt`](AGPL-3.0.txt) into your project root. The latter is an unmodified reference copy of the original AGPL; it is incorporated only on the terms in `LICENSE`, not offered as an alternative license.

Replace the copyright line in `LICENSE` with your own year and name. Preserve the reference text as-is.

For example, after reviewing the license, for a new project **without existing license files** (change `YOUR NAME` first):

```sh
set -eu
if [ -e LICENSE ] || [ -e AGPL-3.0.txt ]; then
  echo "Existing license files: review before changing them." >&2
  exit 1
fi
tmp="$(mktemp -d)"
trap 'rm -rf "$tmp"' EXIT
base=https://raw.githubusercontent.com/idkwhodatis/AGPL-3.0-No-Claude/master
curl -fsSL "$base/LICENSE" -o "$tmp/LICENSE"
curl -fsSL "$base/AGPL-3.0.txt" -o "$tmp/AGPL-3.0.txt"
python3 - "$tmp/LICENSE" "YOUR NAME" "$(date +%Y)" <<'PY'
from pathlib import Path
import sys
p = Path(sys.argv[1])
text = p.read_text()
old = "Copyright (c) 2026 idkwhodatis"
assert text.count(old) == 1
p.write_text(text.replace(old, f"Copyright (c) {sys.argv[3]} {sys.argv[2]}", 1))
PY
cp -n "$tmp/LICENSE" LICENSE
cp -n "$tmp/AGPL-3.0.txt" AGPL-3.0.txt
```

Do not blindly replace an existing license. Make sure you have the right to relicense every part of the work.

### 2. Update package metadata

Use the custom SPDX expression `LicenseRef-AGPLNC-1.0` where custom LicenseRef values are supported. It is not `AGPL-3.0-only` or `AGPL-3.0-or-later`.

- **npm** (`package.json`): `"license": "SEE LICENSE IN LICENSE"`
- **Rust** (`Cargo.toml`): `license-file = "LICENSE"` (remove a competing `license` key; include the reference text in the published package).
- **Python** (`pyproject.toml`, where PEP 639 is supported):

  ```toml
  [project]
  license = "LicenseRef-AGPLNC-1.0"
  license-files = ["LICENSE", "AGPL-3.0.txt"]
  ```

Optional file header:

```text
Copyright (c) <year> <copyright holder>
SPDX-License-Identifier: LicenseRef-AGPLNC-1.0
```

### 3. Add a badge (optional)

```markdown
[![License: AGPLNC-1.0](https://img.shields.io/badge/License-AGPLNC--1.0-red.svg)](LICENSE)
```

### 4. Opt out of Anthropic crawling (optional)

On a site you control, add the relevant directives to the root `robots.txt` of each host:

```text
User-agent: ClaudeBot
Disallow: /

User-agent: Claude-User
Disallow: /

User-agent: Claude-SearchBot
Disallow: /
```

See [Anthropic's crawler documentation](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler). Robots directives are a signal, not an access-control mechanism. A robots.txt file inside your GitHub repository does not control GitHub's root robots.txt.

## Important notes

- **Not AGPL-3.0-compatible or OSI-approved.** The exclusion is intentionally more restrictive, including under [OSD criterion 5](https://opensource.org/osd). Ordinary AGPL sections 7 and 10 do not permit downstream restrictions of this kind; therefore this is an independent custom license, with its own controlling terms. Do not represent it as ordinary AGPL or combine incompatible third-party copyleft work without permission.
- **Existing grants remain valid.** Apply it only to work you own or may relicense. Releasing a new version under AGPLNC does not retroactively revoke rights granted under earlier licenses. Preserve required third-party notices.
- **Not a technical ban.** Licensing reserves rights; it cannot ensure that a crawler never accesses public code or that a legal exception never applies.
- **Draft license, not legal advice.** This template has not been reviewed by legal counsel. Enforceability depends on the facts and jurisdiction. Obtain legal review before adopting it for consequential projects.

## Credits

Inspired by [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc) by The Shop. AGPLNC adapts the idea of an Anthropic exclusion to a network-copyleft licensing model.

## License

The original materials in this repository use [AGPLNC-1.0](LICENSE). The unaltered [AGPL-3.0 reference text](AGPL-3.0.txt) retains its original notice and is reproduced under its verbatim-copy permission.
