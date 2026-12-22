# HydroNode-Library

Arduino library for own sketches: signed readings, commands, offline buffer, battery guard, any transport.

```bash
python3 extras/test/run_tests.py          # host tests, no board needed
bash extras/test/compile_examples.sh      # examples for real boards
```

There is no CI, run the host tests before every merge.

- A release is the version in `library.properties`, an entry in `CHANGELOG.md` and a signed tag `X.Y.Z` without `v`.
  Arduino Library Manager and PlatformIO pick up every tag on their own, so a tag cannot be taken back.
- Existing sketches must keep compiling without a change. Flash size matters: only included headers are compiled, and a
  feature that is not used must not be linked.
- `extras/test/vectors/signature-vectors.json` is a copy from `hydronode-sdk`, change it there first.
- ESP8266 has too little memory for the full set of root certificates during TLS, it gets the ECDSA roots only.
- `hydronode-firmware` uses this library through a pinned tag.
- Commits are short, GPG-signed and without an AI trailer. Pull requests, merges and tags only when the maintainer asks.
