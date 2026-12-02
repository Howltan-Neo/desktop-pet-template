# Desktop Pet Template

一套可以更换角色包的 **Windows 桌宠模板**。给 Agent 一张参考图，就能开始制作自己的角色。先试用时，可以用自带角色包看互动菜单和动作面板。动作、台词、点击区域与主题都随角色包切换。

<p align="center">
  <img src="docs/readme/overview.png" alt="Desktop Pet Template，右侧是采用匿名代称的两种 Windows 桌宠面板">
</p>

<p align="center">
  <a href="#agent-start"><img src="docs/readme/start.png" width="106" alt="从参考图制作桌宠"></a>
  <a href="#desktop-preview"><img src="docs/readme/preview.png" width="106" alt="查看匿名界面预览"></a>
  <a href="#manual"><img src="docs/readme/run.png" width="106" alt="在 Windows 运行样例"></a>
</p>

[角色包规范](docs/character-pack.md) · [构建便携版](#build) · [代码许可](#validation)

<a id="desktop-preview"></a>

<a id="界面预览"></a>

## 📸 界面预览

| 示例 A · 互动菜单 | 示例 B · 动作面板 |
| --- | --- |
| <img src="docs/previews/sample-a-menu.png" width="310" alt="示例 A 的蓝灰互动菜单，包含常用动作、角色切换、置顶和缩放"> | <img src="docs/previews/sample-b-actions.png" width="310" alt="示例 B 的暖色动作面板，按页展示待机、招手、触摸和跑动"> |

*预览由项目的面板渲染器生成，示例采用匿名显示名。*

<a id="agent-start"></a>

<a id="从参考图制作"></a>

## 🎨 从参考图制作

需要一张能看清人物五官、服装或主要轮廓的参考图。给具备文件读写、命令执行、生图和看图能力的 Agent 发下面这段话：

```text
请使用 https://github.com/Howltan-Neo/desktop-pet-template
为我制作一个可独立运行的 Windows 桌宠。
先读仓库的 AGENTS.md、README.md 和 docs/agent-prompt.md。
如果我还没给参考图，请引导我上传一张图或提供本机路径。
根据参考图提出角色包方案，先让我确认基准预览，再制作动作帧、台词、
交互热区和主题。逐项验证后交付角色包、完整便携版和实际验收记录。
如我需要安装器，请在具备构建工具和授权时生成。
```

可在 GitHub 选择 **Use this template** 创建自己的副本，也可用 **Code → Download ZIP** 下载。现有[完整 Agent 提示词](docs/agent-prompt.md)可直接用于后续制作。

| 阶段 | 应看到的成果 |
| --- | --- |
| 确认形象 | 参考图、关键特征和一张经确认的基准预览 |
| 制作角色包 | 独立动作帧、台词、互动热区和界面主题 |
| 检查与修复 | 逐帧图、动图预览，以及检查和修复记录 |
| 交付 | 角色包、源码、完整便携目录，按需附安装器 |

<a id="requirements"></a>
<a id="manual"></a>

<a id="在-windows-运行样例"></a>

## 🖥️ 在 Windows 运行样例

环境为 **Windows 10 / 11** 和带 Tcl/Tk 的 **Python 3.12**。从仓库根目录运行：

```powershell
py -3.12 -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe run.py --check
.venv\Scripts\python.exe run.py
```

`--check` 检查资源并输出 JSON。最后一条命令启动默认样例，右键可打开互动菜单。环境准备好后也可以双击 [Start.cmd](Start.cmd)。

| 操作 | 看到的反应 |
| --- | --- |
| 在人物上点击、双击、拖动 | 播放角色包配置的互动或移动桌宠 |
| 在其他程序持续打字 | 开启主动陪伴时切换到工作状态，键盘检测只计算活动次数 |
| 从菜单打开「全部动作」或「选择角色包」 | 查看台词、试播动作，或切换到另一个合格的角色包 |
| 选择停靠右下角，或从托盘操作 | 停靠并留出任务栏空间，或隐藏、显示与退出 |

<a id="reference"></a>
<a id="workflow"></a>
<a id="customize"></a>

<a id="自定义角色包"></a>

## 🧩 自定义角色包

角色包由 `character.json`、透明 PNG 动作帧和可选字体组成。文件中配置配色、台词、点击区和帧速率。动作示例、帧数和 16 方向视线规则见[角色包规范](docs/character-pack.md)。

<details>
<summary>查看制作与检查命令</summary>

```powershell
.venv\Scripts\python.exe tools/ai_workflow.py plan my-reference.png characters/my-pet --id my-pet --name 我的桌宠
.venv\Scripts\python.exe tools/validate_pack.py characters/my-pet
.venv\Scripts\python.exe tools/qa_pack.py characters/my-pet .qa/my-pet
.venv\Scripts\python.exe tools/render_preview.py characters/my-pet .qa/ui/my-pet
.venv\Scripts\python.exe run.py --pack characters/my-pet
.venv\Scripts\python.exe tools/smoke_windows.py characters/my-pet .qa/smoke/my-pet
```

`plan` 生成待完成的任务书与配置，需绘制和填入实际动作帧后再运行后续命令。制作和修复可使用 Agent 已有图像工具，或按[可选 AI 流程](docs/ai-workflow.md)配置自己的服务。使用外部图像服务前，先确认素材会发送到哪里及调用费用。

</details>

<a id="install"></a>
<a id="build"></a>

<a id="构建与验收"></a>

## 🛠️ 构建与验收

```powershell
.venv\Scripts\python.exe -m unittest discover -s tests -v
.\build.ps1 -PythonExe .venv\Scripts\python.exe
```

便携版默认输出到 `dist/DesktopPetTemplate/`，复制或分发时请保留完整目录，包括 `_internal`。要生成安装器，在构建命令后加 `-ISCC '你的 ISCC.exe 完整路径'`，默认安装器输出到 `dist/DesktopPetTemplate-Setup.exe`。

分发前，确认独立程序默认使用你的角色包，并同步应用名称、图标、版本和安装标识。用实际构建结果检查启动、退出和安装。仓库提供 [Windows 验证](.github/workflows/verify.yml)和[手动构建便携版](.github/workflows/build.yml)的工作流。

<a id="validation"></a>

<a id="验证状态和许可"></a>

## 📋 验证状态和许可

当前为 **0.1.0 验证版**。2026 年 10 月的项目记录覆盖 3 个样例角色包、319 帧资源，以及 Windows 窗口、便携版和隔离安装测试。制作新角色后还需核对实际动画、真人键鼠操作、多屏与 DPI 表现。日常播放已制作的动作和台词可以离线运行。

代码和文档采用 [MIT 许可](LICENSE)。样例角色图像供展示和验证，不随代码许可开放任意再分发或商用；第三方依赖与字体沿用各自许可。
