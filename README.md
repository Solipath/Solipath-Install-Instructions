# Solipath Install Instructions

This repository contains the JSON files that tell solipath how to install programming languages and tools.

## Repository layout

- `<tool>/<version>/install_instructions.json` — instructions for a specific tool version.
- `<tool>/templates/<name>.json` — shared download, environment, and install-command configuration.

For example, `java/11/install_instructions.json` describes Java 11, while `java/templates/template2.json` contains configuration shared by Java versions.

## Components

- [Solipath](https://github.com/Solipath/Solipath) — the core Rust tool.
- Solipath Install Instructions — this repository.
- [Solipath Shell Scripts](https://github.com/Solipath/Solipath-Scripts) — bootstrap scripts used to install solipath.

## Usage

Prefix the command you want to run with the solipath script.

### Bash

```bash
./solipath gradle build
```

### Command Prompt

```bat
solipath gradle build
```

Solipath prepends each configured path to `PATH` for the wrapped command, so solipath-provided tools take precedence over existing `PATH` entries. The environment changes do not persist in your shell after solipath exits.

### `solipath.json` file

The `solipath.json` file in your project lists the dependencies to download and make available to the wrapped command:

```json
[
  {"name": "java", "version": "11"},
  {"name": "gradle", "version": "8.10"}
]
```

Optional `platform_filters` can restrict a dependency to specific operating systems and architectures.

### `install_instructions.json` file

Solipath automatically retrieves and caches these files. They can contain downloads, environment variables, templates, and install commands:

```json
{
  "downloads": [
    {
      "url": "https://golang.org/dl/go1.16.linux-amd64.tar.gz",
      "destination_directory": "1.16",
      "platform_filters": [{"os": "linux", "arch": "x86_64"}]
    },
    {
      "url": "https://golang.org/dl/go1.16.windows-amd64.zip",
      "destination_directory": "1.16",
      "platform_filters": [{"os": "windows", "arch": "x86_64"}]
    },
    {
      "url": "https://golang.org/dl/go1.16.darwin-amd64.tar.gz",
      "destination_directory": "1.16",
      "platform_filters": [{"os": "macos", "arch": "x86_64"}]
    }
  ],
  "environment_variables": [
    {"name": "PATH", "relative_path": "1.16/go/bin"}
  ]
}
```

Environment variables can use either `relative_path`, which is resolved relative to the dependency's downloads directory, or `value`, which sets a literal value. `PATH` entries are prepended to the existing path.

## Downloads

Installed dependencies are extracted under `~/solipath/<tool>/downloads/`. Cached `install_instructions.json` files and templates are also stored under `~/solipath`. Downloaded archives are initially written to a temporary directory before being extracted.

## Templates

A version can reference a shared template instead of repeating the full configuration:

```json
{
  "templates": [
    {
      "name": "template1",
      "variables": {"version": "8.10.2"}
    }
  ]
}
```

The template is loaded from `<tool>/templates/<name>.json`. `${key}` placeholders are replaced with values from `variables` before the JSON is parsed.

## Install commands

Some tools need additional setup after extraction. `install_commands` entries run from the dependency's downloads directory after downloads and environment setup. `when_to_run_rules` can make a command conditional; for example, `file_does_not_exist` runs the command only when the named file is absent.

## Platform filters

`platform_filters` can be added to dependencies, downloads, environment variables, templates, and install commands. An omitted or empty list matches every platform. If `arch` is omitted, the filter matches any architecture for the specified operating system.

The supported operating system names are `linux`, `windows`, and `macos`; common architecture names include `x86_64` and `aarch64`.

## Validating instructions

The `download_verifier` binary checks download URLs in the current directory. Run it from a checkout of this repository to validate the instructions and templates.
