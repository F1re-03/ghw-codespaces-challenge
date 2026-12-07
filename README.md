# ghw-codespaces-challenge

My submission for the **Code with Codespaces** and **README Challenge** challenges at MLH Global Hack Week: Open Source Week (December 4–10, 2026).

## What this is

A first GitHub Codespaces setup, built to learn how cloud dev environments work:

- `.devcontainer/devcontainer.json` — defines the Codespace: a Python dev image with the Python extension installed automatically and a post-create command that verifies the environment.
- `hello.py` — a small demo script that runs inside the Codespace terminal.

## How to run it

1. Open this repository, click **Code → Codespaces → Create codespace on main**.
2. Wait for the devcontainer to finish building (the Python extension installs on its own).
3. In the Codespace terminal, run:

```bash
python3 hello.py
```

Expected output:

```text
Hello from GitHub Codespaces!
MLH Global Hack Week: Open Source Week
```

## What I learned

- How a devcontainer describes a reproducible development environment as code, so anyone can rebuild the exact same setup.
- How Codespaces builds that environment in the cloud and opens it in a browser-based VS Code.
- How to verify the environment end to end by running a script in the integrated terminal.

## Files

| File | Purpose |
| --- | --- |
| `.devcontainer/devcontainer.json` | Codespace configuration (image, extensions, post-create command) |
| `hello.py` | Demo script run in the Codespace terminal |
| `README.md` | This file |
