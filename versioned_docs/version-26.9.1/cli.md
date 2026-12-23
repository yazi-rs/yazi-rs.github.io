---
sidebar_position: 8
description: Command-line interface for Yazi
---

# CLI

`ya` is an essential part of Yazi. It helps with tasks such as managing plugins and flavors, running Yazi actions, and publishing or subscribing to DDS messages.

Most distributions install `ya` alongside `yazi`. If yours does not, [build it from source](./installation.md#source). Use the same version of both commands.

## Package Manager {#pm}

You can manage your plugins and flavors using the `ya pkg` subcommand. For example, to install the plugin from https://github.com/owner/my-plugin.yazi, run:

```sh
ya pkg add owner/my-plugin
```

`ya pkg` also supports installing a subdirectory from a monorepo as a package. For example, to install the package from https://github.com/yazi-rs/plugins/tree/main/git.yazi, run:

```sh
ya pkg add yazi-rs/plugins:git
```

`ya pkg add` clones the plugins from GitHub, copies them to your plugins directory, and records their versions in `package.toml`:

```toml
# ~/.config/yazi/package.toml
[[plugin.deps]]
use  = "owner/my-plugin"
rev  = "0573024"
hash = "d81b64a39432fcd6224cd75d296e7510"

[[plugin.deps]]
use  = "yazi-rs/plugins:git"
rev  = "9a1129c"
hash = "a8e15d3c21c02a5af41d46ed04778a02"
```

To delete a plugin:

```sh
ya pkg delete yazi-rs/plugins:git
```

To list all the plugins managed by `ya pkg`:

```sh
ya pkg list
```

To install all the plugins with locked versions from `package.toml` on a new system:

```sh
ya pkg install
```

To upgrade all the plugins to the latest version:

```sh
ya pkg upgrade
```

If you want to pin a plugin to a specific version so that it doesn't get upgraded when running `ya pkg upgrade`, add an `=` qualifier before the hash in `rev`:

```diff
[[plugin.deps]]
use = "owner/my-plugin"
- rev = "9a1129c"
+ rev = "=9a1129c"
```

`add` and `delete` accept multiple package names:

```sh
ya pkg add owner/my-plugin yazi-rs/plugins:git
ya pkg delete owner/my-plugin yazi-rs/plugins:git
```

## Data Distribution Service {#dds}

You can use `ya` as a user interface to interact with the data distribution service.

See the [DDS section](./dds.md) for more information.
