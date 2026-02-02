# NNC：神经网络控制（Neural Network Control）

`nnc` 模块旨在提供基于 PyTorch 的神经网络控制器，例如神经 PID、模型预测控制（MPC）以及其他基线方法。

## NODEC：神经常微分方程控制（Neural ODE Control）

NODEC 是一种用于控制动力系统的新方法，适用于描述**网络化组件**演化与相互作用的系统。
我们将这些组件视为图（graph）上的状态变量。

- 图由节点（nodes）与边（edges）组成。
- 每个节点拥有一个状态变量，其随时间按照某些交互规则演化。
- 这些交互规则通常用常微分方程（ODE）的形式给出。
- 可以对一部分节点施加外部控制信号，引导系统朝目标状态演化。

NODEC 的核心思想是使用神经网络（更具体地：Neural ODE）以**非监督（non-supervised）**方式学习上述控制信号。

## 示例（Examples）

目前 NNC 与 NODEC 主要面向 PyTorch。
我们提供了一个简单但具有代表性的连续时间、时不变（CT-LTI）动力学示例：

- `examples/ct_lti_small/small_example.ipynb`
- [Google Colab](https://colab.research.google.com/github/asikist/nnc/blob/master/examples/ct_lti_small/small_example.ipynb)

关于 Kuramoto 动力学控制中伴随梯度法（AGM, adjoint-gradient-method）与 NODEC 的对比，可参见：`nodec_experiments/multiplicative_kuramoto`。

本仓库会持续更新最新研究与应用。
我们的目标是展示 NODEC 的能力，尤其是其在高维非线性动力系统上的表现。

## 依赖（Requirements）

运行 `nnc` 及其示例所需依赖如下。

### 软件（Software）

模块依赖（`nnc/*`）：
- Python 3.6+
- torch 1.4+
- [torchdiffeq](https://github.com/rtqichen/torchdiffeq)
- numpy 1.17.2+
- scipy 1.3.1+

示例依赖（`examples/*`）：
- plotly 4+
- tqdm
- pandas

### 硬件（Hardware）

我们在 CUDA 与 CPU 上都测试了多数实验。
如果要训练 NODEC，建议使用 VRAM 大于 8GB 的 CUDA GPU。

## 项目结构（Project structure）

你会看到以下目录（及其含义）：

- `nnc`：主要的神经网络控制模块（含工具与基线控制器）。
- `nodec_experiments`：训练与评估 NODEC（并与其他基线对比）的实验脚本。
- `test`：部分方法的单元测试（未来会扩充覆盖率）。
- `examples`：小规模示例，用于理解 NODEC 的工作方式。
- `../data`：实验脚本所需的参数与结果数据（通常在另一个仓库/数据集提供）。
- `../results`：`nodec_experiments` 脚本的输出目录。若需要使用 `results` 中的数据，请将其复制到相应的 `data` 目录或修改脚本中的路径。

## 进一步说明（Further Notes）

由于神经网络权重初始化具有随机性，如果初始化方式不同，结果可能与论文描述存在差异。
当前的随机种子设置无法保证在不同机器上完全复现相同数值结果，但多次运行通常可以得到与论文相近的结果。
未来会进一步研究更稳定的复现实验设置。

关于 NODEC 及其在多种动力系统上的应用概览，可参考：

- arXiv 预印本：[arXiv:2006.09773](https://arxiv.org/abs/2006.09773)
- 以及我们的工作：[AI Pontryagin](https://www.nature.com/articles/s41467-021-27590-0)

数值实验数据可在 [IEEEDataPort](http://ieee-dataport.org/3452) 获取，其中包含预训练模型与评估结果。

如果本仓库对你的研究有帮助，请引用我们的工作：

```
@article{asikis2020nnc,
  title={Neural Ordinary Differential Equation Control of Dynamics on Graphs},
  author={Asikis, Thomas and B{\"o}ttcher, Lucas and Antulov-Fantulin, Nino},
  journal={Physical Review Research},
  volum={4},
  pages={013221},
  year={2022},
  url = {https://journals.aps.org/prresearch/abstract/10.1103/PhysRevResearch.4.013221}
}
@article{AIPontryagin,
  title={AI Pontryagin or how neural networks learn to control dynamical systems},
  author={B{\"o}ttcher, Lucas and Antulov-Fantulin, Nino and Asikis, Thomas},
  journal={Nature Communications},
  year={2022},
  volume={13},
  pages={333},
  url={https://www.nature.com/articles/s41467-021-27590-0}
}
```


