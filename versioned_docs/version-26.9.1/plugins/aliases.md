---
sidebar_position: 7
description: Learn how to use Yazi's Lua API.
---

# Aliases

## Origin {#origin}

Set of constants representing the origin of a position.

|       |                                                                                                                                          |
| ----- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| Alias | `"top-left"` \| `"top-center"` \| `"top-right"` \| `"bottom-left"` \| `"bottom-center"` \| `"bottom-right"` \| `"center"` \| `"hovered"` |

## Sendable {#sendable}

Value that can be sent across threads. See [Sendable value](./overview.md#sendable) for more details.

|       |                                                                                                                                   |
| ----- | --------------------------------------------------------------------------------------------------------------------------------- |
| Alias | `nil` \| `boolean` \| `number` \| `string` \| `Url` \| `Path` \| `Id` \| `{ [boolean\|number\|string\|Url\|Path\|Id]: Sendable }` |

## Renderable {#renderable}

Element that can be rendered.

|       |                                                                                                       |
| ----- | ----------------------------------------------------------------------------------------------------- |
| Alias | `Bar` \| `Border` \| `Clear` \| `Fill` \| `Gauge` \| `Input` \| `Line` \| `List` \| `Table` \| `Text` |

## AsPos {#as-pos}

Value that can be covariantly treated as a [`Pos`](./layout.md#pos).

|       |                                                                                |
| ----- | ------------------------------------------------------------------------------ |
| Alias | `Pos` \| `{ [1]: Origin, x: integer?, y: integer?, w: integer?, h: integer? }` |

## AsSpan {#as-span}

Value that can be covariantly treated as a [`Span`](./layout.md#span).

|       |                    |
| ----- | ------------------ |
| Alias | `string` \| `Span` |

## AsLine {#as-line}

Value that can be covariantly treated as a [`Line`](./layout.md#line).

|       |                                                          |
| ----- | -------------------------------------------------------- |
| Alias | `string` \| `Span` \| `Line` \| `(string\|Span\|Line)[]` |

## AsText {#as-text}

Value that can be covariantly treated as a [`Text`](./layout.md#text).

|       |                                                          |
| ----- | -------------------------------------------------------- |
| Alias | `string` \| `Span` \| `Line` \| `(string\|Span\|Line)[]` |

## AsColor {#as-color}

Set of constants representing colors.

|       |                                                                                                                                                                                                                                                                     |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Alias | `"black"` \| `"white"` \| `"red"` \| `"lightred"` \| `"green"` \| `"lightgreen"` \| `"yellow"` \| `"lightyellow"` \| `"blue"` \| `"lightblue"` \| `"magenta"` \| `"lightmagenta"` \| `"cyan"` \| `"lightcyan"` \| `"gray"` \| `"darkgray"` \| `"reset"` \| `string` |
