# SDK

The package is `wiro`. This function runs a model and returns the URL of its first file:

```blood
fn draw(client: wiro.Client) -> str
    needs { http.Client, crypto.Crypto, std.sys.Clock } fails { wiro.Error } {
    let input = std.json.object()
    wiro.put_text(mut input, "prompt", "A koala in a red shirt")
    let model = wiro.ModelId.parse("google/nano-banana")?
    let run = client.run(model, std.json.ObjectBuilder.finish(move input))?
    let task = client.wait(wiro.TaskRef.Token { token: run.token }, wiro.WaitOptions {})?
    if task.succeeded() { task.outputs[0].url } else { task.error_text }
}
```

## Setting up

The SDK asks for its HTTP client, cryptography and clock, and the program provides them in `main`. [`wiro_cli/main.blood`](../wiro_cli/main.blood) shows how, and [`wiro_cli/package.blood`](../wiro_cli/package.blood) the dependencies.

| Client | For |
|---|---|
| `wiro.Client.signed(key, secret)` | A Signature Based project |
| `wiro.Client.new(key)` | An API Key Only project |
| `wiro.Client.anonymous()` | The public model catalog |

`with_code` sends a team's client or project code, and `with_base_url` changes the address.

## What there is

| File | Functions |
|---|---|
| [`model.blood`](../wiro/model.blood) | `models`, `model` |
| [`task.blood`](../wiro/task.blood) | `run`, `run_with_files`, `run_queued`, `wait`, `task`, `tasks`, `cancel`, `kill` |
| [`stream.blood`](../wiro/stream.blood) | `run_stream` |
| [`file.blood`](../wiro/file.blood) | `upload`, `upload_bytes`, `post_form` |
| [`account.blood`](../wiro/account.blood) | `key_info`, `balance` |
| [`gateway.blood`](../wiro/gateway.blood) | `chat_stream`, `chat_completion`, `response`, `message`, and the gateway's files |
| [`session.blood`](../wiro/session.blood) | `Session`, for live events and realtime audio |
| [`api/`](../wiro/api/) | A typed request for each of 150 endpoints |

The requests in `api/` return the JSON answer:

```blood
fn start_flow(client: wiro.Client) -> std.json.Value
    needs { http.Client, crypto.Crypto, std.sys.Clock } fails { wiro.Error } {
    wiro.api.WorkflowRun { slug: "my-flow" }.send(client)?
}
```

`Client.post` and `Client.post_form` reach anything else.

## Streaming

`run_stream` hands over everything a text model has written so far, each time there is more:

```blood
fn tell(client: wiro.Client, model: wiro.ModelId, input: std.json.Value) -> wiro.Task
    needs { http.Client, crypto.Crypto, std.sys.Clock, std.sys.Stdio } fails { wiro.Error } {
    client.run_stream(model, input, wiro.WaitOptions {}) { s => std.sys.Stdio.eprintln(s.answer) }?
}
```

Each snapshot replaces the one before it. `chat_stream` is different: it hands over only the new piece.

## Errors

Every call fails with `wiro.Error`:

| Error | Meaning |
|---|---|
| `Api` | Wiro refused the call. `code` is Wiro's own error code |
| `Transport` | The request did not complete, so its outcome is unknown |
| `Decode` | The answer was not what the API documents |
| `Invalid` | The call was refused locally, or found nothing |
| `WaitTimeout` | The wait ended first. The task goes on |

## Running a model only once

A run costs money, so the SDK never repeats one whose outcome is unknown.

- After `Transport` from `run`, the task may exist all the same. Look at `tasks` before running it again.
- After `WaitTimeout`, call `wait` again with the same task.
- `run_queued` retries only the concurrency limit (code 96), which Wiro refuses before a task exists.
- If the stream of `run_stream` breaks, it follows the same task.

`wait` returns failed and cancelled tasks too. Check `succeeded()`.

## Secrets

The client keeps its key and secret in `std.Redacted`. The secret only signs requests, except for calls to the LLM gateway: that host takes no signatures, so the secret is sent to it in a header.
