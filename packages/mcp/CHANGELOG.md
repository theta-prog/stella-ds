# @stella-ds/mcp

## 0.2.3

### Patch Changes

- d01f480: Require Node.js 22.24.0+, 24.24.0+, or 26.15.1+ within the supported release lines for the December 2026 security fixes, including CVE-2026-143945 on Node.js 26.

## 0.2.2

### Patch Changes

- 2e8b588: Require patched Hono, Node adapter and WebSocket releases for the MCP server.

## 0.2.1

### Patch Changes

- Update compatible runtime dependencies and the MCP SDK to patched releases. Require a security-patched Node.js runtime for the MCP server. Rebuild the linked React and theme packages with the updated toolchain.

## 0.2.0

### Minor Changes

- 5259272: Add MCP usage guidelines, page composition patterns, npm publish support, and associated React updates

  - Add `guidelines` field to all components in MCP data for AI Do/Don't rules
  - Add `list_patterns` / `get_pattern` tools with 7 page composition patterns
  - Add `bin`, `files`, `keywords` for npm publishing as `@stella-ds/mcp`
  - Add guideline text matching to search tool
  - Update Heading default `family` from serif to sans
  - Adjust Dialog overlay styling
  - Update Switch shadow token
