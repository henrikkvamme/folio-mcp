# folio-mcp

- Use `@modelcontextprotocol/sdk` 1.x directly. oRPC (no MCP support) and Vite+ were rejected.
- `src/stdio.ts` and `src/http.ts` share `createServer()`. The HTTP server is stateless, uses bearer
  auth and refuses to start without `MCP_AUTH_TOKEN`.
- Keep the code Node-compatible. Bun runs it in development.
- Checks: `bun run typecheck`, `bun run lint` and `bun run fmt`. `bun run mock` starts a mock of the
  Folio API.
- oxfmt strips `;` in inline object types in parameters. Use named interfaces.
- `create_payment` creates only a draft. The user approves it in the Folio app. The `/statement`
  endpoints answer 501 and are left out.
- Release: `bun run mcpb` builds the bundle for the GitHub release. The maintainer runs `npm publish`.
- The landing page is in `docs/`: Norwegian at `/`, English at `/en/`.
