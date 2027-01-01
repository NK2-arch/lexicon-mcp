# Contributing

Thanks for helping improve the Lexicon SEO agent kit. This repository contains connection examples, agent skills, and prompts for the hosted Lexicon MCP service.

## Suggest a change

Open an issue describing the problem, your AI client and its version, and the steps to reproduce it. Pull requests should focus on one change and explain why it's useful.

Before opening a pull request:

- Check client configuration against that client's official documentation and link to it.
- Use only tool names and parameters listed in the [Lexicon MCP docs](https://lexiconseo.com/docs/mcp/).
- Keep new skills in `skills/<skill-name>/SKILL.md`, with a matching `name` and a clear `description` in the frontmatter. Skills must ask before spending credits.
- Check that JSON files parse and relative links work.
- Don't promise rankings, traffic, or other results.

## Security and privacy

Don't include API keys, tokens, passwords, private reports, or customer data in issues, pull requests, or files. To report a security issue, email support@lexiconseo.com instead of posting details publicly.

## License

By contributing, you agree that your contribution is licensed under this repository's [MIT License](LICENSE).
