# Gameplay

Built with [Ailoy](https://ailoy.co/), the open-source agent SDK that gives every agent its own VM.

How it works, with a recording: [Game player on ailoy.co](https://ailoy.co/use-cases/gameplay/).

An agent plays [OpenTTD](https://www.openttd.org), the open-source Transport Tycoon Deluxe. It runs a transport company, building stations, roads and airports and buying vehicles, while you watch over VNC.

## Running

Rust (from the repository root):

```sh
cargo run --example gameplay
```

Python:

```sh
cd gameplay/python
uv run main.py
```

Node:

```sh
cd gameplay/node
npm install
npm start
```
