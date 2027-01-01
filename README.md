# wiro-blood

An unofficial [Wiro](https://wiro.ai) SDK and command line, written in Blood. Run AI models, stream their answers, and call any endpoint that takes an API key.

## Install

With Blood installed, build the command and link it into a folder on your `PATH`, such as `~/.local/bin`. Run this in the repository:

```bash
blood build wiro_cli.main --release -o build/wiro
ln -s "$PWD/build/wiro" ~/.local/bin/wiro
```

The result is one file that runs without Blood.

## Quick start

Look around, which needs no key:

```bash
wiro models "text to image" -n 5
wiro model google/nano-banana
```

To run models, create a project at <https://wiro.ai/panel/project/new> (Signature Based, Run Access) and save its key:

```bash
wiro login
wiro status
```

Running a model spends money:

```bash
wiro run google/nano-banana -p "A koala in a red shirt"
```

## Documentation

- [Command line](docs/cli.md): every command, keys, and exit codes
- [SDK](docs/sdk.md): using Wiro from a Blood program
- [Development](docs/development.md): layout, tests, and adding endpoints

## Status

Version 0.1.0. Signing in, reading the account, running a text model and waiting for it have been used against the live API. Streaming, chat, files and audio are tested only against made-up answers: see [what has been tried live](docs/development.md#what-has-been-tried-live).

## License

[MIT](LICENSE)
