# 使用说明（Instructions）

## 脚本运行顺序（Script sequence）

请先确认脚本中使用的路径下已经存在所需的 `data` 目录。
你可以通过运行下列脚本生成所需数据：

`nodec_experiments/ct_lti/gen_parameters.py`

同时请确认训练流程已经在绘图/表格脚本所使用的路径处生成了结果文件。
用于训练与评估的笔记本包括：

- 单样本训练与评估：`nodec_experiments/ct_lti/single_sample/train.ipynb`
- 每 5 个 epoch 评估一次模型参数（评估训练过程中存储的数据）：`nodec_experiments/ct_lti/single_sample/figure_4_evaluate.ipynb`
- 多样本训练与评估（每张图大约需要 15 小时）：`nodec_experiments/ct_lti/single_sample/train.ipynb`

请将绘图与表格脚本所需的数据复制到默认路径 `/data/results/` 下（或修改脚本中的路径配置）。

由于神经网络初始化具有随机性，请设置合适的随机种子，否则结果相对论文可能会有一定波动。