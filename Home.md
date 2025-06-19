# Audio Cover Remover Wiki

## 目录
- [首页](#-首页)
- [安装指南](#-安装指南)
  - [系统要求](#系统要求)
  - [安装步骤](#安装步骤)
  - [预编译版本](#预编译版本)
- [使用教程](#-使用教程)
  - [基础使用](#基础使用)
  - [高级功能](#高级功能)
- [技术文档](#-技术文档)
  - [支持格式](#支持格式)
  - [核心方法](#核心方法)
- [常见问题](#-常见问题)
- [问题反馈](#-问题反馈)
- [开源协议](#-开源协议)

---

## 🏠 首页
**一款轻量级音频封面移除工具**  
帮助您快速清理音频文件中的封面图片和元数据，保护隐私或节省存储空间。

![App Icon](![11预览图](https://github.com/user-attachments/assets/11be2a06-f915-4b35-84d4-05b283da1630))

### 主要特性
✅ 支持 MP3/FLAC/WAV/AIFF 等主流格式  
✅ 批量处理整个文件夹  
✅ 中英文双语界面  
✅ 拖放文件快捷操作  
✅ 保留原始文件选项  

---

## 📥 安装指南

### 系统要求
- Python 3.7+
- Windows 10+/macOS 10.15+/Linux (x64)

### 安装步骤
```bash
# 方法1：通过pip安装
pip install git+https://github.com/SorakageMeiou/AudioCoverRemover.git

# 方法2：手动安装
git clone https://github.com/SorakageMeiou/AudioCoverRemover.git
cd AudioCoverRemover
pip install -r requirements.txt
```

# Audio Cover Remover 使用指南

## 📦 预编译版本
我们为以下平台提供开箱即用的可执行文件：

### 下载地址
🔗 [GitHub Releases 页面](https://github.com/SorakageMeiou/AudioCoverRemover/releases/latest)

## 🖥️ 使用教程

### 基础操作步骤

1. \*\*启动程序\*\*

- Windows: 双击 `ACRemover.exe`

- macOS: 从Launchpad或Applications文件夹启动

- Linux: 终端执行 `./AudioCoverRemover`

2. \*\*选择模式\*\*

![模式选择截图](https://via.placeholder.com/400x200.png?text=Mode+Selection)

3. \*\*指定路径\*\*

- 点击"浏览"按钮或直接拖放文件到窗口

4. \*\*开始处理\*\*

- 进度条显示处理状态

- 日志区实时输出结果

### 高级功能

▶️ \*\*批量处理技巧\*\*

```plaintext

1. 创建包含所有音频文件的文件夹

2. 选择"整个文件夹"模式

3. 勾选"包含子目录"（如需递归处理）

4. 设置输出目录（可选）

```

▶️ \*\*命令行模式\*\* (仅限源码版)

```bash

python main.py --input /path/to/files --output /save/path --recursive

```

---

## 📚 技术规格

### 支持格式详情

| 格式 | 封面类型 | 清理效果 |

|--------|-------------------------|---------------------------------------|

| MP3 | ID3v2 APIC帧 | 完全移除所有图片帧 |

| FLAC | Vorbis图片块 | 清除metadata中的图片引用 |

| WAV | 不支持 | 仅移除RIFF INFO元数据 |

| AIFF | ID3标签 | 清除ID3标签但保留音频数据 |

### 性能基准

| 文件类型 | 平均处理时间 (1MB文件) |

|----------|------------------------|

| MP3 | 120ms |

| FLAC | 80ms |

| WAV | 40ms |

---

## ❓ 常见问题解答

### Q1: 杀毒软件报告威胁？

这是PyInstaller打包的误报，可通过：

1. 添加杀软白名单

2. 使用源码版验证

3. 检查文件SHA256是否与发布页一致

### Q2: 处理中断怎么办？

程序采用原子操作：

- 成功：生成新文件后替换原文件

- 失败：保留原始文件不变

- 日志中会记录未完成文件路径


---

## 🐞 反馈问题

请按此模板提交Issue：

````markdown

\*\*环境信息\*\*

- 系统版本: [例如 Windows 11 22H2]

- 程序版本: [例如 v1.1]

- 安装方式: [预编译/源码]

\*\*问题描述\*\*

1. 具体操作步骤：

2. 预期结果：

3. 实际结果：

\*\*附加信息\*\*

- 错误截图（如有）：

- 日志文件内容（位于`logs/`目录）：

````

---

### 代码规范

- 遵循PEP 8标准

- 类型注解强制使用

- 提交前运行：

```bash

flake8 src/

mypy src/

pytest tests/

```

---

## ⚖️ 版权声明

本项目采用 [MIT License](LICENSE)，核心条款：

- 允许商用和私有使用

- 须保留版权声明

- 作者不承担任何责任

© 2023 SorakageMeiou - [项目主页](https://github.com/SorakageMeiou/AudioCoverRemover)

```