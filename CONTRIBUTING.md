# Contributing to LaTeXuno

[Browse open issues](https://github.com/ohi07/LaTeXuno/issues) and check for an existing pull request. If you want a starting point, try one of these tasks.

See the [roadmap and contributor workstreams](README.md#ways-to-contribute). For a first PR, try [#1 citation search empty state](https://github.com/ohi07/LaTeXuno/issues/1) or [#2 accessible labels](https://github.com/ohi07/LaTeXuno/issues/2). If you have TeX installed, [#8 multilingual rendering QA](https://github.com/ohi07/LaTeXuno/issues/8) and [#19 real-platform package QA](https://github.com/ohi07/LaTeXuno/issues/19) welcome test reports without code. For figure workflows, see [#18](https://github.com/ohi07/LaTeXuno/issues/18). Check for assignees and open PRs first; comment with a short approach and coordinate before starting.

1. Fork the repository and clone your fork. From its root run `git switch -c fix/short-description`.
2. Follow the [setup instructions](README.md#quick-start). Skip cloning a second time.
3. Make one focused change. For a bug, include a failing example that passes after the fix.
4. Run the checks below. Push your branch with `git push -u origin HEAD` and open a pull request against `ohi07/LaTeXuno:main`. Link the issue and explain how to verify the change.

## What makes a contribution useful

- Choose one scoped change, and link the relevant issue. Add regression tests or reproducible manual steps. State what you tested and what you could not test.
- For a platform report, include OS, architecture, commit or artifact, TeX distribution/engine, expected and observed behavior and the smallest synthetic reproduction. Do not share unpublished papers, private paths or secrets.
- For UI changes, check keyboard access, focus, narrow layouts and accessible labels. For LaTeX changes, keep existing projects compatible, verify save/export behavior and do not enable shell escape or install packages automatically.
- Reviews, translations, documentation, accessibility feedback and synthetic examples are welcome. Propose large architecture changes in an issue before writing code.

## Local checks

Use Python 3.10+ and Node.js. Install Git and the TeX tools in the quick start for full integration coverage. Check the test summary for skipped cases.

```sh
python -m unittest discover -s tests -v
node --check web/app.js
python packaging/verify.py
```

For editor changes, start `python app.py`, create a **Research paper**, edit a heading, save and compile. Reopen the project and confirm the edit persisted. For reference changes, use a fictional BibTeX entry and verify citation insertion without online lookup.

Keep standard LaTeX projects compatible and avoid mandatory network services. Contributions follow [Apache-2.0](LICENSE). Keep notices intact and identify any third-party material and license. See [security reporting](SECURITY.md).

## Community

Use a disposable project. Remove unpublished research, local paths, access tokens and personal details from logs and images. Only compile trusted sources. See our [code of conduct](CODE_OF_CONDUCT.md).
