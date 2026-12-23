# acasa plugins

The signed list of acasa plugins, and the release helpers that they share.

> **Not started.** This repository holds no code yet, only its rules and checks. It is filled together with the plugin SDK, when plugin authors outside the project depend on that.

## What is planned

- A signed list of plugins that acasa can install
- Shared helpers for building and releasing a plugin

Each plugin gets a repository of its own. Installing a plugin that is not on the signed list will need the admin to confirm it again.

## Commands

Install [mise](https://mise.jdx.dev), then:

```bash
mise install
make check   # workflows, links and leaked secrets
```

## Contributing

Read the [contribution guide](https://github.com/acasaorg/.github/blob/main/CONTRIBUTING.md). All docs are in [docs/README.md](docs/README.md).

## Licence

[Apache-2.0](LICENSE)
