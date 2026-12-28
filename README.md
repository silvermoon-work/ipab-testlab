# IPAB Testlab

Standalone repository for the offline Docker network test laboratory, test case
bundles, and E2E smoke cases consuming published `@ipab/*` packages.

## Workspace Members

- [Testlab](packages/testlab/README.md) (`@ipab/testlab`): offline Docker
  network test laboratory and CLI (`ipab-testlab`).
- [Test Case Template](bundles/testcase-template/README.md)
  (`@ipab/testcase-template`): data-only Template Bundle for private Testlab
  case workspaces.
- [Test Case Viewer](bundles/testcase-viewer/README.md)
  (`@ipab/testcase-viewer`): read-only MCP App Bundle for inspecting Testlab
  case bundles.
- [Shell Smoke](test/shell-smoke/README.md) (`@ipab/test-shell-smoke`): baseline
  persistent-shell E2E test case. See [E2E Test Plan](test/TEST_PLAN.md).

## Experiments

The [MCP Apps capability probe](experiments/mcp-apps-probe/README.md) runs over
stdio or as a local HTTP browser simulator without Docker or npm dependencies.
See the [original findings](experiments/mcp-apps-probe/REPORT.md) for the
capability matrix and its sources.

## Development

```sh
pnpm install
pnpm check
```

### IPAB compatibility

The workspace catalog pins the published `rc` channel: CLI (including Daemon)
`0.1.0-rc.24`, Bundle and Bundle Builder `0.1.0-rc.14`, IPFS Store `0.1.0-rc.9`,
Open SDK `0.1.0-rc.6`, App SDK `0.1.0-rc.1`, Web App SDK `0.1.0-rc.2`, and MCP
Apps SDK `0.1.0-rc.3`.
