<img src="assets/logo.svg" alt="wiro" width="300">

# wiro-blood

An unofficial [Wiro](https://wiro.ai) SDK and command line, written in Blood. Run AI models, stream their answers, and call any endpoint that takes an API key.

## Install

On macOS 15 or newer, or Linux with glibc 2.34 or newer (such as Ubuntu 22.04 or Debian 12):

```bash
mkdir -p ~/.local/bin && curl -fsSL "https://github.com/kiliczsh/wiro-blood/releases/latest/download/wiro-$(uname -sm | sed 's/Darwin/macos/; s/Linux/linux/; s/x86_64/x64/; s/aarch64/arm64/; s/ /-/').tar.gz" | tar -xz -C ~/.local/bin
```

This puts one file, `wiro`, into `~/.local/bin`, which has to be on your `PATH`. Run it again to update. The files and their checksums are also on the [releases page](https://github.com/kiliczsh/wiro-blood/releases).

To use the SDK in your own Blood program, see [Adding the SDK](docs/sdk.md#adding-the-sdk).

<details>
<summary>Build it yourself</summary>

With [Blood](https://blood-lang.org) installed:

```bash
git clone https://github.com/kiliczsh/wiro-blood.git
cd wiro-blood
blood build wiro_cli.main --release -o build/wiro
cp build/wiro ~/.local/bin/wiro
```

</details>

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

Version 0.1.0. Text, image and realtime audio models, streaming, chat, and sending files have all been used against the live API: see [what has been tried live](docs/development.md#what-has-been-tried-live).

## License

[MIT](LICENSE). The endpoint descriptions come from [Wiro-Docs](https://github.com/wiroai/Wiro-Docs), also [MIT](wiro_gen/spec/LICENSE). This project is not made by Wiro, and its logo is a play on theirs.
