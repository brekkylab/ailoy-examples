# SAM3

Built with [Ailoy](https://ailoy.co/), the open-source agent SDK that gives every agent its own VM.

How it works, with a recording: [Video segmenter on ailoy.co](https://ailoy.co/use-cases/sam3/).

An agent segments images and videos with [SAM3](https://huggingface.co/facebook/sam3), run through ncnn on the guest's GPU (Vulkan). It can find objects from a text prompt, segment one object from points or a box, and track objects through a video.

## Requirements

- GPU
- Python (with uv)

## Running

Rust (from the repository root):

```sh
cargo run --example sam3
```

Python:

```sh
cd sam3/python
uv run main.py
```

Node:

```sh
cd sam3/node
npm install
npm start
```
