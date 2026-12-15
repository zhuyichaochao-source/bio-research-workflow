# Bio Research Workflow

[中文说明](README.zh-CN.md)

Use **`$bio-research-workflow`** to inspect a molecular structure or connect results across scientific tools. The [single skill](.agents/skills/bio-research-workflow/SKILL.md) contains the desktop instructions and the JSON protocol for a research workbench.

| Where you run it | What this repository provides | What you supply |
| --- | --- | --- |
| Codex with a desktop viewer | The [`bio_workflow` MCP server](server.py) with seven structure tools | A running PyMOL window with the [Agentic PyMOL bridge](https://github.com/Arcadia-Science/agentic-pymol) |
| A research workbench | The [agent loop](.agents/skills/bio-research-workflow/scripts/agent_loop.py) and its model instructions | A model, a list of available tools, and handlers that read files or run permitted operations |

The workbench can route between PyMOL, VMD, Open Babel, OpenMM, GROMACS, NAMD, CHARMM and BLAST+ when their interfaces are available. The skill does not install these programs or include model weights, research datasets or a hosted service.

## Check the workflow without installing a viewer

Run from the repository root with Python 3.10 or later.

```bash
python3 -m unittest discover -s tests -v
```

The [tests](tests/test_agent_loop.py) show how a host passes tool receipts into the next model decision. For example, a log reader returns a step number. The host provides the time per step, and the model uses the resulting time to query a second data source. The tests use scripted decisions and local sample values. No network access or model credentials are needed.

## Connect the desktop viewer on Linux

Clone this repository into a directory named `bio-research-workflow`. On Ubuntu 24.04 with Conda available, run these commands from the repository root.

```bash
sudo apt update
sudo apt install git python3-venv
conda create -y -n bio-workflow-desktop -c conda-forge python=3.11 pymol-open-source=3.1
bash install-linux.sh
conda run -n bio-workflow-desktop pymol
```

Paste the installer's `run /absolute/path/to/start_bridge.py` command into the viewer. Repeat it after reopening the window. The bridge listens on localhost port 9877. The installer creates a project-local virtual environment and MCP configuration. Open the repository as a trusted project in Codex and start a new chat. [Windows setup in Chinese](README.zh-CN.md#在-windows-上连接结构窗口)

> Use $bio-research-workflow to load examples/two_chains.pdb as demo. Color chain A blue, measure the distance between the two residue 1 Cα atoms in chains A and B, and show a preview.

The expected distance is **5.00 Å**. To exercise all seven tools against a separate, temporary viewer, run the following command.

```bash
.venv/bin/python tests/smoke.py --structure-python "$(conda run -n bio-workflow-desktop python -c 'import sys; print(sys.executable)')" --plugin-root .venv/agentic-pymol
```

## Connect a multi-tool host

Keep the entire [skill directory](.agents/skills/bio-research-workflow) together. Load `system_prompt(menu)` from `scripts/agent_loop.py` with a menu of available backends. Pass the conversation and an empty trace to `run_turn`. The host implements `decide` for model inference, `dispatch` for checking availability and returning an interface, and `execute` for validated tool calls. If the host supports archived conversations, supply `recall` for reading earlier turns.

Preserve the trace and the active backend only within the same workspace. The loop stops on an answer or a clarification, a repeated failed call, or the configured step limit. Use `protocol_sha256()` to compare the embedded protocol with a training or evaluation manifest.
