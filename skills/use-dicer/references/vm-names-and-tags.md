# VM Names and Mutable Tags

Keep the generated hostname and the friendly name as separate concepts:

- **Hostname**: canonical API identity allocated from the host group, such as
  `sbox-4`.
- **Name**: optional CLI convenience stored as the well-known `name=<value>`
  tag, such as `name=papermaking`.
- **Tags**: metadata strings used for selection, ownership, workflows, and
  automation.

Use the friendly name as the primary reference for later CLI commands. Retain
the generated hostname separately for raw API/SDK calls and diagnostics; do
not discard the friendly reference after parsing launch JSON.

The friendly name is chosen input, not launch output. Store it in a variable
before calling `dicer vm add --name`, and independently capture the returned
`.hostname`. Do not expect a separate top-level name field in JSON: `--name`
is CLI sugar that adds the immutable `name=<value>` tag.

## Assign and use a friendly name

Prefer `--name` / `-n` over spelling the well-known tag manually:

```bash
dicer vm add sbox --name papermaking \
  --tag workflow=documentation --wait

dicer shell papermaking
dicer vm exec papermaking -- "uname -a"
dicer vm cp papermaking:~/guide.html .
dicer vm delete papermaking
```

Agent and workspace provisioners accept the same flag:

```bash
dicer opencode --name papermaking
dicer opencode papermaking
```

`dicer vm fork` also accepts `--name` for the newly allocated child.

Do not pass both `--name papermaking` and `--tag name=papermaking`; the CLI
rejects the duplicate forms before creating a VM.

Names must be unique lowercase DNS labels of at most 63 characters. They
cannot collide with another friendly name, an existing hostname, or DicerVM's
generated hostname namespace. A name is preserved with a persistent VM's
suspended and stopped records, and cannot be renamed with `vm tag`.

## Understand CLI resolution

VM-targeting CLI commands accept either the canonical hostname or the friendly
name. The CLI first sends the supplied identifier unchanged. Only after a 404
does it query for the exact `name=<identifier>` tag and retry with the returned
canonical hostname.

The CLI applies this consistently to background exec and the other VM
command families. Do not make canonical hostnames the default workflow.

Keep this direct-first behaviour when extending the CLI. Do not add server-side
alias middleware, an `/alias` or `/name` route, a `name` request field, or an
SDK-level name primitive.

## Inspect and mutate tags

```bash
dicer vm tag list papermaking
dicer vm tag add papermaking --tag owner=alex --tag purpose=docs
dicer vm tag remove papermaking --tag owner=alex
dicer vm tag replace papermaking --tag purpose=release
```

Tag updates are atomic. `replace` replaces all mutable tags but preserves the
immutable `name=` tag; calling it without `--tag` clears only mutable tags.
Attempts to change or remove an assigned `name=` through `vm tag` fail.

`dicer vm list` renders the friendly value in the `NAME` column and omits the
well-known name tag from the human `TAGS` column. Use `dicer vm tag list` or
`dicer vm list --json` to inspect the underlying tag array.

## Use the API or SDK

The API has tags, not a separate name resource. Put the well-known tag in the
ordinary launch tags:

```json
{"count":1,"tags":["name=papermaking","workflow=documentation"]}
```

Resolve a friendly name by filtering the collection, then use the returned
hostname for VM endpoints:

```text
GET /nodes?tag=name%3Dpapermaking
GET /vm/sbox-4
```

Require exactly one exact tag match. With the SlicerVM Go SDK
(`github.com/slicervm/sdk`, which works against DicerVM unchanged), use `ListVMs` with
`sdk.ListOptions{Tag: "name=papermaking"}`, then pass the returned `Hostname`
to VM methods. Use `UpdateVMTags`, `AddVMTags`, `RemoveVMTags`, or
`ReplaceVMTags` for mutable metadata. When replacing tags, omit the immutable
`name=` tag from the replacement; the server preserves it. Supplying even the
same `name=` value in a replacement is rejected as an attempted rename. With
the TypeScript SDK (`@slicervm/sdk`), use `VM.getTags()`,
`updateTags()`, `addTags()`, `removeTags()`, and `replaceTags()` on a handle
attached by canonical hostname.

DicerVM persists tag updates. It does not resolve friendly names in API
paths; that convenience belongs to the `dicer` CLI.
