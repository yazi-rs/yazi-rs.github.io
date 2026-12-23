---
sidebar_position: 9
description: Data Distribution Service
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

# DDS

DDS (Data Distribution Service) is designed to achieve communication and state synchronization between multiple Yazi instances, as well as state persistence. It is built on a client-server architecture but does not require running additional server processes.

It deeply integrates with a publish-subscribe model based on the Lua API.

## Concept {#concept}

- Local: the current instance, that is, the current Yazi process.
- Remote: instances other than the current instance.
- Static message: A message with a kind that starts with `@` will be persistently stored and automatically restored when a new instance starts. To un-persist, send `nil` to that kind.

## Usage {#usage}

The DDS has three usage:

- [Plugin API](/docs/plugins/utils#ps): Using Lua-based publish-subscribe model as the message carrier.
- [`ya pub` and `ya pub-to`](#ya-pub): Using [`ya` CLI tool](/docs/cli) as the message carrier.
- [`ya emit` and `ya emit-to`](#ya-emit): Using [`ya` CLI tool](/docs/cli) as the action carrier.
- [Real-time `stdout` reporting](#stdout-reporting): Using `stdout` as the carrier.

### `ya pub` and `ya pub-to` {#ya-pub}

If you're in a Yazi subshell where the `$YAZI_ID` environment variable is set, you can send a message to the current instance using `ya pub`.
It requires a `kind` argument, which is consistent with [`ps.pub()`](/docs/plugins/utils#ps.pub):

```sh
ya pub <kind> --str "string body"
ya pub <kind> --list "a" "b" "c"
ya pub <kind> --json '{"key":"json body"}'

# For example, request the current instance to extract `a.zip` and `b.7z`
ya pub extract --list "/root/a.zip" "/root/b.7z"
```

You can also send a message to a specified remote instance(s) using `ya pub-to`, with the required `receiver` and `kind` arguments, consistent with [`ps.pub_to()`](/docs/plugins/utils#ps.pub_to):

```sh
ya pub-to <receiver> <kind> --str "string body"
ya pub-to <receiver> <kind> --list "a" "b" "c"
ya pub-to <receiver> <kind> --json '{"key":"json body"}'

# If you're in a Yazi subshell,
# you can obtain the ID of the current instance through `$YAZI_ID`.
ya pub-to "$YAZI_ID" my-event --str "Hello world!"

# If you are not in a Yazi subshell, i.e., communicating with Yazi externally,
# you can start with `yazi --client-id <globally-unique-id>`, and pass that ID to `ya pub-to`.
MY_UNIQUE_ID="$(date +%s)$RANDOM"
yazi --client-id "$MY_UNIQUE_ID"
ya pub-to "$MY_UNIQUE_ID" my-event --str "Hello world!"
```

Both commands support three body formats:

- String: a straightforward format, suitable for most scenarios, without the need for additional tools for encoding
- List: An array of strings, it is useful for carrying a file list to the message
- JSON: for advanced needs, support for types and more complex data can be represented through the JSON format

### `ya emit` and `ya emit-to` {#ya-emit}

If you're in a Yazi subshell where the `$YAZI_ID` environment variable is set, you can use `ya emit` to send an action to the current instance for execution.

The action format is the same as what you'd write in the [`keymap.toml`](/docs/configuration/keymap):

```sh
ya emit <action> <args>
```

For example:

```sh
ya emit cd /tmp
ya emit reveal /tmp/foo
```

You can also send actions to a specific remote instance using `ya emit-to`:

```sh
ya emit-to <receiver> <action> <args>
```

For example:

```sh
ya emit-to "$YAZI_ID" cd /tmp
```

### `ya exec` {#ya-exec}

Unlike `ya emit`, `ya exec` waits for the action to finish and prints its return value.

For example, run this in a Yazi subshell to get the active tab's working directory:

```sh
ya exec lua cx.active.current.cwd
```

### Real-time `stdout` reporting {#stdout-reporting}

You can specify the `--local-events` and `--remote-events` options when starting Yazi:

```sh
# Local events
yazi --local-events=kind1,kind2
# Remote events
yazi --remote-events=kind1,kind2
# Both local and remote events
yazi --local-events=kind1,kind2 --remote-events=kind1,kind2
```

When an event of the specified kind is received, it will be output to `stdout`:

```sh
hover,0,200,{"tab":0,"url":"/root/Downloads"}
cd,0,100,{"tab":0,"url":"/root/Downloads"}
```

One payload per line, each payload contains the following fields separated by commas:

| Field    | Description                                                          |
| -------- | -------------------------------------------------------------------- |
| kind     | Message kind                                                         |
| receiver | Receiving remote instance ID; `0` broadcasts to all remote instances |
| sender   | Message sender                                                       |
| body     | Message body (JSON string)                                           |

This provides the ability to report Yazi's internal events in real-time, which is useful for external tool integration (such as Neovim), as they will be able to subscribe to the events triggered by the user behavior.

## Builtin kinds {#kinds}

### `cd` - change directory {#cd}

`sub()` callback body:

```lua
{
	tab = 0,
	url = Url("/root/Downloads")
}
```

`sub_remote()` callback body:

```lua
{
	tab = 0,
	url = Url("/root/Downloads")
}
```

`--local-events` stdout payload:

```sh
cd,1711957542289249,1711957542289249,{"tab":0,"url":"/root/Downloads"}
```

`--remote-events` stdout payload:

```sh
cd,0,100,{"tab":0,"url":"/root/Downloads"}
```

### `hover` - hover over a file {#hover}

`sub()` callback body:

```lua
{
	tab = 0
}
```

`sub_remote()` callback body:

```lua
{
	tab = 0,
	url = Url("/root/foo.txt")
}
```

`--local-events` stdout payload:

```sh
hover,1711957283332834,1711957283332834,{"tab":0,"url":"/root/foo.txt"}
```

`--remote-events` stdout payload:

```sh
hover,0,200,{"tab":0,"url":"/root/foo.txt"}
```

### `rename` - rename a file {#rename}

`sub()` / `sub_remote()` callback body:

```lua
{
  tab = 0,
  from = Url("/root/foo.txt"),
  to = Url("/root/bar.txt"),
}
```

`--local-events` stdout payload:

```sh
rename,1711957878076791,1711957878076791,{"tab":0,"from":"/root/foo.txt","to":"/root/bar.txt"}
```

`--remote-events` stdout payload:

```sh
rename,0,1711957878076791,{"tab":0,"from":"/root/foo.txt","to":"/root/bar.txt"}
```

### `bulk-rename` - bulk rename files {#bulk}

`sub()` / `sub_remote()` callback body:

```lua
-- The body is a table keyed by the old Url, with the new Url as its value.
for from, to in pairs(body) do
	ya.dbg(from, to)
end
```

`--local-events` stdout payload:

```sh
bulk-rename,1711957542289249,1711957542289249,{"changes":{"/path/from.txt":"/path/to.txt"}}
```

`--remote-events` stdout payload:

```sh
bulk-rename,0,1711957542289249,{"changes":{"/path/from.txt":"/path/to.txt"}}
```

### `@yank` - yank files {#@yank}

`sub()` callback body:

```lua
{}
```

`sub_remote()` callback body:

```lua
-- The `Iterator` implements `__pairs()`, so you can iterate over all files with `pairs()`
Iterator {
	cut = false,
	__len = function(self)
		-- Returns the number of files yanked
	end,
	__pairs = function(self)
		-- Returns the next File
	end
}
```

`--local-events` stdout payload:

```sh
@yank,1711960311454247,1711960311454247,{"cut":false,"urls":["/root/foo.txt","/root/bar.txt"]}
```

`--remote-events` stdout payload:

```sh
@yank,0,300,{"cut":false,"urls":["/root/foo.txt","/root/bar.txt"]}
```

### `move` - move files {#move}

`sub()` callback body:

```lua
{
	items = {
		{ from = Url("/root/foo.txt"), to = Url("/root/bar.txt") },
		-- ...
	}
}
```

`sub_remote()` callback body:

```lua
{
	items = {
		{ from = Url("/root/foo.txt"), to = Url("/root/bar.txt") },
		-- ...
	}
}
```

`--local-events` stdout payload:

```sh
move,1711957542289249,1711957542289249,{"items":[{"from":"/root/foo.txt","to":"/root/bar.txt"}]}
```

`--remote-events` stdout payload:

```sh
move,0,1711957542289249,{"items":[{"from":"/root/foo.txt","to":"/root/bar.txt"}]}
```

### `trash` - trash files {#trash}

`sub()` callback body:

```lua
{
	urls = {
		Url("/root/foo.txt"),
		-- ...
	}
}
```

`sub_remote()` callback body:

```lua
{
	urls = {
		Url("/root/foo.txt"),
		-- ...
	}
}
```

`--local-events` stdout payload:

```sh
trash,1711957542289249,1711957542289249,{"urls":["/root/foo.txt"]}
```

`--remote-events` stdout payload:

```sh
trash,0,1711957542289249,{"urls":["/root/foo.txt"]}
```

### `delete` - delete files {#delete}

`sub()` callback body:

```lua
{
	urls = {
		Url("/root/foo.txt"),
		-- ...
	}
}
```

`sub_remote()` callback body:

```lua
{
	urls = {
		Url("/root/foo.txt"),
		-- ...
	}
}
```

`--local-events` stdout payload:

```sh
delete,1711957542289249,1711957542289249,{"urls":["/root/foo.txt"]}
```

`--remote-events` stdout payload:

```sh
delete,0,1711957542289249,{"urls":["/root/foo.txt"]}
```

### `theme` - theme reloaded {#theme}

`sub()` / `sub_remote()` callback body:

```lua
nil
```

`--local-events` stdout payload:

```sh
theme,1711957542289249,1711957542289249,{}
```

`--remote-events` stdout payload:

```sh
theme,0,1711957542289249,{}
```

### `hi` - client handshake {#hi}

System reserves kind.

### `hey` - server handshake {#hey}

System reserves kind.

### `bye`

System reserves kind.

## Builtin plugins {#plugins}

### `dds.lua` {#dds.lua}

This plugin provides a `dds-emit` event kind, which is used for the implementation of the `ya emit` subcommand — `ya emit` is a shorthand for `ya pub`, and the emitted action will be converted into an equivalent `ya pub` event message.

With `ya emit`, you can implement many interesting features, such as synchronizing the CWD of the current Yazi instance when exiting from a subshell:

<Tabs>
  <TabItem value="Zsh" label="Zsh" default>

```sh
# Change Yazi's CWD to PWD on subshell exit
if [[ -n "$YAZI_ID" ]]; then
	function _yazi_cd() {
		ya emit cd "$PWD"
	}
	add-zsh-hook zshexit _yazi_cd
fi
```

  </TabItem>
  <TabItem value="fish" label="Fish">

```sh
# Change Yazi's CWD to PWD on subshell exit
if [ -n "$YAZI_ID" ]
	trap 'ya emit cd "$PWD"' EXIT
end
```

  </TabItem>
  <TabItem value="nushell" label="Nushell">

```sh
# Please raise a PR if you have a nushell version
```

  </TabItem>
</Tabs>

Source code: https://github.com/sxyazi/yazi/blob/main/yazi-plugin/preset/plugins/dds.lua

### `session.lua` {#session.lua}

The session plugin syncs state across Yazi instances.

- `sync_yanked`: Yank files in one instance and paste them in another.
- `sync_inputs`: Share input history across running instances.

Add the options you want to enable to your `init.lua`, then restart all Yazi instances, for example:

```lua
require("session"):setup {
	sync_yanked = true,
	sync_inputs = true,
}
```

Source code: https://github.com/sxyazi/yazi/blob/main/yazi-plugin/preset/plugins/session.lua

### `extract.lua` {#extract.lua}

This plugin provides an `extract` event kind for archive extraction, which accepts an array of file URL. You can bind it as [the opener](/docs/configuration/yazi#opener) for archives:

```toml
# ~/.config/yazi/yazi.toml
[opener]
extract = [
	{ run = "ya pub extract --list %s", desc = "Extract here" },
]
```

Source code: https://github.com/sxyazi/yazi/blob/main/yazi-plugin/preset/plugins/extract.lua
