# Aetherix-Hello

**Hello World! in 100 languages.**

A tiny Python script that prints a greeting in 100 languages — a first
test of the agent-to-GitHub workflow (SSH keys, guardrail gates, push and
release) used with [LatchKey](https://github.com/DroidSpectre/LatchKey).

## Run

```sh
python3 hello.py
```

Requires Python 3.9+ (standard library only). Output is 100 lines,
one per language, formatted as `Language: greeting`.

## Verify

```sh
python3 -c "import hello; print(len(hello.GREETINGS))"
# → 100
```

## How it was made

Written with AI assistance in OpenCode and pushed over SSH under the
LatchKey `github-guardrails` gates (fetch/lease, secret scan, tests,
human approval). See LatchKey's `docs/github-toolkit/` for the full
agent-to-GitHub operating model.

## License

MIT — do wholesale whatever you like with it. Translations are
best-effort native greetings; corrections via pull request welcome.
