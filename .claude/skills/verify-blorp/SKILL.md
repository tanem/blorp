---
name: verify-blorp
description: Checks blorp by running its tests and driving the real program in a terminal against a local server with made-up mail. Use before opening a PR that touches src/, tests/, examples/, demo/ or dependencies, and to see what blorp shows on screen.
---

# Verify blorp

Run the three commands under Checks in `CONTRIBUTING.md`. A pass means the assertions held, not that the screen looks right, so for a change a user can see, also run blorp and look.

Never use a real account or the keychain: no `-- --ignored` tests, no `cargo run`, no release build, and never blorp without `BLORP_SESSION_URL` and `BLORP_TOKEN_STORE`, which keep it local and which a release build ignores.

## Run it

This needs tmux 3.2 or later, so macOS or Linux. From the repo root, start the server, which holds the made-up account in `examples/demo_server.rs`:

```sh
cargo build --bin blorp --example demo_server
tmux -L verify-blorp -f /dev/null new-session -d -s server target/debug/examples/demo_server \; set -g status off \; set -g remain-on-exit on
sleep 2; tmux -L verify-blorp capture-pane -p -t server
```

Go on once that prints the session URL. A panic about `bind` means something else holds port 4848, and `duplicate session` means another checkout is running this: wait for it, and do not kill it. Then start blorp, send it keys, and print the screen:

```sh
tmux -L verify-blorp new-session -d -s blorp -x 80 -y 24 -e BLORP_SESSION_URL=http://127.0.0.1:4848/jmap/session -e BLORP_TOKEN_STORE="$PWD/target/verify/secret/token" -e XDG_STATE_HOME="$PWD/target/verify" -e BLORP_API_TOKEN=demo-token target/debug/blorp
sleep 2; tmux -L verify-blorp send-keys -t blorp 3 j
sleep 1; tmux -L verify-blorp capture-pane -p -t blorp
```

The statusline now ends `4/9`. Send the keys your change affects, and capture before and after. Look at the rows, the statusline, and the bottom line. `capture-pane -e` keeps the colours.

- Do not press `o`: it opens Fastmail in your browser. `tests/open.rs` covers it.
- **Setup**: change `-e BLORP_API_TOKEN=demo-token` to `-e BLORP_API_TOKEN=`, and blorp asks for a token. Send `demo-token Enter`.
- **Losing the connection**: `tmux -L verify-blorp kill-session -t server`, then send `u`. After about ten seconds the statusline says `DISCONNECTED`.

When done, `tmux -L verify-blorp kill-server; rm -rf target/verify` stops both and deletes the token and log. Changes to the mail last until then.

## Evidence for the PR

- **Any code or dependency**: the result of the three checks.
- **What blorp shows or how a key behaves**: also the captured screen before and after, as text, and the keys you sent. Review each changed file in `src/snapshots/`. For a new key, also follow Keys in `CONTRIBUTING.md`.
- **A bug fix**: also a test that fails without the fix, and the failure it gave.
- **Setup, requests or retries**: also a capture of setup or of losing the connection, as above.
- **The keyring or anything only Fastmail can show**: say the ignored tests have not been run, and leave them to a person.
- **Docs only**: nothing from here, except `cargo test --test readme` for the key table.
