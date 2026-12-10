# Aetherix-Hello

**Hello World! in 100 languages.**

A tiny Python script that prints "Hello World!" in 100 languages.

It's a friendly first-run demo: clone it, run one command, see 100
greetings. (It was also our first end-to-end test of publishing with
[LatchKey](https://github.com/DroidSpectre/LatchKey)'s guarded
agent-to-GitHub workflow — the How it was made note below is for the curious.)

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

## How it was made (for the curious)

Written with AI assistance in OpenCode and pushed over SSH under the
LatchKey `github-guardrails` gates (fetch/lease, secret scan, tests,
human approval). See LatchKey's `docs/github-toolkit/` for the full
agent-to-GitHub operating model. You don't need any of that to run it —
`python3 hello.py` is the whole demo.

## License

MIT — do wholesale whatever you like with it. Translations are
best-effort native greetings; corrections via pull request welcome.
