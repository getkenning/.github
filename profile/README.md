# Kenning

**Know what you copied.** Kenning checks every crypto address you copy and
catches address poisoning and clipboard-hijacking malware before you paste.
Everything runs on your computer; nothing is sent anywhere unless you turn it
on.

| Repository | What it is |
|---|---|
| [kenning](https://github.com/getkenning/kenning) | The Windows tray app, the `ken` command line, and `kenning-engine`, the recognition engine other programs can embed |
| [spec](https://github.com/getkenning/spec) | The detection rules and the public test corpus every implementation has to pass |
| [labels](https://github.com/getkenning/labels) | Public address labels (tokens, exchanges, contracts), each with a source anyone can check |
| [website](https://github.com/getkenning/website) | [getkenning.vercel.app](https://getkenning.vercel.app) |

## Taking part

- **Add a label:** one entry in [labels](https://github.com/getkenning/labels)
  with a link that proves it. The easiest first pull request.
- **Found a lookalike Kenning missed?** Report it
  [privately](https://github.com/getkenning/kenning/security/advisories/new);
  it becomes a case in [spec](https://github.com/getkenning/spec).
- **Building a wallet?** Embed `kenning-engine` and run the corpus from
  [spec](https://github.com/getkenning/spec) against it.

Every repository follows the same
[contributing guide](https://github.com/getkenning/.github/blob/main/CONTRIBUTING.md)
and [code of conduct](https://github.com/getkenning/.github/blob/main/CODE_OF_CONDUCT.md).
