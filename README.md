# Graphly for Antigravity

Create, read, and edit architecture diagrams, flowcharts, UML diagrams, planning boards, and clickable wireframe prototypes in [Graphly](https://graphly.click/) directly from Antigravity.

## What this plugin includes

- **Remote MCP server (`https://graphly.click/mcp`)**: Connects over Streamable HTTP with OAuth 2.1 (RFC 7591 Dynamic Client Registration). No API key or local bridge required.
- **`graphly` skill (`/graphly`)**: Guides the agent on when to use Graphly, how to route requests to Graphly's server-maintained prompts and diagram guides, and when to edit an existing board instead of creating a new one.

## Capabilities

- **Diagrams**: System architecture, flowcharts, sequence/class/state/ER UML diagrams, mind maps, Gantt timelines, Kanban boards, and journey maps.
- **Wireframes**: Multi-screen web and mobile clickable wireframe prototypes, including mirroring an existing repository's UI before coding a new feature.
- **Plan and build from boards**: Read an existing Graphly board link as a living spec, detect edits made in the Graphly editor between turns, and undo the latest MCP edit when needed.

## Authentication

A Graphly account is required. When the `graphly` MCP server first connects, Antigravity opens your browser to sign in to Graphly and approve access via OAuth 2.1. Board access follows the permissions of your signed-in Graphly account.

## Install from CLI

```bash
agy plugin install https://github.com/uycung/graphly-antigravity-plugin
```

## Example prompts

- "Draw an architecture diagram of this repository in Graphly"
- "Create a checkout flowchart with Cart, Payment, and Order confirmation in Graphly"
- "Wireframe a mobile login and onboarding flow in Graphly"
- "Build this feature from my Graphly board: https://graphly.click/..."

## Server tools and prompts

Tools (`create_diagram`, `create_wireframe`, `edit_diagram`, `edit_wireframe`, `get_diagram`, `list_diagrams`, `undo_last_edit`, `get_diagram_guide`) and workflow prompts (`diagram`, `wireframe`, `build_from_board`, `repo_architecture`, `repo_wireframe`) are served directly by `https://graphly.click/mcp` so improvements roll out without requiring a plugin update.

## Links

- Website: https://graphly.click/
- MCP documentation: https://graphly.click/docs/mcp/
- Privacy policy: https://graphly.click/privacy
- Terms of service: https://graphly.click/terms
- Support: https://graphly.click/contact

## License

MIT
