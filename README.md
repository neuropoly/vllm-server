# vllm-server

The NeuroPoly lab's self-hosted coding model on tassan: a [vLLM](https://github.com/vllm-project/vllm) server (GPU 1), a PDF proxy in front of it, and a web search service for the agents. Lab members use it from Claude Code or OpenCode through an SSH tunnel; the client side and the user guide live in [benchmark-local-llm](https://github.com/neuropoly/benchmark-local-llm/blob/main/lab_server/USER_GUIDE.md).

## Layout

This repo is cloned into `/opt/vllm/vllm-server`. Everything the scripts generate goes next to it, under `VLLM_ROOT` (`/opt/vllm`, set in `vllm.env`), never inside the checkout:

```
/opt/vllm/
  vllm-server/    this repo (vllm.env is the only file to edit)
  vllm.key        the lab API key, deployed separately (never in git)
  vllm-venv/      vLLM + its own CUDA compiler            (setup_vllm.sh)
  proxy-venv/     the PDF proxy                            (setup_vllm.sh)
  hf/             model weights, ~30 GB per model          (setup_vllm.sh, switch_model.sh)
  searxng/        SearXNG, its own git clone               (setup_search.sh)
  search/         SearXNG and MCP venvs, settings.yml      (setup_search.sh; settings.yml holds a generated secret_key)
  bin/            uv
  .cache/         FlashInfer kernels, vLLM and uv caches
  logs/           vllm.log, doc-proxy.log, searxng.log, search-mcp.log
  model.env       the model chosen with switch_model.sh, if any
```

To run a test copy elsewhere, set `VLLM_ROOT` (and the key with it) in the environment, see [the scripts behind the commands](#the-scripts-behind-the-commands).

## Ports

All bound to `127.0.0.1` on tassan; clients reach 8000 and 8002 through their SSH tunnel.

| port | what |
|---|---|
| 8000 (`PORT`) | the PDF proxy (`doc_proxy.py`), what clients talk to |
| 8010 (`VLLM_PORT`) | vLLM itself, behind the proxy (on 8000 directly if `DOC_PROXY=0`) |
| 8002 (`SEARCH_MCP_PORT`) | the web search MCP server (`search_mcp.py`) |
| 8888 (`SEARXNG_PORT`) | SearXNG, only the MCP server queries it |

## Commands

On tassan the scripts run as the `vllm` service user, through two wrappers installed by the deployment (they run `sudo -u vllm` for you):

- **`vllm-server`**, for every lab member: start, stop, status, logs, model switch.
- **`vllm-admin`**, for admins (NeuroPoly admins and the `vllm_server_admin` group): checks and setup.

### Day to day (`vllm-server`)

```bash
vllm-server status                 # up or down, GPU memory, requests running/waiting, proxy, search
vllm-server start                  # start vLLM + the PDF proxy + the web search; returns once it answers
vllm-server stop                   # stop vLLM + the PDF proxy, free GPU 1; refuses while requests are running
vllm-server stop --force           # stop anyway
vllm-server search start|stop      # the web search alone (start starts it too, stop leaves it running)
vllm-server model                  # list the models (models.conf): which is set, running, downloaded
vllm-server model <name>           # download if needed, restart vLLM on it (--force if requests are running)
vllm-server model <name> --no-start   # only record the choice
vllm-server model default          # back to the model in vllm.env
vllm-server logs vllm              # follow a log: vllm, doc-proxy, searxng, search-mcp
vllm-server attach                 # watch the server, read-only (Ctrl+B then D to leave)
```

The logs are also readable directly: `tail -f /opt/vllm/logs/vllm.log`. Each server runs in its own tmux session of the `vllm` user (`vllm`, `doc-proxy`, `searxng`, `search-mcp`), inside `set_slot`, so it doesn't depend on who started it. Nothing restarts it after a reboot.

### Admin (`vllm-admin`)

```bash
vllm-admin preflight                       # read-only check: tools, set_slot, card free, disk, network, key
vllm-admin setup vllm                      # uv, vLLM (pinned in vllm.env), PDF proxy venv, model weights
vllm-admin setup search                    # SearXNG + the search MCP server
vllm-admin check-pdf "question" < paper.pdf   # the PDF proxy end to end
```

### First deployment

Needs: `tmux`, `git`, `curl`, `python3`, `nvidia-smi`, `set_slot` (lab rule: the servers run inside `set_slot 1`), outbound internet (PyPI, Hugging Face, GitHub, and the search engines), and the key at `/opt/vllm/vllm.key`. Then `vllm-admin preflight`, `vllm-admin setup vllm`, `vllm-admin setup search`, `vllm-server start`. The first start compiles GPU kernels (15+ min), later ones take about a minute. The setup steps are safe to run again (they update and keep what is there) and never create the key.

### The scripts behind the commands

| command | script |
|---|---|
| `vllm-server status` / `start` / `stop` | `status.sh` / `serve_vllm.sh` / `stop_vllm.sh` |
| `vllm-server search start` / `stop` | `serve_search.sh` / `stop_search.sh` |
| `vllm-server model ...` | `switch_model.sh ...` |
| `vllm-admin preflight` / `setup vllm` / `setup search` | `preflight.sh` / `setup_vllm.sh` / `setup_search.sh` |
| `vllm-admin check-pdf` | `check_pdf.py` |

Outside the deployment (a test copy, say), run the scripts directly with `VLLM_ROOT` set: `VLLM_ROOT=~/vllm-test GPU=0 bash serve_vllm.sh`.

## Settings

All in `vllm.env`: the card (`GPU=1`), ports, context length, GPU memory share, the pinned vLLM version, and the default model. Models to switch between are listed in `models.conf`.
