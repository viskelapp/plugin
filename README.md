# Viskel plugin for Claude

Design on the [Viskel](https://app.viskel.com) canvas from Claude. The plugin connects Claude to the Viskel MCP server and adds skills for the common jobs: building and editing boards, working through review comments, organising sections for handoff, writing collections, and importing claude.ai Design canvases.

- The app: [veebisepad/viskel](https://github.com/veebisepad/viskel)
- This plugin: [viskelapp/plugin](https://github.com/viskelapp/plugin)

## Requirements

An existing account on https://app.viskel.com. Signing in through Claude never creates an account; ask a workspace owner for an invitation.

## Getting started

Add Viskel from the Claude plugin directory (claude.ai: Customize > Plugins; Claude Code: the plugin directory). Sign in to Viskel when the connector asks. On Team/Enterprise, an Owner must add it.

## Signing in and out

The plugin connects to `https://app.viskel.com/mcp` with OAuth: Claude registers itself, you sign in to Viskel in the browser and approve Claude. Nothing to copy. The sign-in renews itself for up to 30 days without use.

To sign out, disconnect the app at https://app.viskel.com/settings/connected-apps, or disconnect the Viskel connector in Claude.

## Skills

| Skill | Use it to |
| --- | --- |
| `design` | Create a design or change boards: plan, build, validate, snapshot, share the links. |
| `comments` | Work through review comments: fix, reply, resolve, ask for decisions. |
| `sections` | Group boards into sections, label them, link Jira issues and hand off to development. |
| `collections` | Write a collection of self-contained HTML artifact pages. |
| `import-claude-design` | Bring a claude.ai Design canvas into Viskel as a new design. |
| `design-language` | Fill a design system's tokens, identity guide and base stylesheet from a repo. |
| `components-from-code` | Port a repo's components into a design system as families, and its compositions as patterns, layouts and pages. |

Claude picks the right skill from what you ask.

## Privacy

The plugin is configuration only: it runs no code on your machine. Claude talks to the Viskel server at app.viskel.com over HTTPS, as you, with the permissions your account has. What Claude reads and writes there is stored in Viskel like any other change you make, with Claude named as the client in the history. The plugin collects nothing else. Disconnect at any time at https://app.viskel.com/settings/connected-apps.

## Updating

Update from the plugin directory.

## Troubleshooting

- **Tools missing or "unauthorized"**: sign in to the Viskel connector again.
- **Sign-in refused**: you need an existing Viskel account; OAuth does not create one.
- **"Too many requests" when connecting**: the server allows ten client registrations per hour from one address. Wait an hour and connect again.

## License

MIT, see [LICENSE](LICENSE).
