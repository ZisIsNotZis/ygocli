# ygocli

**English | [中文](README.zh.md)**

**A prototype C++ text client for a prepared `0x1362` YGOPro room.** The executable is `ygomcp`: a headless network player exposing board state, choices and narration over MCP stdio. It does not host rooms or run solo duels. There is no bundled installer or public demo server.

You can build from a plain Linux/WSL clone and check stdio initialization, tool discovery and a fabricated card lookup without joining a room. One offline two-client game previously reached a natural win with this patch set and a separately prepared native host. That result is [recorded here](COMPLETION.md); a clean clone does not yet provide a verified end-to-end host setup.

## Build `ygomcp` on Linux or WSL

Prerequisites: a C compiler, C++17 compiler, Make, Git, curl, unzip and SHA-256 tools. The smoke check also uses Python 3 with `sqlite3`, `timeout`, `unshare` and `ip`/`ss`. Start from an ordinary clone; don't initialize the script submodule. The client build needs neither the YGOPro engine nor card assets.

```sh
git clone https://github.com/ZisIsNotZis/ygocli.git
cd ygocli
```

Run this in Bash from the checkout. It verifies the upstream nlohmann/json 3.12.0 header (MIT) and SQLite 3.50.4 amalgamation (public domain) before compiling. It does not install anything. Use a checkout path without whitespace for the Make flag overrides.

```bash
set -eu
dep="$PWD/build/client-deps"
mkdir -p "$dep/nlohmann"
curl --fail --silent --show-error --location --proto '=https' --max-time 60 \
  https://raw.githubusercontent.com/nlohmann/json/v3.12.0/single_include/nlohmann/json.hpp \
  -o "$dep/nlohmann/json.hpp"
curl --fail --silent --show-error --location --proto '=https' --max-time 60 \
  https://raw.githubusercontent.com/nlohmann/json/v3.12.0/LICENSE.MIT \
  -o "$dep/nlohmann/LICENSE.MIT"
curl --fail --silent --show-error --location --proto '=https' --max-time 60 \
  https://www.sqlite.org/2025/sqlite-amalgamation-3500400.zip \
  -o "$dep/sqlite.zip"
(cd "$dep"; sha256sum -c <<'SHA'
aaf127c04cb31c406e5b04a63f1ae89369fccde6d8fa7cdda1ed4f32dfc5de63  nlohmann/json.hpp
46a65cffd1ea955132d95a8dd921640714a8d6b537d2e4e482d31145ae95b603  nlohmann/LICENSE.MIT
1d3049dd0f830a025a53105fc79fd2ab9431aea99e137809d064d8ee8356b032  sqlite.zip
SHA
)
unzip -oq "$dep/sqlite.zip" -d "$dep"
sql="$dep/sqlite-amalgamation-3500400"
cc -O2 -c "$sql/sqlite3.c" -o "$dep/sqlite3.o"
make -B CXXFLAGS="-std=c++17 -Wall -Wextra -Werror -O2 -Isrc -isystem $dep -isystem $sql" \
  LDLIBS="$dep/sqlite3.o -ldl -lpthread -lm"
```

`./ygomcp --help` prints the actual usage (it exits with status 2). The client opens its card database, reads its deck and connects to TCP **before** it starts reading MCP requests. A refused connection is not a successful stdio check.

## First stdio check (no room)

Use a disposable network namespace that has only loopback, no external routes and no TCP namespace peers other than your test. For example, with Linux user/network namespaces and `ip` available, start `unshare --user --map-root-user --net bash` from the checkout, then run `ip link set lo up`. Check that `ip -br link` lists only `lo` and `ip route show table main`, `ip -6 route show table main`, and `ss -H -lntu` are empty. If you cannot isolate the check, stop here; do not substitute a public endpoint.

Run the following in that shell. The temporary loopback socket only accepts TCP and never sends any YGOPro response. There is no room, accepted join, simulated duel, or old fixture. The one-card deck is intentionally not a playable deck. The temporary files, subprocess and socket are cleaned up when the check finishes.

```bash
timeout 15s python3 - <<'PY'
import fcntl
import json
import select
import socket
import sqlite3
import struct
import subprocess
import tempfile
import termios
import time
from pathlib import Path

with tempfile.TemporaryDirectory() as tmp, socket.socket() as sink:
    db, deck = Path(tmp) / 'cards.cdb', Path(tmp) / 'smoke.ydk'
    with sqlite3.connect(db) as conn:
        conn.executescript('''
          CREATE TABLE datas(id INTEGER PRIMARY KEY, type, atk, def, level, race, attribute);
          CREATE TABLE texts(id INTEGER PRIMARY KEY, name, desc);
          INSERT INTO datas VALUES(12345678, 17, 1200, 800, 3, 1, 1);
          INSERT INTO texts VALUES(12345678, 'Smoke Monster', 'Invented for this check.');
        ''')
    conn.close()
    deck.write_text('#main\n12345678\n#extra\n!side\n')
    sink.bind(('127.0.0.1', 0))
    sink.listen(1)
    sink.settimeout(3)
    port = sink.getsockname()[1]
    with subprocess.Popen(['./ygomcp', '-d', str(deck), '-h', '127.0.0.1', '-p', str(port),
                           '-w', '', '-n', 'Smoke', '--carddb', str(db)], stdin=subprocess.PIPE,
                          stdout=subprocess.PIPE, text=True) as client:
        try:
            peer, _ = sink.accept()
            with peer:
                def request(method, params, ident=None):
                    msg = dict(jsonrpc='2.0', method=method, params=params)
                    if ident is not None:
                        msg['id'] = ident
                    client.stdin.write(json.dumps(msg) + '\n')
                    client.stdin.flush()
                    if ident is not None:
                        assert select.select([client.stdout], [], [], 3)[0], method
                        reply = json.loads(client.stdout.readline())
                        assert reply['id'] == ident, reply
                        return reply['result']

                init = request('initialize', {'protocolVersion': '2024-11-05', 'capabilities': {},
                                              'clientInfo': {'name': 'smoke', 'version': '1'}}, 1)
                assert init['serverInfo']['name'] == 'ygomcp' and init['protocolVersion'] == '2024-11-05'
                request('notifications/initialized', {})
                # This prototype polls stdin before reading each line. Wait for
                # the unanswered notification to leave the pipe before writing
                # the next line; otherwise std::cin may buffer that next line.
                deadline = time.monotonic() + 3
                while struct.unpack('i', fcntl.ioctl(client.stdin, termios.FIONREAD, b'\0' * 4))[0]:
                    assert time.monotonic() < deadline, 'initialized notification not read'
                    time.sleep(0.01)
                tools = sorted(tool['name'] for tool in request('tools/list', {}, 2)['tools'])
                assert tools == ['ygo_card', 'ygo_chat', 'ygo_chatlog', 'ygo_choose', 'ygo_log', 'ygo_state']
                card = request('tools/call', {'name': 'ygo_card', 'arguments': {'code': '12345678'}}, 3)
                text = card['content'][0]['text']
                assert '12345678 Smoke Monster | atk 1200 def 800 | lv 3' in text, card
                print('ygomcp MCP', init['protocolVersion'])
                print(', '.join(tools))
                print(text.splitlines()[0])
                client.stdin.close()
                assert client.wait(timeout=3) == 0
        finally:
            if client.poll() is None:
                client.kill()
PY
```

## Connect to a prepared room

Use a trusted, already created room on a compatible `0x1362` host you are authorized to use. Have the operator verify the listener and isolation; `-h 127.0.0.1` selects an endpoint but does not isolate the host. For this prototype, prefer a private single-game room. The operator must start it after both players have joined and readied. `-w` is the join password (`''` for no password). Use your own lawfully sourced data or fabricate matching card IDs and decks for both the server and clients; the smoke check's database and deck are not suitable. [Host source and data boundaries](COMPLETION.md#host-boundary) explain what is still missing for a clean end-to-end run.

```sh
./ygomcp -d ./player.ydk -h 127.0.0.1 -p "$ROOM_PORT" -w "$ROOM_PASSWORD" \
  -n Player --carddb ./local-cards.cdb
```

Launch that command from a stdio MCP client and keep stdin open. Configure it explicitly with the `ygomcp` binary and these arguments; the legacy `.mcp.json` and older `ygocli` commands elsewhere in the repository are not this quickstart. It sends the join on launch and attempts to upload the deck and Ready after the server accepts the join. After `initialize` and `notifications/initialized`, use `tools/list`. Send requests one at a time; this prototype may stall if several messages are written together (see the smoke check's pipe-drain step). Call `ygo_state` for the board and pending prompt, `ygo_choose` with an offered `id` or `indices`, and `ygo_log` to read the narration. `ygo_card`, `ygo_chat` and `ygo_chatlog` are also exposed. A successful tool call, clean exit or disconnect alone does not mean you won or even joined. For a real game check the reported outcome from both seats.

[License](LICENSE) · [Contributing](CONTRIBUTING.md) · [Issues](https://github.com/ZisIsNotZis/ygocli/issues)
