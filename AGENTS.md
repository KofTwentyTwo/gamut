# gamut

Level: Everything

Use `KofTwentyTwo/standards` on `main` at `~/.local/share/standards`. For a fresh copy, run `git clone --depth 1 --branch main git@git.kof22.com:KofTwentyTwo/standards.git ../kof-standards` in bash.
Read `CORE.md`, `practice/agents.md`, `code/README.md` and `practice/changes.md`. For the files you change, see `code/python.md`.

## Commands

```bash
python3 -m json.tool theme.schema.json > /dev/null && python3 tools/generate_example.py
```

## Map

`SPEC.md` describes the color rules. `theme.schema.json` defines the format and `tools/generate_example.py` produces the example.

## Traps

Regeneration writes files. Compare the example and gate report with the spec in a disposable checkout.

## Differences

None.
