# Changelog

## Unreleased

- Node and credential icons are declared as `{ light, dark }`, using the same logo for both themes,
  to satisfy n8n's `icon-prefer-themed-variants` lint rule. No changes to node behavior.

## 0.3.0

- The node now appears under **Tools** and **Model Context Protocol** in the n8n AI node panel
  (`codex.subcategories`), as required by the `valid-node-categories` rule of `@n8n/node-cli` 1.x.
- Removed the notice banners from the node and OAuth2 credential forms. The MCP server setup hint is
  now part of the **Workspace Name or ID** description; the sign-in hint is part of the **Use
  Dynamic Client Registration** description.
- Dependency updates: `@n8n/node-cli` 1.7.3 and lockfile bumps (`n8n-core` and `n8n-workflow` 3.x
  for dev and CI only; the peer dependencies are still `*`), `hono`, `vite`, `semver`, `axios`,
  `stream-json`, `qs`, `basic-ftp` and `release-it`. No changes to node behavior.

## 0.2.2

- Removed the unsupported `subcategories` field from the MCP node's codex
  (`HaystackEnterpriseMcp.node.json` and the inline codex). No changes to node behavior.

## 0.2.1

- The package now lives in its own repository,
  [deepset-ai/n8n-nodes-haystack-enterprise-mcp](https://github.com/deepset-ai/n8n-nodes-haystack-enterprise-mcp)
  (previously `packages/haystack-enterprise-mcp` in a monorepo). `repository.url` in `package.json`
  points to it. No changes to node behavior.
- The codex file (`HaystackEnterpriseMcp.node.json`) now uses the fully-qualified node identifier,
  `@deepset-ai/n8n-nodes-haystack-enterprise-mcp.haystackEnterpriseMcp`. No changes to node
  behavior.

## 0.2.0

- New optional **Organization ID** field on the OAuth2 credential. Only required if you belong to
  multiple organizations; it is sent as the `X-Organization-ID` header on every request made with
  the credential, including the MCP connection and the workspace list. API keys are bound to one
  organization and ignore it.
- Fixed the example workflow: its OpenAI Chat Model node now uses a current node version, so the AI
  Agent no longer fails with "model.includes is not a function".

## 0.1.1

- Documentation: simplified the README (supported n8n versions folded into Installation, clearer
  tool selection, direct link to the example workflow, Usage merged into Operations)

## 0.1.0

Initial release.

- Connects to a Haystack Enterprise Platform workspace's MCP server and exposes its enabled
  pipelines as tools for an n8n AI Agent
- **Tools to Include** option to expose all, selected, or all-except-selected pipeline tools
- **Execute step** support for testing a single pipeline call directly
- Self-hosted n8n only (refuses to run on n8n Cloud)
- **Authentication**: choose API Key or OAuth2 on the node. The OAuth2 credential registers your n8n
  instance with Haystack Enterprise automatically via Dynamic Client Registration (RFC 7591). OAuth2
  requires n8n 2.19.2 or later.
