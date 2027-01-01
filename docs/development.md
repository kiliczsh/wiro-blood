# Development

```bash
blood check && blood test && blood lint
```

Tests use `http.Client.Stub`. They need no key and never call the network.

## Layout

| Folder | What |
|---|---|
| `wiro/` | The SDK. One file per topic, with its tests beside it |
| `wiro/api/` | Generated: a request for each endpoint |
| `wiro_cli/` | The command line. `command.blood` lists the commands and sends each to its function |
| `wiro_cli/commands/` | One file per command, with its arguments and its work |
| `wiro_cli/api/` | Generated: the commands under `wiro api` |
| `wiro_gen/` | The generator |
| `wiro_gen/spec/` | The endpoints, one JSON file per group |

What several commands share is in `input.blood` (reading arguments), `output.blood` (printing), `credentials.blood` (finding and saving keys) and `wav.blood`. Helpers for tests are in the `support_tests.blood` of each package.

## Adding a command

1. Put its arguments and its function in a file in `wiro_cli/commands/`.
2. Add it to `Command` and to `dispatch` in `wiro_cli/command.blood`, or to `dispatch_live` if it needs a WebSocket.
3. Describe it in [cli.md](cli.md).

## Adding an endpoint

Edit the group's file in `wiro_gen/spec/`, then generate the code:

```bash
blood run wiro_gen.main
```

An endpoint looks like this:

```json
{
  "path": "/Workflow/Clone",
  "effect": "write",
  "summary": "Copies a workflow from the public gallery into the key's workspace.",
  "files": [],
  "fields": [{ "name": "slug", "kind": "text", "required": true, "doc": "The full slug." }]
}
```

- `effect` is `read`, `write`, `spend`, `delete` or `control`. The last three make the command ask for `--yes`.
- `kind` is `text`, `texts`, `bool`, `int`, `float` or `json`.
- `files` names the form field that takes files.

Never edit the files in the two `api/` folders. To check that they are up to date without changing anything:

```bash
blood run wiro_gen.main -- --check
```

## How Wiro behaves

- Most refusals come with HTTP 200. `result` and `errors[].code` decide.
- The same field can be text on one endpoint and a number on another, so answers are read leniently (`wiro/json.blood`).
- `task_error` does not end a task. Only `task_postprocess_end` and `task_cancel` do, and `pexit` `"0"` means success.
- A realtime session that failed can still end with success. Its `ERROR:` line is the only sign.
- Each `task_output` of a text model holds the whole text so far.
- A form with a file for a `fileinput` must carry the empty `{id}Url` field too.

The source is [Wiro's documentation](https://wiro.ai/docs/introduction), also on [GitHub](https://github.com/wiroai/Wiro-Docs).

## What has been tried live

On 1 January 2027, with a signature project:

- **Worked:** `login`, `status`, `models`, `model`, `task`, `tasks`, `upload`, and with a text model `run`, `run --stream`, `run -f`, `chat` and `watch` of a running task. Single read calls worked for workflows, agents, Studio, the wallet, spend limits and gateway files.
- **Not tried:** `speak`, `transcribe`, `talk`, `cancel`, `kill`, the other gateway calls, and every `wiro api` call that changes something.

The streamed answer arrived in one piece, because the model finished within a moment. The HTTP client does pass on each piece as it comes: that was measured against a slow local server.

A run paid with coupon credit did not appear in the key's spend limit. Whether that is a delay, rounding or a rule is not documented, so do not rely on a limit alone.
