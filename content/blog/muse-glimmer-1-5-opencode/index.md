+++
title = "Run Muse Glimmer 1.5 in OpenCode with llmman"
description = "Meta’s new 30B open coding model, on your own machine, in two commands. No account, no API key, no config file."
date = 2026-12-31

[taxonomies]
tags = ["muse-glimmer", "opencode", "launch", "llama.cpp", "vllm", "benchmarks"]

[extra]
toc = true

[extra.hero]
commands = ["llmman pull muse-glimmer-1.5", "llmman launch opencode"]
note = "Then type `/models` in OpenCode and pick `muse-glimmer-1.5`. New here? [Install llmman first](#quickstart)."

[[extra.hero.facts]]
label = "Model"
value = "30B"
note = "text, images, tools"

[[extra.hero.facts]]
label = "Context window"
value = "262,144 tokens"
note = "llmman’s default"

[[extra.hero.facts]]
label = "Download"
value = "21.4 GB"
note = "Docker Hub, no login"

[[extra.hero.facts]]
label = "License"
value = "Apache 2.0"
note = "open weights"

[[extra.hero.facts]]
label = "Runs on"
value = "Your machine"
note = "Linux, macOS, Windows"

[extra.hero.video]
src = "https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-muse-glimmer-1-5-opencode/muse-glimmer-opencode.mp4"
poster = "https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-muse-glimmer-1-5-opencode/muse-glimmer-opencode.png"
label = "OpenCode picks muse-glimmer-1.5, writes a manatee game from one prompt, and a script plays it."
caption = "From the first command to the finished game. A script plays the game. Labels mark the sped-up parts."
captions = "captions.vtt"
width = 1920
height = 1080
+++

{% set bench = load_data(path="content/blog/muse-glimmer-1-5-opencode/benchmarks.json") %}

Muse Glimmer 1.5 is Meta's new open model for coding and agent work. llmman
downloads it, starts the right engine for your GPU and connects
[OpenCode](https://github.com/anomalyco/opencode) to it. Your code and your
prompts stay on your machine.

<!-- more -->

## Quickstart

{% <steps> %}
1. **Install llmman and OpenCode.** On Windows, use the
   [llmman installer for PowerShell](https://github.com/llmmanorg/llmman#readme).

   ```sh
   curl -fsSL https://llmmanorg.github.io/install.sh | sh
   curl -fsSL https://opencode.ai/v2/install | bash
   ```

2. **Pull the model.** It is a 21.4 GB download from
   [Docker Hub](https://hub.docker.com/r/ai/muse-glimmer-1.5).

   ```sh
   llmman pull muse-glimmer-1.5
   ```

3. **Launch OpenCode** in the directory you want to work in.

   ```sh
   llmman launch opencode
   ```

4. **Pick the model.** Type `/models` and press Enter, then type
   `muse-glimmer-1.5`. Choose `muse-glimmer-1.5:latest`. OpenCode then asks for a
   variant, which sets how much the model thinks. Press Enter to keep `Default`.
{% </steps> %}

{{ <opencode_picker
  query="muse-glimmer-1.5"
  rows={["muse-glimmer-1.5:latest"]}
  provider="llmman"
  caption="OpenCode’s model list. The row marked llmman is the model on your machine."
/> }}

The line under the prompt now says `Build · muse-glimmer-1.5:latest llmman`. You
are ready to type your first request.

Next time, `llmman launch opencode` starts on the model you used last.

## One prompt, one game

We started OpenCode in an empty directory and typed this:

{% <prompt> %}
Make a fun arcade game in one file, index.html (canvas, no libraries, fills the window). A friendly manatee swims through a sunlit lagoon that scrolls sideways. Arrow keys swim in all four directions. Eat sea grass and gold starfish for points, avoid jellyfish and drifting anchors, three hearts. Make it beautiful: light rays, layers of coral and kelp, bubbles, particle bursts, a big score. Space starts, R restarts.
{% </prompt> %}

The model worked for 13 minutes 37 seconds, at 35.7 tokens per second as OpenCode
reports it, with the draft model on. The benchmarks below are not comparable with
this number: they count short replies of up to 200 tokens together with the time to
read the prompt. The model wrote the game, then checked it in headless Chrome. It
fixed a prompt line shown twice in the menu, a manatee hidden behind the menu text, a
pale score display and bad arrow signs. Then it tested restart and game over.

This is the result, one HTML file of 35.7 KB that you open in a browser. Nobody
edited it:

{{ <shot
  src="https://github.com/llmmanorg/llmmanorg.github.io/releases/download/blog-muse-glimmer-1-5-opencode/game.jpg"
  width={1920}
  height={1080}
  alt="Manatee Lagoon: a grey manatee next to a gold starfish, with jellyfish, anchors and corals; score 200, three hearts."
  caption="Manatee Lagoon. Sea grass gives 10 points, a gold starfish 50. Jellyfish and anchors cost one of three hearts."
/> }}

## What you get

`muse-glimmer-1.5` is short for `docker.io/ai/muse-glimmer-1.5:latest`. It holds
three files from
[Unsloth's repository](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF):

| File | What it does | Size |
|------|--------------|-----:|
| Model, `UD-Q4_K_XL` | Writes the answers | 15.7 GB |
| Vision projector | Lets the model read images | 3.9 GB |
| Draft model | Guesses the next tokens | 1.9 GB |

llmman also downloads llama.cpp for your GPU the first time it runs.

We use an NVIDIA DGX Spark, which has 128 GB of memory shared by the CPU and the
GPU. With a context window of 262,144 tokens, the engine held about 39 GiB of GPU
memory while the model wrote the game. If the model does not fit in your memory,
llmman halves the context window and tries again.

### The draft model

A draft model is a small model that guesses the next few tokens. The big model
checks the guesses together, which can be quicker than writing them one by one.
The big model still decides every token. It comes with the download, and llmman
uses it without a setting.

{{ <bench graphs={[bench.draft_model]} /> }}

## Benchmarks

llmman against llama.cpp, Ollama and vLLM: 1, 4 and 8 coding sessions at once,
on one NVIDIA DGX Spark, every tool with a context window of 262,144 tokens.

**Result:** as installed, llmman writes more tokens per second than Ollama and
llama.cpp at 1, 4 and 8 sessions: 25.1, 62.5 and 63.6, against 23.4, 28.5 and 29.3
for Ollama and 9.5, 25.3 and 28.9 for llama.cpp with its defaults. With vLLM the
speed is the same: 11.9, 43.1 and 77.8 with llmman, 11.9, 43.0 and 77.5 without.

### Compared with llama.cpp

llmman runs llama.cpp, unmodified. The difference is what you get without asking:
llmman downloads the draft model with the model and turns it on. It also sets
`--swa-full`, so that requests with the same system prompt can share it.

{{ <bench graphs={[bench.graphs[1]]} scale={bench.graphs} /> }}

With the same flags on both sides and no draft model, llmman and llama.cpp have
the same output speed and the same median reply time; for the slowest replies at 4
and 8 sessions, the repeats vary too much to say.

### The same setup by hand

Both columns give you OpenCode on the same model, with its draft model, image
input and a window of 262,144 tokens. The programs are already installed. At the
end, pick the model with `/models`.

{% <compare> %}
{% <side title="With llmman" own={true}> %}
Download the three files, then start OpenCode.

```sh
llmman pull muse-glimmer-1.5
llmman launch opencode
```

llmman starts llama.cpp and tells OpenCode where to find it. It also sets a few
more flags, listed at the end of [Benchmarks](#benchmarks).
{% </side> %}
{% <side title="With llama.cpp"> %}
Download the three files and start the server. Leave it running.

```sh
llama-server \
  -hf unsloth/Muse-Glimmer-1.5-30B-GGUF:UD-Q4_K_XL \
  --spec-type draft-dflash \
  --ctx-size 262144
```

Tell OpenCode about it: save this as `opencode.jsonc` in your project.

```json
{
  "providers": {
    "llama.cpp": {
      "package": "@opencode/ai/providers/openai-compatible",
      "settings": { "baseURL": "http://127.0.0.1:9931/v1" },
      "models": {
        "muse-glimmer-1.5": {
          "limit": { "context": 262144, "output": 32000 }
        }
      }
    }
  }
}
```

Start OpenCode in a second terminal, in that directory.

```sh
opencode
```
{% </side> %}
{% </compare> %}

### Compared with Ollama and vLLM

{{ <bench graphs={[bench.graphs[0], bench.graphs[2]]} scale={bench.graphs} /> }}

At 4 and 8 sessions, Ollama writes a single running reply faster: 44.5 and 44.7
tokens per second, against 30.0 and 23.2 with llmman. It serves one request at a
time while the others wait; llmman works on up to four together, and all are done
sooner.

### How to read the graphs

- **Tokens per second** is the output of all sessions together. Longer bars are
  better, and the three graphs in this section use the same scale. The thin line
  on a bar runs from the lowest to the highest repeat.
- **200-token reply** is the time one session waits for a reply of that length.
  Lower is better.
- **Faster** and **slower** mean that the difference is larger than the noise
  between repeats. **Same speed** means that the repeats rule out a loss of more
  than 3% for llmman. The percentage is the average over pairs of runs, so it can
  differ a little from the ratio of the two bars.

The bars show each tool as installed: we set the context window and leave the
engine flags alone, so llmman and Ollama use the draft model that comes with their
download. vLLM is the exception: on this machine it also gets a smaller share of the
memory (60%), and by hand it needs three flags for tool calls that llmman adds
itself.

llmman has no inference engine of its own. It runs llama.cpp for GGUF models and
vLLM for safetensors models, both unmodified. So we also compare them with the
same flags on both sides. Those numbers are in the note under the llama.cpp and
vLLM graphs, and in the tables. In that comparison llmman runs without a draft
model. With vLLM, both sides run the same command as installed too, so one series
of runs counts for both.

{% <fold title="How we measure"> %}
- **Same work.** Each session has a long system prompt with tool definitions,
  then a growing history of tool results, like a coding agent. Every tool reads
  the same texts. A session is three requests, one after the other. At 1 session
  we run two of them in turn.
- **Same machine.** The tools take turns, with nothing else running.
- **Repeats.** Every number is the median of {% if bench.repeats %}at least {{ bench.repeats }}{% else %}several{% endif %} repeats, each
  with new texts, three per start of a tool. We fixed the rules before the first
  run: 6 starts of each tool, then 6 more at a time while a result is unclear, up
  to 24. Only llama.cpp with the same flags needed all 24. After changes to
  llmman or to the test, we started a comparison again; the numbers are from its
  last series.
- **Versions.** llama.cpp b13741, Ollama 0.40.26 and a vLLM nightly. The llama.cpp
  and Ollama comparisons ran with llmman v0.1.981 as installed. The same-flags
  numbers for llama.cpp and the draft model graph come from a development build
  whose changes are in that release, the vLLM comparison from an earlier one.
- **Runtime.** For the same-flags numbers for llama.cpp and the draft model graph,
  llmman ran llama.cpp as a downloaded program (`LLMMAN_RUNTIME=bin`).
- **Slots.** llama.cpp answers four requests at once unless told otherwise, also
  inside llmman. Ollama answers one. The other sessions wait for their turn, and
  that wait is part of the reply time.
- **Reply time.** Each request asks for up to 200 tokens. We tell vLLM to write all
  of them. llama.cpp and Ollama stop when the answer ends, which can be earlier.
  So we take the time to the first token and add 199 tokens at the speed of that
  reply.
- **TTFT** is the time to the first token. p50 is the median, p95 the slow end.
- **Decode** is the speed of one request after its first token.
- **Wall** is the time from the first request to the last token.
{% </fold> %}

{% <fold title="Run it yourself: llama.cpp"> %}
With llmman:

```sh
llmman pull muse-glimmer-1.5
export LLMMAN_CONTEXT_LENGTH=262144
# Only for the same-flags numbers and the draft model graph:
export LLMMAN_RUNTIME=bin
# Only for the same-flags numbers:
export LLMMAN_PROFILES=off LLMMAN_BUNDLED_DRAFT=off
llmman serve
```

With `bin`, llmman uses its own download of llama.cpp. We ran that same download by
hand.

The same by hand:

```sh
files=$(llmman resolve muse-glimmer-1.5)
llama-server \
  --model "$(jq -r .path <<<"$files")" \
  --mmproj "$(jq -r .mmproj <<<"$files")" \
  --ctx-size 262144 --no-context-shift --swa-full --threads 10
```

For the numbers as installed, leave out the last three flags. llama.cpp opens four
slots that share one cache, so any request can use all 262,144 tokens. llmman sets
`--threads` to half the CPU cores on a machine with more than eight. Ours has 20.
{% </fold> %}

{% <fold title="Run it yourself: vLLM"> %}
With llmman:

```sh
llmman pull muse-glimmer-1.5:30b-nvfp4
export LLMMAN_CONTEXT_LENGTH=262144
export LLMMAN_RUNTIME=docker
export LLMMAN_VLLM_IMAGE=vllm/vllm-openai:nightly-e48a6315fb225a65fdf0c48f84c0754207944c97
export LLMMAN_VLLM_ARGS="--gpu-memory-utilization 0.6"
# Only for the same-flags numbers:
export LLMMAN_PROFILES=off LLMMAN_BUNDLED_DRAFT=off
llmman serve
```

The same by hand:

```sh
dir=$(llmman resolve --dir muse-glimmer-1.5:30b-nvfp4 | jq -r .dir)
vllm serve "$dir" \
  --served-model-name muse-glimmer-1.5:30b-nvfp4 \
  --max-model-len 262144 --gpu-memory-utilization 0.6 \
  --enable-auto-tool-choice \
  --tool-call-parser muse --reasoning-parser muse
```

This is Meta's NVFP4 build, a 17.4 GB download. The last three flags let an agent
call tools, and llmman adds them by itself. Muse Glimmer 1.5 needs a vLLM release
newer than v0.36.0. We used the nightly image of 29 December 2026 for both sides.
By hand, we ran the command in it with `docker run --gpus all --ipc=host`.
{% </fold> %}

{% if bench.tuned_flags["llama.cpp"] or bench.tuned_flags["vLLM"] %}
Besides `--no-context-shift`, `--swa-full` and `--threads`, llmman adds these engine
flags for this model. You can copy them into your own command:

{% if bench.tuned_flags["llama.cpp"] %}- llama.cpp: `{{ bench.tuned_flags["llama.cpp"] }}`
{% endif %}{% if bench.tuned_flags["vLLM"] %}- vLLM: `{{ bench.tuned_flags["vLLM"] }}`
{% endif %}{% endif %}

## Thank you

The speed comes from the engines, and the model from the people who made it:

- [llama.cpp](https://github.com/ggml-org/llama.cpp),
  [ggml](https://github.com/ggml-org/ggml) and
  [vLLM](https://github.com/vllm-project/vllm), which
  [added](https://github.com/ggml-org/llama.cpp/pull/35153)
  [support](https://github.com/vllm-project/vllm/pull/75696) for this model within
  days. If this post is useful to you, please star them.
- Meta, for [Muse Glimmer 1.5](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B)
  and its [draft models](https://huggingface.co/meta-models/Muse-Glimmer-1.5-30B-assistant).
- [Unsloth](https://huggingface.co/unsloth/Muse-Glimmer-1.5-30B-GGUF), for the
  GGUF build.
- [OpenCode](https://github.com/anomalyco/opencode), for the agent.

Questions and bug reports are welcome at
[github.com/llmmanorg/llmman](https://github.com/llmmanorg/llmman).
