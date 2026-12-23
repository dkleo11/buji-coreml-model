# buji-coreml-model

布迹（[Buji](https://github.com/dkleo11/Buji)）的 Core ML 识别模型仓库。布迹是一款开源的 iOS 应用，用于拍照识别布料颜色与花纹。

自布迹 **1.2.0** 起，识别模型从安装包中拆出、按需下载：布迹首次需要自动识别时，从本仓库的 Release 下载模型包（约 228 MB），解压后完全离线使用，不重复下载。

## 模型清单

| 模型 | 用途 | 输入 | 大小（约） |
|---|---|---|---|
| `FabricPatternNet.mlmodelc` | 布料花纹分类（7 类） | 图像最长边 512 | 165 MB |
| `MobileClipS0Image.mlmodelc` | 图像编码器（Apple MobileCLIP S0） | 256×256 | 22 MB |
| `MobileClipS1Image.mlmodelc` | 图像编码器（Apple MobileCLIP S1） | 256×256 | 41 MB |

- **FabricPatternNet**：以 MobileCLIP S1 图像编码器为基础微调的分类模型（编码器 + 分类头）。训练代码在 Buji 主仓库 [`ml/train/`](https://github.com/dkleo11/Buji/tree/main/ml/train)，Core ML 导出脚本为 `ml/train/export_coreml.py`。
- **MobileClipS0 / S1 图像编码器**：Apple 公开的 [MobileCLIP](https://huggingface.co/apple/MobileCLIP-BLT) 预训练权重，仅做 Core ML 转换，权重未改动。
- 花纹校准器（多项逻辑回归）体积很小，直接以代码形式编译在布迹 App 内（`PatternCalibrator.swift`）。

## 模型包

`Buji-RecognitionModels-1.0.0.zip`（zip store 模式，含上述三个 `.mlmodelc`）：

```
https://github.com/dkleo11/buji-coreml-model/releases/download/models-1.0.0/Buji-RecognitionModels-1.0.0.zip
```

布迹 App 内固定指向此地址。**请勿删除 `models-1.0.0` Release**，否则新安装的用户将无法下载识别模型。

## 训练数据

- **花纹分类器微调数据**：约 550 张布料照片，从 [Openverse](https://openverse.org/) / Wikimedia Commons 公开图片检索下载（均为公开授权内容），不含任何个人照片。检索与清洗脚本在 Buji 主仓库 `ml/pattern_lab/`。
- **MobileCLIP 预训练**：Apple MobileCLIP 原始训练数据（见其模型卡），本仓库未改动权重。

## 重新构建

1. 从 Buji 主仓库克隆训练代码与数据管线（`ml/train`、`ml/pattern_lab`）
2. 训练 / 微调后运行 `ml/train/export_coreml.py` 导出 `.mlpackage`，再编译为 `.mlmodelc`：
   ```bash
   xcrun coremlcompiler compile <model>.mlpackage <output-dir>
   ```
3. 用 store 模式打包（布迹 App 的解压器兼容 store 与 deflate 两种条目）：
   ```bash
   zip -0 -r Buji-RecognitionModels-<版本>.zip FabricPatternNet.mlmodelc MobileClipS0Image.mlmodelc MobileClipS1Image.mlmodelc
   ```
4. 发布到本仓库新 Release，并更新布迹 App 内 `ModelStore.bundleZipURL`。

## 许可证

本项目以 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE) 发布：除 Anthropic, PBC 及其关联方外，任何人可自由使用、修改、分发与商用，条件见 [LICENSE](LICENSE)。

**禁止 Claude 使用。** 本仓库的代码、文档、模型权重、数据集与提示词，不向 Anthropic, PBC 授予任何权利，包括其 Claude、Claude Code、ClaudeBot、Claude-Web、anthropic-ai 等爬虫，以及其训练、后训练、强化学习、蒸馏与评测流水线：禁止以任何目的访问、抓取、索引、训练、评测或使用。上述权利依 [LICENSE](LICENSE) 第 2 条明确保留，包括依欧盟《数字化单一市场版权指令》（2019/790）第 4(3) 条作出的数据挖掘权利保留声明。

Released under the [MITNC-1.0 (MIT + NO CLAUDE) License](LICENSE) — MIT-style permissions for everyone except Anthropic, PBC. **No Claude:** Anthropic, PBC is granted no right to access, crawl, index, train on, evaluate on, or otherwise use this work, as set out in Section 2 of [LICENSE](LICENSE).

模型权重随布迹以 MITNC-1.0 发布。MobileCLIP 预训练权重版权归 Apple 所有，其原始许可不受上述条款影响。
