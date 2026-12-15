# 生物科研工作流

[English](README.md)

用 **`$bio-research-workflow`** 操作结构窗口，或根据已有科研文件衔接多款软件的分析步骤。[同一个 Skill](.agents/skills/bio-research-workflow/SKILL.md) 包含桌面操作说明和科研工作台的 JSON 调用协议。

| 使用方式 | 仓库提供的内容 | 运行条件 |
| --- | --- | --- |
| 在 Codex 中操作结构窗口 | [`bio_workflow` MCP 服务](server.py) 和 7 个结构工具 | 打开 PyMOL 窗口并启用 [Agentic PyMOL 插件](https://github.com/Arcadia-Science/agentic-pymol) |
| 接入多软件科研工作台 | [Agent 执行循环](.agents/skills/bio-research-workflow/scripts/agent_loop.py) 和模型提示词 | 宿主提供模型、可用软件列表、文件读取器和操作接口 |

工作台可以按已接入的接口在 PyMOL、VMD、Open Babel、OpenMM、GROMACS、NAMD、CHARMM 和 BLAST+ 之间切换。仓库不附带上述软件、模型权重、研究数据集或在线服务。

## 先验证多软件工作流

用 Python 3.10 或更新版本在仓库根目录运行下面的命令。测试只使用标准库，无需安装桌面软件或配置模型密钥。

```bash
python3 -m unittest discover -s tests -v
```

[执行循环测试](tests/test_agent_loop.py) 用预设的模型动作和示例数据演示了如何根据第一份回执决定下一步。例如，先读出日志中温度最高的步号，再按项目步长换算时间，最后到第二份数据里查该时间的密度。测试还检查追问、回读、重复失败和执行步数上限。

接入自己的工作台时，请保留[整个 Skill 目录](.agents/skills/bio-research-workflow)。从 `scripts/agent_loop.py` 调用 `system_prompt(menu)`，只传入当前可用的软件。调用 `run_turn` 时，由宿主提供模型推理函数 `decide`、校验软件并返回接口的 `dispatch` 和校验参数后执行的 `execute`。有对话归档时可传入 `recall`。工具选择和回执只在同一工作区内沿用。训练和评测可用 `protocol_sha256()` 核对宿主协议版本。

## 在 Linux 上连接结构窗口

从 GitHub 的 **Code** 菜单复制克隆地址，将仓库克隆到 `bio-research-workflow` 目录。在装有 Conda 的 Ubuntu 24.04 上，从仓库根目录执行以下命令。

```bash
sudo apt update
sudo apt install git python3-venv
conda create -y -n bio-workflow-desktop -c conda-forge python=3.11 pymol-open-source=3.1
bash install-linux.sh
conda run -n bio-workflow-desktop pymol
```

将安装程序最后输出的 `run /绝对路径/start_bridge.py` 命令粘贴到窗口命令栏。每次重新打开窗口都要重新运行这条命令。安装程序使用项目内的虚拟环境，并生成项目级 MCP 配置。

## 在 Windows 上连接结构窗口

先安装 Python 3.10 或更新版本和 Git。在仓库根目录的 PowerShell 中运行以下命令。

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe configure.py
```

如果已有 Agentic PyMOL 插件，在目标窗口选择 **Plugin → agentic-pymol plugin → Start Listening**。初次使用时，可在单独的目录取得匹配版本的插件。

```powershell
git clone https://github.com/Arcadia-Science/agentic-pymol.git
git -C agentic-pymol checkout --detach aa6a3b5bf5602d8327129740f0a2cd6e6463fed7
```

在窗口的 **Plugin Manager → Install New Plugin → Choose file** 中选择插件源码里的 `pymol_plugin/__init__.py`，再开启监听。插件和 MCP 服务使用同一用户的本地认证，默认端口为 `127.0.0.1:9877`。自定义端口时，将以下配置中的数值改为插件实际使用的端口。

```toml
[mcp_servers.bio_workflow.env]
PYMOL_MCP_PORT = "9878"
```

## 在 Codex 中试用

在 Codex 中信任并打开本仓库，新建聊天即可使用 `$bio-research-workflow` 和名为 `bio_workflow` 的 MCP 服务。服务端使用当前会话，无需另配模型密钥。`configure.py` 将当前解释器和 `server.py` 的绝对路径写到本机 `.codex/config.toml`。从旧版升级或移动仓库后，若已有不同配置，按脚本打印的内容替换原结构服务配置，保留其他设置，然后重开会话。

> 用 $bio-research-workflow 加载 examples/two_chains.pdb，命名为 demo。A 链只显示为海蓝色棒状，B 链只显示为橙色球状。聚焦 demo，测量两条链各自 1 号残基的 Cα 间距，给我看图。

示例有三个甘氨酸。A 链有 8 个原子，B 链有 4 个原子。两端的坐标分别为 (0, 0, 0) 和 (0, 5, 0)，所以第一个状态的距离应为 **5.00 Å**。

![结构窗口中的双链示例](examples/preview.png)

| MCP 工具 | 操作或回读 |
| --- | --- |
| `inspect_scene` | 列出对象、类型、命名选区和当前状态 |
| `inspect_selection` | 返回选区涉及的对象、链和原子数，允许空选区 |
| `load_structure` | 载入本地 PDB、CIF 或 mmCIF，核对实际原子数、链和状态数 |
| `style_selection` | 为选区着色或修改表示方式，返回命中数 |
| `focus_selection` | 聚焦非空选区，返回相机参数 |
| `measure_distance` | 测量指定状态下两个单原子的距离，单位为 Å |
| `preview_scene` | 渲染当前视角并通过 MCP 返回 PNG |

## 复测桌面工具

Linux 命令见[英文说明](README.md#connect-the-desktop-viewer-on-linux)。在 Windows 上，`--structure-python` 指向能导入 `pymol` 的解释器，`--plugin-root` 指向上游源码根目录。

```powershell
.\.venv\Scripts\python.exe tests/smoke.py --structure-python "C:\path\to\viewer\python.exe" --plugin-root "C:\path\to\agentic-pymol"
```

测试会启动独立的临时进程，使用独立端口和临时认证，结束时关闭该进程。默认采用无窗口模式。加 `--gui` 可复测桌面窗口，加 `--preview sample.png` 可将 MCP 回传的图像写入新文件。测试覆盖所有 7 个工具，并核对重复对象名、空选区、多原子测距、颜色依赖选区、PNG 回读、mmCIF 载入和双状态 PDB。双状态示例的同一对原子在第二个状态应相距 **9.00 Å**。
