# 使用说明（Instructions）

本目录包含使用 `nnc` 模块进行 NODEC 控制的实验脚本，并在不同动力学与图结构上与基线方法进行对比。
更多细节请参考配套论文。

## 已有数据（Existing Data）

基于论文结果的交互式绘图所需数据位于 `../../data/` 目录。
该数据通常在另一个仓库/数据集单独提供（数据量可达数 GB）：

https://ieee-dataport.org/documents/neural-ordinary-differential-equation-control-dynamics-graphs

请将 `data` 目录放在**与本 git 仓库同级**的路径下（即 `data` 与仓库目录是兄弟目录）。

## 生成数据（Data Generation）

如果对应文件夹为空，理论上可以通过运行本目录下的脚本复现实验与数据。

请务必确认：

- 各脚本中的路径配置彼此一致（data/results 的相对路径要对齐）。
- 使用 torch 训练时，设备（CPU/GPU）选择正确。
- 许多训练脚本主要在 GPU 上使用；部分脚本未在纯 CPU 机器上完整测试。

结果默认输出到仓库目录的兄弟目录中（相对于本文件）：`../../results/`。

### 通用流程（General Procedure）

下面给出通用的实验/出图流程。各子目录下的 README 会提供更具体说明。

0. 开始前请先安装根目录 `requirements.txt` 中的依赖。
	然后将 `nnc` 加入 Python path，或在仓库根目录执行 `pip install .` 进行安装。

1. 确认脚本所需的 `data` 目录已经放置在脚本使用的路径下。
	动力学与图参数可通过运行：
	`nodec_experiments/{experiment}/gen_parameters.py`
	来生成。

2. 许多绘图脚本依赖训练/评估结果。
	运行各目录下的 `nodec_train.ipynb`（按默认路径）应当会在对应位置生成绘图与表格脚本所需的结果文件。

3. 绘图前通常还需要在各基线方法上进行样本评估：
	`nodec_experiments/{experiment}/eval_baselines.ipynb`

4. Kuramoto 与 NODEC 在论文中包含单样本/多样本的训练与评估流程，请按论文与脚本说明运行。

5. 部分效果不佳或过于耗时的实验脚本可能未包含在仓库中（例如 RL-SAC）。
	但通常可以在现有脚本基础上做较小改动进行扩展。

6. 每种动力学还包含一些工具脚本（utilities），提供专用的 helper 函数或类。
	运行实验前请确保它们在 Python path 中可被导入。

强化学习（RL）训练通常耗时较长。
NODEC 的多样本训练与评估也很耗时。

请始终注意：

由于神经网络初始化具有随机性，请设置合适的随机种子，否则结果相对论文可能存在一定波动。

此外，这些脚本可能使用 plotly + orca/kaleido 导出静态图片。
如果相关命令不可用，可先关闭导出功能。详见：

https://plotly.com/python/static-image-export/
