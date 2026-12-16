# CAD

Built with [Ailoy](https://ailoy.co/), the open-source agent SDK that gives every agent its own VM.

How it works, with a recording: [CAD designer on ailoy.co](https://ailoy.co/use-cases/cad/).

An agent designs 3D parts in [CadQuery](https://cadquery.readthedocs.io). It writes the script, renders the model from four sides, looks at the pictures and fixes the model until it matches the request. The output is STEP, STL and GLB files.

## Running

Rust (from the repository root):

```sh
cargo run --example cad
```

Python:

```sh
cd cad/python
uv run main.py
```

Node:

```sh
cd cad/node
npm install
npm start
```
