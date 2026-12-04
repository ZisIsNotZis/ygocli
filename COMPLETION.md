# ygocli prototype: source and local acceptance record

This is a stage record, **not a project completion or release**. It distinguishes the public client quickstart from a prior local duel with a separately prepared native host.

## Public client path

The [Linux/WSL README](README.md) pins the two client build inputs by version and SHA-256. Neither the engine, the script submodule, the legacy MCP configuration nor a pre-existing deck/card DB is used for the build and first stdio check. The check launches the normal `./ygomcp -d …` entry against an isolated no-response loopback socket. The useful result is `initialize` identifying `ygomcp`, `tools/list` returning six tools, and `ygo_card` returning the generated `12345678 Smoke Monster | atk 1200 def 800 | lv 3`. This does not show an accepted join, a ready seat, or a game.

The client executable built with C++ `-Werror` using GCC 15.3.0. The separate legacy protocol test target hit a `maybe-uninitialized` warning in the unchanged `tests/proto_test.cpp` under that compiler. With only that test warning made nonfatal, 30 of 30 protocol checks passed. A first smoke attempt also exposed a stdio buffering limitation when the notification and next request went in together; the documented pipe-drain step works around it without altering the client.

## Prior local duel: what actually happened

The unmodified public parent `9ae2adf9722a363f20c15a23e6320eedc2f9f4d5` started a duel, but erroneously encoded its first idle End Phase as the Battle Phase response. The native engine rejected it with `MSG_RETRY`; no winner was observed in that run.

A local candidate with the three source fixes in this update ran one bounded native single game to a natural result. The clients were actual `ygomcp` player processes controlled over stdio, not replayed or simulated. The host and both decks were separately prepared. Four 2,000-point hits reduced one duelist to zero; the terminal packet was `MSG_WIN` with winner seat 0 and reason 1, independently decoded on both client streams and the native observer stream. There was no surrender, timeout or disconnect standing in for the result.

| Client | Lobby → duel seat | Final public `ygo_state` | Public `ygo_log` |
| --- | --- | --- | --- |
| AmberCLI | 0 → 0 | `LP 8000:0` / `game over: you win` | `[game] you win (reason 1)` |
| SlateCLI | 1 → 1 | `LP 0:8000` / `game over: opponent wins` | `[game] opponent wins (reason 1)` |

The result arrived 34.234 s after the first client joined. The patch set (1) pairs offered phase choices with the correct response, (2) tracks the native duel seat for timer confirmations and (3) renders turn, LP and winner from that client’s duel seat. The successful game did not swap seats; a prior local run exposed the swapped-seat error and a focused test covered that branch. This is not acceptance of observer view, match/side-deck play, arbitrary card data or other hosts. No raw network data, executable, card art or copied fixture is distributed with this update.

## Host boundary

The prior game used [ygopromcp source `a05d4673145cf7d1d8cf9d70f47eb0d7ce6fe570`](https://github.com/ZisIsNotZis/ygopromcp/tree/a05d4673145cf7d1d8cf9d70f47eb0d7ce6fe570), core `ee5c2ec7d6acfb583bfb7e26e6ee667db46677fa`, and scripts `cfbb14cdbf7b2095db543f2620eb2e88b0fb9220`. The native operator created a single-game room, moved the host to observer, and started after both clients readied. The room existed only on an isolated machine-local listener. The CLI sends JOIN, not CREATE.

[The pinned host build inputs](https://github.com/ZisIsNotZis/ygopromcp/blob/6c2753ffbfb1fa25d2c8a11647e67c2dc956a856/COMPLETION.md#build-inputs) are a source and dependency reference, not proof the host can build or create a room on a clean OS. In particular, the host needs compatible platform graphics/system libraries and a validated private-room boundary that constrains the listener and disables discovery. No reviewed clean-checkout host provisioning plus room recipe is part of this client quickstart. A local loopback client argument or a display alone does not provide the boundary.

[The pinned synthetic data specification](https://github.com/ZisIsNotZis/ygopromcp/blob/6c2753ffbfb1fa25d2c8a11647e67c2dc956a856/COMPLETION.md#synthetic-runtime-data) describes how to write a matching SQLite database and two 40-card Normal Monster decks from scratch. Use the same synthetic IDs and card data on both clients and the host. Obtain any required host resources lawfully; no shipped card database, art, real card text or copied deck is needed for the client smoke check or for fabricating those data. Once a compatible isolated room is ready, use the [player entry](README.md#connect-to-a-prepared-room). Provisioning that room and replaying the duel from new public checkouts is still unverified.
