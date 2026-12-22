# SateLight：面向卫星计算的应用更新框架

[![Total views](https://raw.githubusercontent.com/OPEN-TianSuan/.github/main/traffic/SateLight.svg)](https://github.com/OPEN-TianSuan/.github/blob/main/traffic/SateLight.csv "Cumulative recorded repository views; updated hourly")
[![README](https://img.shields.io/badge/README-English-blue?style=flat-square)](README.md)

[English](README.md) | **Chinese**

本仓库提供 ASE 2025 论文《SateLight: A Satellite Application Update Framework for Satellite Computing》的代码和实验数据，用于复现实验。上游项目：[WenJinfeng/SateLight](https://github.com/WenJinfeng/SateLight)。

[SatelliteApplications](SatelliteApplications/) 收录 10 个应用及其 10%、20%、50% 修改版本。[SateLightCode](SateLightCode/) 包含地面差分生成、星上重建与回滚，以及生成修改版本和计算修改比例的脚本。[RealWorldDeployment](RealWorldDeployment/) 包含在轨部署案例的代码。

| 编号 | 应用 |
| --- | --- |
| App1 | 目标检测 |
| App2 | 核心网 |
| App3 | 图像编码 |
| App4 | 客户端缓存 |
| App5 | 多阶段图像压缩 |
| App6 | 船舶检测 |
| App7 | 跟踪算法 |
| App8 | 数据压缩 |
| App9 | 姿态确定 |
| App10 | 变化检测与编码 |

![SateLight 更新流程](image.png)

地面端按层、文件或内容生成差分：运行 `python write_diff.py layer`，将 `layer` 替换为 `all` 或 `inc` 可切换粒度。脚本生成 `diff_content.tar.gz`。星上端应用差分并按配置保留回滚数据；层和文件模式支持 `none`，内容模式支持 `none`、`layer`、`file` 和 `patch`。运行前请根据实际布局调整脚本内路径；目录布局和故障检测机制见[英文说明](README.md#usage)。
