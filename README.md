# 王者荣耀 1v1 智能体

基于 [腾讯开悟 (Kaiwu)](https://kaiwu.tencent.com/) 平台的王者荣耀 1v1 对战智能体项目，包含 PPO 与自定义（DIY）两种算法实现。

## 项目简介

本项目为腾讯开悟比赛相关智能体代码与文档整理，涵盖：

- **PPO 智能体** (`agent_ppo/`)：基于 Proximal Policy Optimization 的强化学习实现
- **DIY 智能体** (`agent_diy/`)：自定义算法实验实现
- **对战数据手册**：S43 赛季鲁班七号 vs 狄仁杰对线数据与策略分析
- **比赛技术报告**：2025 腾讯开悟比赛马可波罗队双冠技术方案分享

## 目录结构

```
.
├── agent_diy/          # DIY 算法智能体
│   ├── agent.py
│   ├── algorithm/
│   ├── conf/
│   ├── feature/
│   ├── model/
│   └── workflow/
├── agent_ppo/          # PPO 算法智能体
│   ├── agent.py
│   ├── algorithm/
│   ├── conf/
│   ├── feature/
│   ├── model/
│   └── workflow/
├── conf/               # 全局配置
│   ├── algo_conf_hok1v1.toml
│   ├── app_conf_hok1v1.toml
│   └── configure_app.toml
├── train_test.py       # 训练/测试入口
├── kaiwu.json          # 模型池配置
├── 王者荣耀1v1智能体开发文档.md
├── 王者荣耀鲁班七号狄仁杰对战数据手册.md
└── 腾讯开悟比赛-马可波罗队技术整理与分享.md
```

## 快速开始

### 环境依赖

- Python >= 3.8
- [kaiwudrl](https://kaiwu.tencent.com/) SDK（腾讯开悟平台提供）

### 运行训练

修改 `train_test.py` 中的 `algorithm_name` 选择算法：

```python
algorithm_name = "ppo"  # 或 "diy"
```

执行训练：

```bash
python train_test.py
```

训练参数可在 `train_test.py` 的 `env_vars` 中调整，例如：

| 参数 | 说明 | 默认值 |
|------|------|--------|
| `replay_buffer_capacity` | 回放缓冲区容量 | 10 |
| `preload_ratio` | 预加载比例 | 1.0 |
| `train_batch_size` | 训练批次大小 | 2 |
| `dump_model_freq` | 模型保存频率 | 1 |

## 文档资料

| 文档 | 内容 |
|------|------|
| [王者荣耀1v1智能体开发文档.md](王者荣耀1v1智能体开发文档.md) | 1v1 智能体开发全流程指南 |
| [王者荣耀鲁班七号狄仁杰对战数据手册.md](王者荣耀鲁班七号狄仁杰对战数据手册.md) | S43 赛季鲁班七号 vs 狄仁杰对线数据与策略（2026-05 最新） |
| [腾讯开悟比赛-马可波罗队技术整理与分享.md](腾讯开悟比赛-马可波罗队技术整理与分享.md) | 2025 开悟比赛双冠方案：5v5 梦境大乱斗 + 3v3 人机协作 |

## 比赛成绩

- 2025 腾讯开悟比赛中级赛道「智能体博弈算法-5v5 梦境大乱斗」**冠军**（全胜零封）
- 2025 腾讯开悟比赛高级赛道「智能体博弈算法-3v3 人机协作」**冠军**
- 复赛 1v1 赛道中级第 1 名、高级第 2 名

## License

Copyright © 1998 - 2026 Tencent. All Rights Reserved.
