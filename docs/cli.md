# Command line

The examples assume that `wiro` is [installed](../README.md#install). `wiro --help` and `wiro COMMAND --help` list every option.

## Keys

```bash
wiro login
```

`login` asks for the key and the secret without showing them, checks them with a free call, and saves them. Leave the secret empty for an API Key Only project.

- The file is `~/.config/wiro/credentials.json`, or under `XDG_CONFIG_HOME`. Only your user can read it, but it is not encrypted.
- `wiro logout` deletes the file. It does not revoke the key at Wiro.
- `wiro status` (or `whoami`) shows the key in use, its access, the balance and the spend limits.
- `WIRO_API_KEY` and `WIRO_API_SECRET` win over the saved key. The two are never mixed: a key from the environment is not signed with a saved secret.

What a key can do depends on its project's Key Access:

| Access | Enough for |
|---|---|
| None | `models`, `model`, `gateway models`, `gateway model`, and public `api` calls |
| Read | `status` (without limits), `task`, `tasks` |
| Run | `run`, `chat`, `watch`, `speak`, `transcribe`, `talk`, `upload`, `cancel`, `kill`, and running workflows |
| Full | Everything else in `wiro api` and `wiro gateway`. It can also change its own spend limit, so prefer Run |

## Models and tasks

```bash
wiro models "text to image" -n 5
wiro model google/nano-banana
wiro run google/nano-banana -p "Make the sky pink" -f inputImage=photo.jpg
wiro run owner/model -p "Hi" -i seed:=42 -i style=photo --no-wait
wiro task 534574 --wait
wiro tasks --running
wiro watch 534574
wiro cancel 534574
wiro kill 534574
wiro upload photo.jpg
```

- `-p TEXT` is the prompt. `-i KEY=TEXT` sends text, and `-i KEY:=JSON` a number, boolean or list. `wiro model` shows a model's inputs.
- `-f KEY=PATH` sends a local file for an input. `upload` instead prints a URL that several runs can use. Anyone who has that URL can open the file.
- `cancel` is for a queued task and `kill` for a running one.
- File URLs or the model's text go to standard output. Progress goes to standard error.

## Text models

```bash
wiro run alibaba/qwen-4-max -p "Why is the sky blue?" --stream
wiro chat alibaba/qwen-4-max "Why is the sky blue?" --system "Be brief."
```

`run --stream` works with any text model. `chat` uses the LLM gateway, whose models `wiro gateway models` lists. The gateway takes no signatures, so `chat` and `gateway` send a signature project's secret to `llm.wiro.ai`.

`wiro gateway` reaches the OpenAI and Anthropic compatible routes directly:

```bash
wiro gateway models qwen
wiro gateway response @request.json
wiro gateway message @request.json
```

## Audio

```bash
wiro speak openmoss/moss-tts-realtime "Hello there" -o hello.wav
wiro transcribe mistralai/voxtral-mini-4b-realtime-2602 speech.wav
wiro talk openai/gpt-realtime-2-1-mini question.wav -o reply.wav -i voice=marin -i "system_instructions=Be brief."
```

Audio files are 24 kHz mono 16-bit WAV. To convert one:

```bash
ffmpeg -i input.mp3 -ar 24000 -ac 1 -c:a pcm_s16le speech.wav
```

Models that run on Wiro's own machines, such as the `speak` one above, can take a few minutes to load. If a session breaks or passes `--timeout`, the command stops its task so that it does not go on costing money.

## Every other endpoint

`wiro api` has a command for each of 150 endpoints and prints its JSON answer:

```bash
wiro api --help
wiro api workflow run --help
wiro api workflow run --slug my-flow --input @input.json --yes
wiro api user-agent message send --useragentguid GUID --message "Hi" --yes
wiro api wallet transaction-list --limit 10
```

- Arguments that are JSON take `@FILE`, which keeps secrets out of the shell history.
- Project keys in answers are hidden.
- A few endpoints have no documented fields. Their `--help` says so.
- Endpoints that refuse every API key, such as changing teams or moving credit, are left out.

## What spends money

`run`, `chat`, `speak`, `transcribe`, `talk`, and `gateway chat`, `response` and `message` spend money and do not ask first.

Under `wiro api`, calls that spend money, delete data, or change limits, rules or permissions need `--yes`. So do the deletions under `wiro gateway`.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | Wiro refused the call, the connection failed, or the model failed |
| 2 | Wrong usage, or a local file could not be read or written |
| 3 | The wait timed out. The task goes on: use `wiro task`, do not run the model again |
