# .github

Organization profile for `zyx-tw`.

- `profile/README.md` is the page at [github.com/zyx-tw](https://github.com/zyx-tw).
- The community health files here are the defaults for every `zyx-tw` repo without its own: [CONTRIBUTING.md](CONTRIBUTING.md), [SECURITY.md](SECURITY.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md), the issue forms in [.github/ISSUE_TEMPLATE/](.github/ISSUE_TEMPLATE/) and [PULL_REQUEST_TEMPLATE.md](PULL_REQUEST_TEMPLATE.md). They are copies of the [zyx1121/.github](https://github.com/zyx1121/.github) set. Change them there first.
- Shared workflows and the README template stay in [zyx1121/.github](https://github.com/zyx1121/.github).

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
