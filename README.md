# Orca ADE Plugins

A collection of custom plugins and syntax extensions for [Orca ADE](https://orca.dev).

## Available Plugins

| Plugin | ID | Description | Docs |
| :--- | :--- | :--- | :--- |
| **Terraform Template (TFTPL)** | `oemden.tftpl-syntax` | Syntax highlighting for `.tftpl` templates with Cloud-Init YAML, embedded Bash (`runcmd`), and Terraform `${...}` / `%{...}` expressions. | [README](./plugins/tftpl-syntax/README.md) |

## Repository Structure

```text
orca-plugins/
├── orca-catalog.json          # Orca v2 plugin catalog index
├── README.md                  # Repository overview
└── plugins/
    └── tftpl-syntax/          # Terraform .tftpl syntax plugin
        ├── orca-plugin.json
        ├── language-configuration.json
        ├── LICENSE
        ├── README.md
        └── syntaxes/
            └── tftpl.tmLanguage.json
```

## Installation

### Option 1: Install via Orca Catalog (Recommended)

Add this repository's catalog once to discover and update all plugins:

```bash
orca plugin catalog add https://github.com/oemden/orca-plugins.git
# Follow the prompt to approve the catalog fingerprint:
# orca plugin catalog add https://github.com/oemden/orca-plugins.git --approve <fingerprint>

orca plugin install oemden.tftpl-syntax
```

To update installed plugins later:

```bash
orca plugin update --all
```

### Option 2: Install a Single Plugin Directly from Git

In Orca ADE, open **Settings → Plugins → Add plugin → From Git…** and paste the plugin subdirectory URL:

* **GitHub:** `https://github.com/oemden/orca-plugins/tree/main/plugins/tftpl-syntax`

## License

Each plugin includes its own `LICENSE` file inside its plugin directory.


oem [oem@oemden.com](mailto:oem@oemden.com)