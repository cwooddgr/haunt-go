# Deploying to the games Pi

> Author: Claude Code (CLAUDE.md audit) · Date: 2026-12-01 · Status: moved from CLAUDE.md; stamps inside are the originals

The Pi is a live service with real players. A new binary only affects sessions started afterwards.

1. `./build.sh pi` to build the static armv6 binary `bin/haunt-armv6`.
2. Copy and install it:

```
scp bin/haunt-armv6 games:/tmp/ && ssh games 'sudo install -o root -g root -m 755 /tmp/haunt-armv6 /var/dgl/usr/games/haunt'
```

`retro-play` runs it as `/usr/games/haunt <savedir> <cols>` (the front end in `cmd/haunt`); the server side is documented in `../rpi-games`.
