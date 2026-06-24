# py-no-manifest ❌

A lone Python source file (`main.py`, stdlib `http.server`) with **no manifest
at all** — no `requirements.txt`, `pyproject.toml`, `Pipfile`, or `setup.py`.

## Expected on deploy
**DZBUILD000 ERROR — correct rejection.** Language detection keys on the
manifest files; with none present, the repo is not recognised as a (buildable)
Python project and the build is rejected with DZBUILD000.

This is the intended rejection — the ERROR is the pass condition. Do not add a
manifest; its absence is the test.

## Run
```bash
python main.py   # valid locally; the platform should still reject (no manifest)
```
