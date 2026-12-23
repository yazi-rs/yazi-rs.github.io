---
id: overview
sidebar_position: 0
sidebar_label: Configuration
description: Learn how to configure Yazi.
---

# Configuration

Yazi uses four TOML configuration files:

- [`yazi.toml`](/docs/configuration/yazi) - General configuration.
- [`keymap.toml`](/docs/configuration/keymap) - Keybindings configuration.
- [`theme.toml`](/docs/configuration/theme) - Color scheme configuration.
- [`vfs.toml`](./vfs.md) - Virtual filesystem providers.

You can find the default configuration files on the **_`shipped`_** tag, [https://github.com/sxyazi/yazi/tree/**_shipped_**/yazi-config/preset](https://github.com/sxyazi/yazi/tree/shipped/yazi-config/preset).

To override defaults, create the corresponding file in your configuration directory:

- `~/.config/yazi/` on Unix-like systems.
- `%AppData%\yazi\config\` on Windows.

For example, to show hidden files, create `yazi.toml` at:

- `~/.config/yazi/yazi.toml` on Unix-like systems.
- `%AppData%\yazi\config\yazi.toml` on Windows.

Then [copy the required part](https://github.com/sxyazi/yazi/blob/shipped/yazi-config/preset/yazi-default.toml) into it, here is `show_hidden`:

```toml
# yazi.toml
[mgr]
show_hidden = true
```

Yazi has already preset these default configurations in the release, so you don't need to copy the entire file unless you want to completely overwrite them.

## Configuration mixing {#mixing}

The options from your configuration file will be used to override the default. However, for key bindings, if you don't want to override the default directly:

```toml
# keymap.toml
[mgr]
keymap = [
	# ...
]
```

To add bindings without replacing the full default keymap, use `prepend_keymap` or `append_keymap`. See [keymap.toml](./keymap.md) for details:

```toml
# keymap.toml
[mgr]
prepend_keymap = [
	# ...
]
append_keymap = [
	# ...
]
```

Open, icon, fetcher, spotter, previewer, and preloader rules also support prepending and appending.

## Custom config directory {#custom-directory}

You can change the Yazi configuration directory by exporting the `YAZI_CONFIG_HOME` environment variable. For example:

```sh
YAZI_CONFIG_HOME=~/.config/yazi-alt yazi
```

will start Yazi with `~/.config/yazi-alt` as the configuration directory, and can have its own `yazi.toml`, `keymap.toml`, `init.lua`, etc. files within it.
