# 使用说明（Instructions）

1. 请确认脚本使用的路径下存在所需的 `data` 目录。
	你可以运行下列脚本生成所需数据：
	`nodec_experiments/kuramoto/gen_parameters.py`

2. 绘图脚本依赖训练结果。
	请确保训练流程已经在绘图/表格脚本使用的路径处生成了结果文件。
	使用默认路径运行：
	`nodec_experiments/kuramoto/train.ipynb`
	应当会在各目录所需位置生成绘图与表格脚本所需的结果。

3. 多样本评估相关的绘图还需要运行：
	`nodec_experiments/kuramoto/multi_sample/evaluate_initial_states.ipynb`

由于神经网络初始化具有随机性，请设置合适的随机种子，否则结果相对论文可能会有一定波动。

