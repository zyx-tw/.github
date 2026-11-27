# .github

Organization profile for `zyx-tw`.

- `profile/README.md` is the page at [github.com/zyx-tw](https://github.com/zyx-tw).
- Shared workflows, README templates and community health files stay in [zyx1121/.github](https://github.com/zyx1121/.github).

## Naming

One thing has one name. The repository, the subdomain, the image, the deploy directory and the MCP server all use it.

| Where | Example |
|-------|---------|
| Repository | `zyx-tw/trip` |
| Site | `trip.zyx.tw` |
| Image | `ghcr.io/zyx-tw/trip` |
| Deploy directory | `/opt/trip` |

- Names are lowercase English, one word when possible, with no `zyx-` prefix.
- A product other people use gets a brand name. A service only Loki uses gets a plain function name, such as `nas` or `auth`.
- A family of repositories uses a suffix: `<name>-mod`, `<name>-e2e`.
- A domain never goes in a name: `www`, not `www.zyx.tw`.
