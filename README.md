# Goodneighbor MCP Server

MCP server for Goodneighbor with OAuth integration

> Built with [Agent Context Protocol](https://github.com/prmichaelsen/agent-context-protocol)

## Quick Start

```bash
# Development (with hot reload)
PLATFORM_SERVICE_TOKEN=xxx PLATFORM_URL=https://agentbase.me npm run dev

# Production
npm run build && npm start
```

## Architecture

Thin wrapper around `@prmichaelsen/goodneighbor-mcp` that adds:

- Platform JWT authentication via `@prmichaelsen/mcp-auth`
- SSE transport for multi-tenant Cloud Run deployment
- Rate limiting and CORS

```
goodneighbor-mcp-server (this project)
  └── @prmichaelsen/mcp-auth (auth + transport)
        └── @prmichaelsen/goodneighbor-mcp (core MCP tools)
              └── @prmichaelsen/goodneighbor-core (business logic)
```

## Deployment

Deployed to Google Cloud Run via Cloud Build:

```bash
# Triggered automatically on push, or manually:
gcloud builds submit --config=cloudbuild.yaml
```

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `PLATFORM_SERVICE_TOKEN` | Yes | JWT signing secret |
| `PLATFORM_URL` | Yes | Platform API base URL |
| `PORT` | No | Server port (default: 8080) |
| `CORS_ORIGIN` | No | Allowed CORS origin |
| `FIREBASE_PROJECT_ID` | Yes | Firebase project |
| `FIREBASE_ADMIN_SERVICE_ACCOUNT_KEY` | Yes | Firebase service account |
| `ALGOLIA_APPLICATION_ID` | Yes | Algolia app ID |
| `ALGOLIA_ADMIN_API_KEY` | Yes | Algolia admin key |
| `ALGOLIA_SEARCH_API_KEY` | Yes | Algolia search key |
| `ALGOLIA_INDEX_NAME` | Yes | Algolia index name |

## License

MIT

## Author

Patrick Michaelsen
