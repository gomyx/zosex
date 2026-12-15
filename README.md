# zosex

zosex is a Python utility that inspects Dockerfiles for user root issues and returns a precise exit code.

zosex - user root for Dockerfiles, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/zosex/releases)
- [Wiki](https://github.com/gomyx/zosex/wiki)

## Getting it

```sh
pip install git+https://github.com/gomyx/zosex
```

Single file, standard library only. Works on Python 3.10 or newer.

## Running it

```sh
python -m zosex sample.docker
```

From code:

```python
from main import run

code = run(["--fail-fast", "sample.docker"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 2 unreadable input.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `--limit N` | inspect at most N instructions |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |

## Motivation

The short version: a .dockerignore file controls what reaches the build context. Also, each RUN line creates a layer, so cleanup in a later line does not shrink the image.

## What it catches

- Shell-form CMD runs under /bin/sh -c and does not receive signals directly.
- ADD auto-extracts local tar archives while COPY does not.
- Build arguments declared before FROM are only visible to FROM lines.

## Questions

**Why one file?**
So it can be vendored into a repo and reviewed in a few minutes.

**Does it work in pipelines?**
That is the main use. Check the exit code, or parse the ndjson.

**Is the ordering deterministic?**
Findings are ordered by position, then by rule name.

**Will it modify my Dockerfiles?**
No. `--write` creates a separate file and leaves the original alone.


## Helping out

Patches with a fixture are easy to merge.

## Notes on Dockerfiles

A .dockerignore file controls what reaches the build context. Each RUN line creates a layer, so cleanup in a later line does not shrink the image. Shell-form CMD runs under /bin/sh -c and does not receive signals directly. ADD auto-extracts local tar archives while COPY does not. Build arguments declared before FROM are only visible to FROM lines. The latest tag is mutable and breaks reproducible builds.

## Sample output

```
zosex [note] instruction #1: a .dockerignore file controls what reaches the build context
zosex [pass] instruction #2: each RUN line creates a layer, so cleanup in a later line do
zosex [note] instruction #3: shell-form CMD runs under /bin/sh -c and does not receive si
zosex [repair] instruction #4: ADD auto-extracts local tar archives while COPY does not
zosex [note] instruction #5: build arguments declared before FROM are only visible to FRO
zosex [note] instruction #6: the latest tag is mutable and breaks reproducible builds
zosex [repair] instruction #7: a .dockerignore file controls what reaches the build context
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Output is ordered and reproducible. Strict by default, with flags to loosen. Ambiguity is reported, never guessed.

## History

- v0.1.0: initial tagged release.
