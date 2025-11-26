# Visual-Localization-with-3D-Gaussian-Splatting
# Robust APR with 3DGS & Multi-modal Fusion

[中文] | [English](#english)

**基于 3D 高斯溅射 (3DGS) 与多模态融合的高鲁棒性位姿回归 (APR)**
> **Robust Absolute Pose Regression with 3D Gaussian Splatting and Multi-modal Fusion**

本项目提出了一个混合式位姿精炼框架，旨在解决现有方法在实时性和光照鲁棒性上的痛点。通过集成 **3D Gaussian Splatting (3DGS)** 的高效渲染能力与 **多模态特征融合 (Multi-modal Fusion)** 策略，我们在室内外场景中均实现了 SOTA 级的定位精度。

---

## 🌟 核心特性 (Key Features)

- **⚡ 高效渲染 (Efficiency)**
  使用 3DGS 替代传统的 NeRF 渲染器，实现了高一个数量级的可微渲染速度，支持快速的测试时优化 (Test-Time Optimization)。

- **🛡️ 光照鲁棒性 (Robustness)**
  提出了多模态融合模块，将预训练 VGGT 提取的深度语义特征与 3DGS 渲染的几何特征进行融合，显著提升了在光照变化剧烈场景下的稳定性。

- **🎯 高精度定位 (Accuracy)**
  采用“从粗到精” (Coarse-to-Fine) 的两阶段优化策略，在 $SE(3)$ 空间直接优化位姿。

---

## 🏗️ 方法架构 (Methodology)

我们的管线主要包含三个部分：

1. **3DGS 渲染模块**: 快速生成当前位姿下的合成图像特征。
2. **多模态融合模块**: 通过 1x1 Conv 将 VGGT 提取的图像特征 ($f_{img}$) 与 3DGS 合成特征 ($f_{syn}$) 融合。
3. **位姿优化器**: 基于复合损失函数（MSE + L1 + SSIM + Cosine）在 $SE(3)$ 上迭代优化 6D 位姿。

![Architecture Diagram](assets/architecture_placeholder.png)

---

## 🛠️ 安装指南 (Installation)

### 1. 克隆仓库
```bash
git clone [https://github.com/yourusername/robust-apr-3dgs.git](https://github.com/yourusername/robust-apr-3dgs.git)
cd robust-apr-3dgs
```

# 2. 创建虚拟环境
```bash
conda create -n apr_3dgs python=3.8
conda activate apr_3dgs
```

# 3. 安装依赖 (确保包含 gaussian-splatting 的 submodules)
```bash
pip install torch torchvision --index-url [https://download.pytorch.org/whl/cu118](https://download.pytorch.org/whl/cu118)
pip install -r requirements.txt
```

# 4. 安装 diff-gaussian-rasterization (如果需要)
```bash
git clone [https://github.com/graphdeco-inria/diff-gaussian-rasterization](https://github.com/graphdeco-inria/diff-gaussian-rasterization)
pip install ./diff-gaussian-rasterization
```

📂 数据集准备 (Data Preparation)本项目支持 7-Scenes, 12-Scenes, 和 Cambridge Landmarks 数据集。请按如下结构组织数据：
```
data/
├── 7scenes/
│   ├── chess/
│   ├── fire/
│   └── ...
├── 12scenes/
└── Cambridge/
```
下载链接: 7-Scenes | Cambridge Landmarks🚀 运行与测试 (Usage)1. 训练 (Training)训练轻量级位姿修正网络 (PoseRefinementNet)：python train.py --scene 7scenes/chess --config configs/7scenes.yaml

2. 评估 (Evaluation)执行测试时优化 (Test-Time Optimization) 并评估精度：# 在 7-Scenes 上评估
```bash
python eval.py --dataset 7scenes --scene chess --checkpoint output/chess/best.pth
```
# 在 Cambridge 上评估
```bash
python eval.py --dataset cambridge --scene kingscollege
```
📊 实验结果 (Results)我们与现有的 SOTA 方法（包括 NeFeS, ACE, GS-CPR 等）进行了对比。
📌 7-Scenes (Indoor)MethodMedian 
### 📌 7-Scenes (Indoor)

| Method | Median Error (cm / °) |
| :--- | :---: |
| NeFeS | 2.4 / 0.79 |
| ACE + GS-CPR | 0.8 / 0.25 |
| **Ours** | **1.0 / 0.32** * |

### 📌 7-Scenes (Indoor)

| Method | Median Error (cm / °) |
| :--- | :---: |
| NeFeS | 2.4 / 0.79 |
| ACE + GS-CPR | 0.8 / 0.25 |
| **Ours** | **1.0 / 0.32** * |

> \*注：我们的方法在保持与几何方法 (GS-CPR) 高度可比精度的同时，显著提升了在光照变化下的鲁棒性。

### 📌 12-Scenes (Recall Rate)

在极其严格的阈值 ($2cm, 2^{\circ}$) 下的召回率：

| Method | Recall @ $2cm, 2^{\circ}$ |
| :--- | :---: |
| Marepo (APR) | 50.4% |
| ACE (SCR) | 97.2% |
| **Ours** | **97.7%** |


### 📌 Cambridge Landmarks (Outdoor)

| Method | Median Error (cm / °) |
| :--- | :---: |
| ACE | 21 / 0.47 |
| **Ours** | **20 / 0.48** |

> 📝 引用 (Citation)如果您觉得本项目对您的研究有帮助，请考虑引用：@inproceedings{YourName2025RobustAPR,
  title={Robust Absolute Pose Regression with 3D Gaussian Splatting and Multi-modal Fusion},
  author={Your Name and Co-authors},
  booktitle={Proceedings of CVM},
  year={2025}
}
📄 许可证 (License)本项目基于 MIT License 开源。
