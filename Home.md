> ⚠️ **Note:** This doesn't work without Eden secrets yet. A localhost-ready version of Eve is expected in the future.

# Prerequisites

Install [Rye](https://github.com/astral-sh/rye) for Python & package management
Install [homebrew](/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)")
Install the following homebrew packages:

```
brew install libmagic
brew install ffmpeg
```

```
git clone https://github.com/edenartlab/eve.git
rye sync
```

Copy `.env.example` and fill in with appropriate secret values


# Quick Start

To get help with eve, run:

    eve help

Create with tools

    eve create flux_schnell --prompt "universe in a bottle" --aspect_ratio "16:9"`

Upload tool config to stage (to target prod, add `--db prod`:

    eve update txt2img img2vid vid2vid_sdxl

Test a tool on stage (using `test.json`)

    eve test flux_dev

Chat with Eve (not working yet)

    eve chat