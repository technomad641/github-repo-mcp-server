# github-repo-mcp-server

An MCP (Model Context Protocol) server that lets an AI assistant query GitHub
on your behalf — your own repos, issues, PRs and CI status, plus discovery of
trending repos by topic across public GitHub.

Read-only. Built as a learning project, to understand MCP by implementing all
three primitives (tools, resources, prompts) rather than just tools, which is
where most examples stop. See [SPEC.md](./SPEC.md) for the full design.

## Architecture

```mermaid
flowchart LR
    subgraph Host["MCP Host (Claude Code / Claude Desktop / Cursor)"]
        AI["AI assistant"]
    end

    AI <-->|"JSON-RPC over stdio"| Server

    subgraph Server["github-repo-mcp-server"]
        direction TB
        Tools["Tools (13)\npersonal-scope + search_trending_repos"]
        Resources["Resources (3)\nrepo://.../readme, issues/{n}, pulls/{n}"]
        Prompts["Prompts (3)\nreview summary, weekly digest, trending"]
        Config["config.ts\nrepo allowlist"]
        Client["client.ts\nOctokit + throttling"]

        Tools --> Config
        Resources --> Config
        Tools --> Client
        Resources --> Client
        Prompts -.->|"instructs AI to call"| Tools
    end

    Client -->|"personal-scope calls\n(allowlist-gated)"| GH["GitHub REST API"]
    Tools -->|"search_trending_repos\n(not allowlist-gated)"| GH

    GH -->|"read-only, fine-grained PAT"| Repos[("Your repos\n+ public GitHub data")]
```

Two trust boundaries drive the design:

- **Personal scope** — every tool touching a specific repo is checked against
  `config.json`'s allowlist first. A token scoped to your repos *plus* code
  enforcing the allowlist means the server physically cannot read a repo you
  didn't list, even if asked.
- **Global discovery** — `search_trending_repos` is exempt, since it searches
  public GitHub at large rather than a specific repo. Same API, different
  trust model, so it's routed differently in code, not just documented
  differently.

Prompts sit above both: they don't call GitHub, they return instructions
telling the AI which tools to call and how to summarize — a server-hosted
playbook every connecting client gets for free.

## Setup

Requires Node.js 18+ (developed against Node 20; see `.nvmrc`). Everything
below is plain npm — macOS, Linux and Windows all work unchanged.

1. Copy `.env.example` to `.env` (`cp .env.example .env`, or `Copy-Item
   .env.example .env` in PowerShell) and set `GITHUB_TOKEN` to a
   [fine-grained PAT](https://github.com/settings/tokens?type=beta) with
   read-only `Contents`, `Issues`, `Pull requests` and `Actions`, scoped to
   the repos you want reachable.
2. List those repos as `"owner/repo"` strings in `config.json` — the
   allowlist. `search_trending_repos` is exempt.
3. `get_notifications` also needs the token's **Notifications** *account*
   permission (a separate section from repository permissions). Every other
   tool works without it.

```bash
npm install
npm run dev     # run directly via tsx
npm run build   # compile to dist/
npm start       # run the compiled server
```

It speaks stdio and is meant to be launched by an MCP host, not run
standalone.

## Tools

**Personal scope** (allowlist-gated): `get_repo`, `list_repos`,
`list_branches`, `list_commits`, `get_file_contents`, `list_issues`,
`get_issue`, `list_pull_requests`, `get_pull_request`, `search_code`,
`get_workflow_runs`, `get_notifications`.

**Global discovery** (not gated): `search_trending_repos` — trending repos for
a topic, ranked by star velocity among recently-created repos. A documented
proxy for github.com/trending, which has no official API. (Nor is "trending in
the US" answerable at all — repos have no geography field.)

## Resources

| URI template | Content |
|---|---|
| `repo://{owner}/{repo}/readme` | The repo's README, as markdown |
| `repo://{owner}/{repo}/issues/{number}` | Issue title, body, comments |
| `repo://{owner}/{repo}/pulls/{number}` | PR title, description, diff stats |

## Prompts

| Name | What it does |
|---|---|
| `summarize_prs_for_review` | Finds open PRs and summarizes which need attention |
| `weekly_repo_digest` | Commits, issues, PRs and CI status from the last week |
| `whats_trending` | Trending public repos for a GitHub topic |

## Testing

```bash
npm test        # typecheck (src + test), then the full vitest suite
npm run typecheck
```

32 tests run through the real MCP protocol layer — an `McpServer` and
`Client` over an in-memory transport — with `@octokit/rest` mocked, so they
exercise real schema validation and routing without live API calls.

For manual testing, [MCP Inspector](https://github.com/modelcontextprotocol/inspector)
gives a web UI to call any tool interactively:

```bash
npm run build   # inspector launches the compiled server
npx @modelcontextprotocol/inspector@latest node --env-file=.env dist/index.js
```

It prints a localhost URL with an auth token pre-filled — treat that link like
a credential. (Inspector v2 lists Node 22+ as required; it runs fine on Node
20 with an `EBADENGINE` warning.)

## Status

All planned milestones (M0–M6) complete: scaffold, GitHub client + allowlist,
12 personal-scope tools, trending discovery, resources, prompts, tests and
rate-limit hardening.

Tier 2 write tools (create issue, comment) were scoped out of v1 on purpose —
see SPEC.md §11.

## What we learned

**About MCP:**
- It's JSON-RPC 2.0 underneath. Once you've seen the `initialize` handshake
  and one `tools/call` round trip, you've seen the whole protocol.
- Tools, resources and prompts are genuinely different primitives, not three
  names for one thing. Tools are actions the AI invokes; resources are
  addressable content readable without a tool call; prompts are server-authored
  instructions about which tools to call. Building all three is what made the
  distinction click.
- A server is trust-boundary-agnostic by default — MCP provides no scoping, so
  the allowlist pattern here exists because the author has to build it.

**From testing against real data**, which surfaced what a "does it compile"
check would have missed:
- **GitHub's code search doesn't index unstarred forks.** `search_code`
  returned 0 results with `incomplete_results: true` against a fresh fork —
  confirmed via raw `curl` as GitHub's indexing limitation, not a bug.
- **`get_notifications` needs a separate token permission** — an *account*
  permission, not a repository one. Found via a live 403, now surfaced as a
  specific error.
- **Composed Octokit plugin types aren't portable.** `@octokit/plugin-throttling`
  broke `.d.ts` emission (TS2883). Fixed by dropping `declaration: true` —
  this is a runnable server, not a library.
- **A separate test tsconfig was needed.** The main one excludes `test/`, so
  `tsc --noEmit` silently never type-checked the tests (vitest's esbuild strips
  types without checking them). `tsconfig.test.json` plus typechecking in
  `npm test` caught real unsafe-property-access bugs.

## License

MIT
