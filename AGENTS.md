# AGENTS.md

## Stable and nightly documentation

Maintain only two documentation sets: one for the latest stable release and one for the latest published nightly build. Remove entries for features, options, or APIs that are deprecated or unavailable in the version being documented. Document their replacements where supported, and don't keep old names or link anchors solely for backward compatibility.

Keep the stable docs (`versioned_docs/version-*/`) and nightly docs (`docs/`) identical wherever they describe the same behavior. Match the wording, examples, and formatting where applicable. Make shared edits in both versions in the same change.

Keep differences local to new or changed behavior in nightly or information specific to one version. A release copies the nightly docs to stable, so fixes to shared content made only in stable will be lost.

## Defaults

Don't document a default value or setting that wasn't documented before. If a documented default changes, update it in the docs for that version.

A documented default is a compatibility promise. Leaving other defaults unspecified lets us improve them without breaking what the docs promise.

## API contracts

Document supported behavior. Leave private or intentionally undocumented options, implementation details, and operation order unspecified unless they are part of the public contract.

## Lua API return values

If the docs specify only a return type, keep it that way. Correct the type if it's wrong, but don't add exact return values or mappings, such as what each number or enum value means. Those details become part of the API contract once documented.

If the docs already specify exact values, correct them when they're wrong. Examples can still use specific values without promising that the API always returns them.

Keep existing `unknown` types in Lua API docs, even when the current implementation returns something more specific. `unknown` leaves the type unspecified so the implementation can change without breaking the documented contract.

## API entries and examples

Use the actual function name and signature as the heading for each function. Give each function a short example when it helps readers call it. Make clear when examples illustrate a few uses rather than listing every use.
## Lists

Use a Markdown list when it makes related items easier to scan, such as API return values or parallel cases. Explain each item and when it applies. Keep short explanations in prose, and don't repeat information already clear from a nearby table.

## Wording

When adding or revising an entry, follow the wording, formatting, and style of nearby entries of the same kind.

Name the relevant command, option, or callback when a reference would otherwise be unclear. Attribute a restriction to what actually imposes it, such as the configuration language, rather than to Yazi.

Omit articles in descriptions when the wording still sounds natural and the meaning stays clear and unchanged. This often works in short labels and property descriptions. Keep articles where grammar or meaning calls for them, or when removing one would leave a one-word description. Use established terms consistently in related descriptions, even when the established term is a single word.

When it reads naturally and stays accurate, use the type name in an API or property description so the same phrase says what it represents or returns and what type it is. Link the type name to its reference when available, and keep signature and type tables where needed.

Write "filesystem" as one word in prose, documentation anchors, and links to those anchors.

Use the established project term for each action or concept. Don't use names of distinct actions or concepts interchangeably. When comparing them, use each one's own name.

Lead with what users can do or receive. Put the platform or condition first when it helps readers tell whether the advice applies. Keep explanations and examples that show why users might make different choices, especially in FAQs and platform notes. Keep the tone direct and reassuring. Avoid listing what a feature doesn't do unless it affects what users should expect or do. Mention risks that matter, and don't promise more than the software guarantees.

## Node.js

Pin Node.js by major version only.
