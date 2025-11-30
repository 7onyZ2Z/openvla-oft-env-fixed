# OpenVLA / OpenVLA-OFT 国内增强复现环境

## 📌 项目简介

本仓库旨在帮助 **国内网络环境受限的用户** 更顺利地复现 **OpenVLA / OpenVLA-OFT** 并进行微调（Fine-tuning）。
原版环境在国内通常会遇到以下问题：

* 网络无法访问原始依赖源
* 服务器缺少图形化相关库导致构建失败
* 权重文件无法正常下载
* pip/conda 安装中断或依赖冲突
* CUDA / PyTorch 等版本不匹配
* 多个框架之间的依赖冲突

本仓库对原始环境进行了 **系统级优化与适配**，解决了这些由于网络与依赖导致的问题，为国内用户提供更稳定的复现路径。

---

## 🚀 功能特性

### 🔧 国内网络适配

* 优化 pip / conda 国内源配置
* 替换无法访问的依赖镜像
* 自动处理模型权重下载失败问题
* 修复依赖拉取失败导致的构建中断

### 🧩 环境冲突修复

* 解决多个库之间的版本冲突
* 在多 CUDA 版本环境下适配 PyTorch
* 明确依赖可用版本范围
* 提供可复现的运行环境脚本

### 🖥️ 实机验证（真实环境通过测试）

本仓库基于以下真实环境验证可行性：

* **2 × NVIDIA RTX 4090**
* CUDA、驱动、PyTorch、多框架混合环境
* 大模型推理与微调流程可稳定运行

不同 GPU/系统可能略有差异，需要按自身情况调整。

---

## 🎯 适用于哪些用户？

* 想在国内复现 OpenVLA / OpenVLA-OFT 的研究人员
* 想学习或使用 VLA 系统的大模型开发者
* 想进行 OFT / LoRA 微调但卡在环境部署的人
* 使用无桌面 UI（server 版）的云服务器用户
* 想要部署完整可运行 demo 的开发者

---

## 📂 项目包含内容

* 针对国内环境优化后的依赖安装流程
* 修复后的环境配置文件
* 适配后的模型权重下载方式
* 微调流程脚本与教程
* 常见报错的修复方法（如 HTTP2、conda 冲突等）

> ⚠️ 本仓库不包含任何 OpenVLA 原项目源码，仅提供环境优化、配置与指导文档。

---

# 📦 国内环境下的安装说明（重点）

在国内环境执行以下命令时，会经常卡住：

```bash
pip install -e .
```

特别是以下两个仓库：

* [https://github.com/moojink/transformers-openvla-oft.git](https://github.com/moojink/transformers-openvla-oft.git)
* [https://github.com/moojink/dlimp_openvla.git](https://github.com/moojink/dlimp_openvla.git)

原因如下：

* 仓库体积较大
* pip 会尝试拉取外网 dependencies
* 国内网络环境会导致 clone/下载中断

因此必须按照下面的方法 **手动下载 → 上传服务器 → 本地安装**。

---

## 📝 1. 手动下载两个仓库

请在可访问 GitHub 的电脑上执行：

```bash
git clone https://github.com/moojink/transformers-openvla-oft.git
git clone https://github.com/moojink/dlimp_openvla.git
```

压缩两个文件夹并上传到服务器。

例如上传后的结构：

```
transformers-openvla-oft/
dlimp_openvla/
```

---

## ⚠️ 2. FlashAttention 必须手动下载（非常重要）

`flash_attn` 对以下版本 **强依赖**：

* CUDA 版本
* PyTorch 版本
* Python 版本

pip 默认会尝试从源码编译，而国内环境编译几乎必失败。因此必须手动下载 `.whl` 包。

### 🔗 下载地址（官方预编译）

* [https://github.com/Dao-AILab/flash-attention/releases](https://github.com/Dao-AILab/flash-attention/releases)
* 或你自己的内部镜像源

### 示例环境

如果你是：

* CUDA 12.2
* Torch 2.2
* Python 3.10
* Linux

对应 wheel：

```
flash_attn-2.5.5+cu122torch2.2cxx11abiFALSE-cp310-cp310-linux_x86_64.whl
```

下载后请上传至服务器。

---

## 🚀 3. 安装流程（服务器本地执行）

### 3.1 安装 dlimp_openvla

```bash
cd dlimp_openvla
pip install -e .
```

### 3.2 安装 transformers-openvla-oft

```bash
cd ../transformers-openvla-oft
pip install -e .
```

---

## ⚡ 4. 安装 FlashAttention（使用你上传的 .whl）

请将下面的文件名替换为你自己的版本：

```bash
pip install flash_attn-2.5.5+cu122torch2.2cxx11abiFALSE-cp310-cp310-linux_x86_64.whl --no-build-isolation
```

### 参数解释

* `--no-build-isolation`
  避免 pip 创建隔离环境尝试重新构建依赖，国内必失败 → 必须加。

---

## ✔️ 5. 安装验证

运行：

```python
import flash_attn
import dlimp_openvla
import transformers_openvla_oft
```

无报错即安装成功。

---

## 📌 注意事项（务必阅读）

* 选择 flash_attn 时要注意：

  * `cxx11abi` 是否匹配（TRUE / FALSE）
  * CUDA 版本
  * PyTorch 版本
  * Python 版本

版本不匹配会导致无法 import 或启动时报错。

---

## 📘 使用说明（总体流程）

```
1. 配置 conda/pip 国内源  
2. 手动下载并上传仓库  
3. 安装依赖与 FlashAttention  
4. 配置 CUDA / GPU 环境  
5. 下载模型权重  
6. 运行推理 / 微调脚本
```

详细内容请参考仓库中的文档。

---

## 📞 技术支持（可选）

如果你需要：

* 基于你自身硬件的全套环境适配
* 完整复现 OpenVLA / OpenVLA-OFT
* 微调指导（OFT / LoRA）
* GPU 环境配置与冲突修复

可通过闲鱼搜索：**「喜欢搬砖」** 联系我。

---

## 📝 声明

* 本项目仅用于学习、研究与复现实验目的。
* 原始版权归 OpenVLA 团队所有。
* 本仓库不包含任何 OpenVLA 原项目源码，仅提供环境优化与指导文档。
* 使用本项目需遵守相关许可证与法律规定。

---
