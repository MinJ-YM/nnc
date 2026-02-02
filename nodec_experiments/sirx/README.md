# 使用说明（Instructions）

1. 请确认脚本使用的路径下存在所需的 `data` 目录。
	你可以运行下列脚本生成所需数据：
	`nodec_experiments/sirx/gen_parameters.py`

2. 绘图脚本依赖训练结果。
	请确保 RL 与 NODEC 的训练流程已经在绘图/表格脚本使用的路径处生成了结果文件。
	使用默认路径运行：
	`nodec_experiments/sirx/nodec_train.ipynb`
	（以及相关训练脚本）应当会在所需位置生成绘图与表格脚本需要的结果。

3. 在出图之前，通常需要先对各基线方法进行样本评估：
	`nodec_experiments/sirx/eval_baselines.ipynb`

4. 部分效果不佳的额外实验脚本可能未包含在仓库中，以节省空间并保持简洁。

5. 下列脚本包含训练、评估与绘图所需的重要工具函数，请确保它们在 Python path 中可被导入：
	- `nodec_experiments/sirx/sirx.py`
	- `nodec_experiments/sirx/rl_utils.py`
	- `nodec_experiments/sirx/sirx_utils.py`

强化学习（RL）训练通常需要较长时间。

由于神经网络初始化具有随机性，请设置合适的随机种子，否则结果相对论文可能会有一定波动。

