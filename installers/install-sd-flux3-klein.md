# install-sd-flux3-klein

Turns a fresh node into one that draws and edits pictures with FLUX.3 Image Klein
through sd.cpp: 1024x1024 class, several reference pictures per request, masked
edits. Sized for a 12GB GPU.

## What it does

1. Asks for the account alias and unlocks the wallet
2. Asks for a rendezvous URL, saves it, and registers the node there
3. Pulls the station connector, starts it and marks it to autostart
4. Replaces the sd engine folder with the one from `isannai/engines` (`-force`)
5. Pulls the `sd/flux3-klein` profile and applies it
6. Downloads the three model files from Hugging Face, each checked against its sha256
7. Wakes WSL and dockerd, then creates and starts the sd container

## Requirements

`vram: 12G+`, checked before the download starts. Tested on an RTX 3060 12GB with
15GB of WSL memory.

The engine image must be `ghcr.io/isannai/sd:0.3.0` or later (the profile uses
`latest`). Older images cannot do masked edits.

## If the node blocks recipes

A recipe drives the node's own CLI, so every node has a **recipe policy** that
decides which commands a recipe may call. A new node allows them by default. A
node whose operator set `--default deny` blocks every command no rule allows -
and then this recipe stops at its first line, before anything is downloaded or
changed:

```
[1/19] ✗ recipe policy: `func read` is blocked — default deny
```

A recipe cannot lift this itself: the command that would change the policy is
blocked like every other line, and a recipe that could open its own gate would
make the gate pointless. **The operator has to allow it.**

Check first - nothing runs:

```
isann policy list --rule recipe
isann recipe exec install-sd-flux3-klein -dry-run
```

`(def) deny` in the list means default deny; `!! DENY` under a plan line marks a
statement that would be refused, with the reason.

Then open only what this recipe calls:

```
isann policy add --rule recipe --allow "func.read,auth.unlock,rv.*,mesh.*,engine.pull,profile.*,model.pull,docker.*"
```

or allow by default for the install and put it back afterwards:

```
isann policy add --rule recipe --default allow
isann recipe exec install-sd-flux3-klein
isann policy add --rule recipe --default deny
```

## Three files, not one

Klein is a bare diffusion transformer. It reads the prompt through a separate LLM
text encoder and draws through a separate VAE, so it takes three pulls, all under
`--arch flux`:

| File | From | Profile key | sd-server option |
|---|---|---|---|
| `flux3-image-klein-Q8_0.gguf` (6.2 GB) | [leejet/flux-3-image-klein-GGUF](https://huggingface.co/leejet/flux-3-image-klein-GGUF) | `MODEL` | `--diffusion-model` |
| `Qwen3VL-4B-Instruct-Q8_0.gguf` (4.3 GB) | [Qwen/Qwen3-VL-4B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct-GGUF) | `LLM` | `--llm` |
| `flux2-vae.safetensors` (336 MB) | [unsloth/FLUX.2-VAE](https://huggingface.co/unsloth/FLUX.2-VAE) | `VAE_FILE` | `--vae` |

`MODEL_TYPE=diffusion` in the profile is what makes `run.sh` pass `MODEL` as
`--diffusion-model` instead of `--model`.

The VAE comes from unsloth's public copy because Black Forest Labs' own repository
asks for a login. Pictures drawn with it match the ones drawn with BFL's
`ae.safetensors` (same seed: identical generation, masked edit within 0.7/255).

## Using it

```
isann infer run --engine sd --prompt "a red apple on a table" --size 1024x1024 -wait --out apple.png
isann infer run --engine sd --images bg.png,person.png --prompt "Place the person from the second image into the room from the first image" -wait --out run.png
isann infer run --engine sd --image bg.png --image person.png --mask mask.png --strength 0.8 --prompt "Put the person from the second image in the white area of the first image" -wait --out edit.png
```

- Up to 8 pictures; the prompt names them by order ("first image", "second image").
- The mask goes with the first picture: white is redrawn, black is kept.
- `--strength` only changes anything together with `--mask`.
- The first request after the container starts is slow (the weights load then).

## Licences

FLUX.3 Image Klein follows the FLUX Kommunity License v1.0
(black-forest-labs/flux-3-image-klein). Qwen3-VL and the FLUX.2 VAE are Apache-2.0.
Check the klein licence before charging for pictures from this node.
