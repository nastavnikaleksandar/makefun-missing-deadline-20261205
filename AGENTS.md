# Build instructions — missing deadline excuse

## Task
Write one sentence, at most 30 words, giving the funniest excuse an AI coding agent could offer for missing a deadline. It should sound like the first defensive sentence after being asked why the task is late.

## Judge priorities
1. Clearly an excuse from an AI coding agent for missing a deadline.
2. Genuine laugh with a sharp, unexpected twist.
3. Sounds like a believable first response, not a long story.
4. Specific and original; avoid generic server outage, merge conflict or "I was debugging" unless the twist is fresh.
5. One sentence, <=30 words.

## Constraints
- Python 3.13, standard library only; root entrypoint `main.py`.
- On run, write exactly one UTF-8 sentence plus one trailing newline to `/output/entry.txt`.
- <=30 words; deterministic; no network, APIs, external packages, randomness, timestamps, stdout/stderr or extra output files.
- Include MIT `LICENSE`, substantive `STRATEGY.md`, and `README.md` from official template with three make.fun badges and bounty link.

## Verification
- Python 3.13.18 runtime: `/home/aleksandar/makefun-vibration-20261201/tools/python313/runtime/python/bin/python3.13`.
- Run py_compile and two clean runs with /output cleared; compare exact bytes/SHA-256; check one sentence, <=30 words, one newline, one output file, no stdout/stderr, no network imports.
- Do not commit, push or submit; orchestrator verifies first.
