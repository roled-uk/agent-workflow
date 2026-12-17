# Contributing

Contributions improve the guidance, prompts and templates. Keep suggestions
general and tool-neutral where possible, and distinguish examples from required
steps.

## Set up and check

Download or clone the repository and edit the Markdown in a text editor. There is
no application to build or run and no behavioural test suite.

Install `lychee` and `markdownlint-cli2` to run the same checks as CI, from the
repository root:

```sh
lychee --offline --no-progress '**/*.md'
markdownlint-cli2 '**/*.md' '.github/**/*.md'
```

The link check runs offline, so it checks local links without requesting external
sites. CI also lints Markdown using [.markdownlint.jsonc](.markdownlint.jsonc).

## Writing standard

Use UK spelling, straight quotes, clear headings and concise instructions. Follow
the existing Markdown style. Keep placeholders generic and examples free of
secrets, personal data and machine-specific paths. Check that relative links
resolve and that a reader can follow the proposed workflow.

Keep pull requests small, run the checks and describe what changed, why and how
you checked it. Report any checks you could not run. Use the issue forms for
problems or suggestions and follow [the security policy](SECURITY.md) for
vulnerabilities.
