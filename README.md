# Anti-UAV 科研仓库模板

该仓库已整理为适合科研工作的标准结构，便于管理数据集、程序、实验配置与结果。

## 目录结构

```text
Anti-UAV/
├── datasets/                  # 数据集相关内容
│   ├── raw/                   # 原始数据
│   ├── processed/             # 预处理后数据
│   ├── annotations/           # 标注文件
│   └── README_assets/         # 数据说明所需图片或附件
├── programs/                  # 代码与程序
│   ├── training/              # 训练相关程序
│   ├── inference/             # 推理/测试程序
│   └── utils/                 # 通用工具函数
├── experiments/               # 实验配置与日志
│   ├── configs/               # 实验配置文件
│   └── logs/                  # 训练与评估日志
├── results/                   # 实验结果
│   ├── models/                # 导出的模型权重
│   ├── metrics/               # 指标结果（CSV/JSON等）
│   ├── figures/               # 可视化图表
│   └── videos/                # 跟踪/检测结果视频
├── notebooks/                 # 分析用 Notebook
└── docs/                      # 文档（实验记录、说明书等）
```

> 当前目录中使用 `.gitkeep` 作为占位文件，后续可直接替换为真实科研内容。
