This is a Blood workspace (`workspace.blood` lists member packages): `wiro` is the SDK, `wiro_cli` the command line on top of it, `wiro_gen` the generator for both.
Run `blood guide` for syntax/laws, `blood guide std` for typed stdlib signatures, and `blood guide list` for all topics.
Run `blood check` and `blood test` after edits (both auto-sync disk), and `blood lint` at the end.
Files in `wiro/api` and `wiro_cli/api` are generated: edit `wiro_gen/spec/*.json` and run `blood run wiro_gen.main`.
Tests use `http.Client.Stub`; they never call the network. A real run costs money, so do not start one without asking.
`docs/development.md` has the layout, how to add commands and endpoints, and how the Wiro API behaves. Keep `docs/` in step with the code.
