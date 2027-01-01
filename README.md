<img src="assets/logo.svg" alt="wiro" width="300">

# wiro-blood

An unofficial [Wiro](https://wiro.ai) SDK and command line, written in Blood. Run AI models, stream their answers, and call any endpoint that takes an API key.

## Install

You need [Blood](https://blood-lang.org). While this repository is private, you also need access to it and a signed-in `git` (`gh auth login` takes care of that).

Get the code and build the command:

```bash
git clone https://github.com/kiliczsh/wiro-blood.git
cd wiro-blood
blood build wiro_cli.main --release -o build/wiro
```

Then copy it into a folder on your `PATH`, such as `~/.local/bin`:

```bash
mkdir -p ~/.local/bin && cp build/wiro ~/.local/bin/wiro
```

`wiro` is a single file that runs without Blood or this folder. To use the SDK in your own program instead, see [Adding the SDK](docs/sdk.md#adding-the-sdk).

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

Version 0.1.0. Running, streaming and following text models, chat, and sending files have been used against the live API. Audio is tested only against made-up answers: see [what has been tried live](docs/development.md#what-has-been-tried-live).

## License

[MIT](LICENSE). The endpoint descriptions come from [Wiro-Docs](https://github.com/wiroai/Wiro-Docs), also [MIT](wiro_gen/spec/LICENSE). This project is not made by Wiro, and its logo is a play on theirs.
