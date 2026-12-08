<table width="100%">
  <tr>
    <td align="left" width="120">
      <img src="brand/marks/symbol-light.svg" alt="CapCut Pro Logo" width="100" />
    </td>
    <td align="right">
      <h1>CapCut Pro</h1>
      <h3 style="margin-top: -10px;">A free and open source video editor for web, desktop, and mobile.</h3>
    </td>
  </tr>
</table>

[CapCut Pro on GitHub](https://github.com/archivv-nptel/capcut-pro)

[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat)](LICENSE)

## Status

**CapCut Pro is in early development.** Planned features include the following.

- An Editor API
- First-class third party plugins (made possible by a plugin-first architecture)
- Desktop, mobile, and browser from one codebase (Rust core)
- MCP server (for AI agents)
- Headless mode (automation, batch rendering)
- A scripting tab directly in the editor

## Development

Clone this standalone repository:

```sh
git clone https://github.com/archivv-nptel/capcut-pro.git
cd capcut-pro
```

Install [proto](https://moonrepo.dev/proto) if you haven't already:

**Linux, macOS, WSL:**

```sh
bash <(curl -fsSL https://moonrepo.dev/install/proto.sh)
```

**Windows (PowerShell):**

```powershell
irm https://moonrepo.dev/install/proto.ps1 | iex
```

If shims fail to run, allow local scripts for your user:

```powershell
Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
```

From the repo root:

```sh
proto use    # installs the tools pinned in .prototools
```

```sh
moon run web:dev       # localhost:5173
moon run api:dev       # localhost:8787
moon run desktop:dev   # see apps/desktop/README.md
```

## Contributing

Contributions aren't open yet while the architecture is being designed. Follow development or ask a question in [GitHub Issues](https://github.com/archivv-nptel/capcut-pro/issues).

## License

[MIT](LICENSE)
