# Terraform Template (`.tftpl`) Syntax for Orca ADE

Syntax highlighting and bracket configuration for Terraform / OpenTofu template files (`.tftpl`, `.yaml.tftpl`, `.yml.tftpl`), tailored for Cloud-Init configurations and embedded Bash commands.

## Features

* **Terraform & OpenTofu Template Tags:** Highlights `${...}` / `${~...~}` interpolations, `%{...}` / `%{~...~}` control directives (`if`, `else`, `endif`, `for`, `in`, `endfor`), escaped `$$` / `%%` sequences, strings, numbers, booleans, and root references (`var`, `local`, `each`, `self`, `data`, `module`, `path`, `terraform`).
* **Cloud-Init YAML Structure:** Highlights `#cloud-config` headers, YAML comments, keys (`runcmd:`, `write_files:`, `packages:`, etc.), block scalars (`|`, `>`), and list items (`-`).
* **Embedded Shell / Bash Highlighting:** Highlights common Linux & cloud-init CLI commands (`echo`, `chmod`, `chown`, `ls`, `sed`, `awk`, `systemctl`, `service`, `netplan`, `apt`, `curl`, `ssh`, etc.), flags (`-l`, `--flag`), file paths, and shell operators (`>>`, `|`, `&&`) inside `runcmd` entries.
* **Zero Code Execution (`data` profile):** Purely declarative TextMate grammar and language configuration—requires no runtime permissions.

## Supported Extensions

* `.tftpl` (including compound names such as `.yaml.tftpl`, `.yml.tftpl`, `.sh.tftpl`, `.json.tftpl`)

## Example

```yaml
#cloud-config
runcmd:
  - |
    echo "Installing CA certificate"
    echo "\${cf_ca_pub}" >> /etc/ssh/ca.pub
    chmod 644 /etc/ssh/ca.pub
    netplan apply
  - systemctl restart ssh
```

## Installation

### From Catalog

```bash
orca plugin catalog add https://github.com/<owner>/orca-plugins.git
orca plugin install <owner>.tftpl-syntax
```

### From Local Folder

1. Clone this repository.
2. Open Orca ADE **Settings → Plugins → Add plugin → From a folder…**
3. Select the `plugins/tftpl-syntax` directory.

## Customization

* **Adding more CLI commands:** Edit `shell-builtins` in `syntaxes/tftpl.tmLanguage.json` and append command names to the regex list.
* **Theme scope mapping:** Tokens use standard TextMate scopes (`comment.line.number-sign`, `entity.name.tag`, `keyword.control`, `keyword.operator`, `variable.parameter`, `string.quoted.double`, `constant.numeric`) for broad compatibility across Orca themes.

## License

MIT — see [LICENSE](./LICENSE).
