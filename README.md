# .github

The default pull request template, issue forms, discussion form and code of conduct for this account's repositories.

GitHub uses a file from here in every repository of [VincentMSchmitt](https://github.com/VincentMSchmitt) that has no file of that kind of its own. Each text is kept once, so a change reaches all repositories at the same time.

## Usage

There is nothing to install: the files apply by themselves.

| File | What it is | Where it applies |
| --- | --- | --- |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The text a new pull request starts with | Repositories without their own pull request template |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE) | The forms for a bug report, a feature request and a question. Blank issues are off. | Repositories without their own `.github/ISSUE_TEMPLATE/` folder |
| [`.github/DISCUSSION_TEMPLATE/q-a.yml`](.github/DISCUSSION_TEMPLATE/q-a.yml) | The form for a question in the Q&A category of Discussions | Repositories with Discussions switched on and no form of their own |
| [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md) | The code of conduct, Contributor Covenant 3.0 | Repositories without their own code of conduct |

A repository that needs a different text adds its own file, and GitHub then uses that one. For the issue forms this goes by folder: a repository with its own `.github/ISSUE_TEMPLATE/` folder gets none of the forms from here, so it copies the ones it wants to keep.

The licence is not a default. Each repository has its own.

## Contributing

Questions and ideas are welcome as an [issue](https://github.com/VincentMSchmitt/.github/issues).

## License

[MIT](LICENSE) © 2026 Vincent Schmitt. The code of conduct is the [Contributor Covenant 3.0](https://www.contributor-covenant.org/version/3/0/), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
