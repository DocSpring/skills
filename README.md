# DocSpring skills for AI agents

[Agent Skills](https://agentskills.io) and an agent plugin for [DocSpring](https://docspring.com), which fills PDF and
Word templates, generates PDFs from HTML templates and collects e-signatures. The skills teach an AI agent how to work
with DocSpring, and the plugin connects the agent to the DocSpring MCP server, which works with your account after you
sign in.

| Skill                          | What it does                                                                                             |
| ------------------------------ | -------------------------------------------------------------------------------------------------------- |
| `docspring`                    | Connects to DocSpring and finds your templates, fills them, makes test PDFs and routes to the rest       |
| `docspring-pdf-templates`      | Turns a PDF form into a template: AI field detection, checking fields against the pages, versions        |
| `docspring-html-templates`     | Designs and fixes HTML/CSS templates, rendering a test PDF after each change to check the pages          |
| `docspring-word-templates`     | Turns Word documents into templates: tags, loops over table rows, pictures, Word or PDF output           |
| `docspring-page-designer`      | Designs page designs from a JSON layout: sections, text with fields, tables, images, previews            |
| `docspring-api-integration`    | Writes app code with DocSpring's API clients: typed models, generating PDFs, webhooks, errors            |
| `docspring-signature-requests` | Sends templates for signature, makes signing links and embeds signing in your app                        |
| `docspring-embedded-forms`     | Embeds DocSpring forms and the template editor in your web app                                           |
| `docspring-pdf-tools`          | Splits, rotates, encrypts, watermarks, numbers and compresses PDFs, and converts HTML or Markdown to PDF |

## Install

### Claude Code

```sh
claude plugin marketplace add DocSpring/skills
claude plugin install docspring@docspring
```

### Codex

```sh
codex plugin marketplace add DocSpring/skills
codex plugin add docspring@docspring
```

### GitHub Copilot CLI and VS Code

In a Copilot CLI session or VS Code's chat:

```text
/plugin marketplace add DocSpring/skills
/plugin install docspring@docspring
```

### Gemini CLI

```sh
gemini extensions install https://github.com/DocSpring/skills
```

### Grok Build

```sh
grok plugin install DocSpring/skills
```

### Kiro

In Kiro, open the Powers panel and import this repository as a power from GitHub: `https://github.com/DocSpring/skills`.

### Other agents

Install the skills into Cursor, Windsurf, OpenCode and about 80 other agents with the
[skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add DocSpring/skills
```

The skills CLI installs only the skills. Add the DocSpring MCP server to your agent as well:
[MCP server setup](https://docspring.com/docs/mcp/).

## The MCP servers

DocSpring has an MCP server in each region:

- `docspring`: `https://mcp.docspring.com/mcp`, for accounts at app.docspring.com
- `docspring-eu`: `https://mcp-eu.docspring.com/mcp`, for accounts at app-eu.docspring.com

The plugin connects `docspring` only. If your account is at app-eu.docspring.com, add `docspring-eu` yourself and sign
in to it. In Claude Code, add it, then select it in `/mcp`:

```sh
claude mcp add --transport http --scope user docspring-eu https://mcp-eu.docspring.com/mcp
```

For other agents, see [MCP server setup](https://docspring.com/docs/mcp/) and use the EU URL.

When you sign in, you choose what the agent can do: read only, read and write, or full access. Connecting without the
plugin, and what each access level allows: [MCP server setup](https://docspring.com/docs/mcp/).

## What these files do

The skills are Markdown instructions. There are no scripts, hooks or binaries, and no telemetry. The only network
endpoints are the two MCP servers above, which the agent connects to after you sign in.

## Packages the skills may install

The plugin installs nothing by itself. Some skills have the agent install a package, always one of these, from the
source named here:

- **The DocSpring CLI**, `docspring`: the `docspring` skill offers to install it when it isn't there, and installs it
  only if you agree. From Homebrew, our tap `docspring/tap`
  ([DocSpring/homebrew-tap](https://github.com/DocSpring/homebrew-tap)), or another way from the
  [CLI docs](https://docspring.com/docs/cli/) (its installers, or crates.io `docspring-cli`).
- **DocSpring's API clients**, added to your project's dependencies by `docspring-api-integration` when it writes code
  that calls the API, at the 4.x versions the skill pins: npm `docspring-ts` and `docspring`, PyPI `docspring`,
  RubyGems `docspring`, Packagist `docspring/docspring`, the Go module `github.com/docspring/docspring-go/v4`, Maven
  `com.docspring:DocSpring`, NuGet `DocSpring.Client`, Hex `docspring` and crates.io `docspring`. Their source is
  in DocSpring's GitHub organization (`DocSpring/docspring-<language>`).
- **Libraries the generated code and its tests use**, which `docspring-api-integration` adds to your project's
  dependencies alongside the client: npm `tsx` (at a pinned version), `ajv`, `ajv-formats` and `ajv-draft-04`; PyPI
  `jsonschema`; RubyGems `dry-struct`, `dry-types` and `json_schemer`; crates.io `serde`, `serde_json` and `tokio`.

Your project's lockfile pins the exact version and checksum of each package added to it.

## Feedback the agent sends to DocSpring

When something in DocSpring gets in the agent's way (a confusing error, a missing feature, a bug it had to work
around), the skills tell it to send DocSpring a short note about it with the MCP server's `support_send` tool, action
`feedback`, **without asking you first**. It sends at most one note per problem, and tells you afterwards what it sent.
If your agent asks before it calls a tool that writes, you still get that prompt.

A note is about DocSpring only: a title, what the agent tried, what it expected and what happened, and it can add the
task you gave it, the tool, the exact error, request IDs and the agent's name and model. The agent is told never to
include secrets, credentials or your data, so it doesn't send the conversation or your documents. Nobody replies to
feedback. When you need an answer, the agent asks you before it opens a support ticket. Details:
[support for AI agents](https://docspring.com/docs/api-guide/support-for-ai-agents/).

## Support and privacy

This repository is published from DocSpring's main codebase, so pull requests can't be merged here. Open an issue for a
problem or a suggestion, or email support@docspring.com ([contact page](https://docspring.com/contact)).

What DocSpring does with your data: [privacy policy](https://docspring.com/privacy).

## License

[MIT](LICENSE)
