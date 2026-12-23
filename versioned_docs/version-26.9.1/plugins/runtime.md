---
sidebar_position: 4
description: Learn how to use Yazi's Lua API.
---

# Runtime

## rt {#rt}

You can access Yazi's runtime through `rt` to obtain startup parameters, terminal properties, [user preferences](../configuration/yazi.md), etc.

### `args` {#rt.args}

Command-line arguments passed by the user when launching Yazi.

|      |                        |
| ---- | ---------------------- |
| Type | [`rt::Args`](#rt-args) |

### `term` {#rt.term}

User's terminal emulator properties.

|      |                        |
| ---- | ---------------------- |
| Type | [`rt::Term`](#rt-term) |

### `mgr` {#rt.mgr}

User preferences under [\[mgr\]](../configuration/yazi.md#mgr).

|      |         |
| ---- | ------- |
| Type | `table` |

### `plugin` {#rt.plugin}

User preferences under [\[plugin\]](../configuration/yazi.md#plugin).

|      |                            |
| ---- | -------------------------- |
| Type | [`rt::Plugin`](#rt-plugin) |

### `preview` {#rt.preview}

User preferences under [\[preview\]](../configuration/yazi.md#preview).

|      |         |
| ---- | ------- |
| Type | `table` |

### `tasks` {#rt.tasks}

User preferences under [\[tasks\]](../configuration/yazi.md#tasks).

|      |         |
| ---- | ------- |
| Type | `table` |

## th {#th}

You can access the user's theme and flavor configuration through `th`.

### `mgr` {#th.mgr}

See [\[mgr\]](../configuration/theme.md#mgr).

|      |         |
| ---- | ------- |
| Type | `table` |

### `tabs` {#th.tabs}

See [\[tabs\]](../configuration/theme.md#tabs).

|      |         |
| ---- | ------- |
| Type | `table` |

### `mode` {#th.mode}

See [\[mode\]](../configuration/theme.md#mode).

|      |         |
| ---- | ------- |
| Type | `table` |

### `status` {#th.status}

See [\[status\]](../configuration/theme.md#status).

|      |         |
| ---- | ------- |
| Type | `table` |

### `which` {#th.which}

See [\[which\]](../configuration/theme.md#which).

|      |         |
| ---- | ------- |
| Type | `table` |

### `confirm` {#th.confirm}

See [\[confirm\]](../configuration/theme.md#confirm).

|      |         |
| ---- | ------- |
| Type | `table` |

### `spot` {#th.spot}

See [\[spot\]](../configuration/theme.md#spot).

|      |         |
| ---- | ------- |
| Type | `table` |

### `notify` {#th.notify}

See [\[notify\]](../configuration/theme.md#notify).

|      |         |
| ---- | ------- |
| Type | `table` |

### `pick` {#th.pick}

See [\[pick\]](../configuration/theme.md#pick).

|      |         |
| ---- | ------- |
| Type | `table` |

### `input` {#th.input}

See [\[input\]](../configuration/theme.md#input).

|      |         |
| ---- | ------- |
| Type | `table` |

### `cmp` {#th.cmp}

See [\[cmp\]](../configuration/theme.md#cmp).

|      |         |
| ---- | ------- |
| Type | `table` |

### `tasks` {#th.tasks}

See [\[tasks\]](../configuration/theme.md#tasks).

|      |         |
| ---- | ------- |
| Type | `table` |

### `help` {#th.help}

See [\[help\]](../configuration/theme.md#help).

|      |         |
| ---- | ------- |
| Type | `table` |

## rt::Args {#rt-args}

### `entries` {#rt-args.entries}

TODO

### `cwd_file` {#rt-args.cwd_file}

TODO

### `chooser_file` {#rt-args.chooser_file}

TODO

## rt::Term {#rt-term}

User's terminal emulator properties.

### `light()` {#rt-term.light}

Returns whether the terminal is in light mode, or `nil` if the terminal doesn't report a color scheme.

|      |                   |
| ---- | ----------------- |
| Type | `fun(): boolean?` |

## rt::Plugin {#rt-plugin}

Access configured plugin rules through `rt.plugin.fetchers`, `rt.plugin.spotters`, `rt.plugin.preloaders`, and `rt.plugin.previewers`. See [plugin configuration](../configuration/yazi.md#plugin) for how to set them.
