# KTab

[English](README.md) | [한국어](README.ko.md) | [日本語](README.ja.md) | 简体中文

## 项目简介

KTab 是一个面向检索增强生成（RAG）、表格问答（Table QA）和文档智能的HTML 表格预处理与序列化项目。

本项目旨在保留复杂表格数据中的结构关系和上下文，并提供适用于检索系统与语言模型的文本表示。预处理引擎采用确定性方法，无需大语言模型推理或外部 AI 服务。

## 主要特性

- 支持包含合并单元格、层级表头和嵌套表格的 HTML 表格。
- 提供考虑表格结构的 Fullpath 与 Compact 序列化模式。
- 基于规则的预处理，不依赖特定检索模型或语言模型。
- 轻量级 Python 实现及 FastAPI 接口。

## 实现

| 语言 / 框架 | 组件 |
| --- | --- |
| Python | HTML 表格预处理与序列化核心引擎 |
| FastAPI (Python) | 表格预处理 REST API |

KTab 是一个持续研究和开发中的项目。本仓库目前提供项目简介。

## 许可证

KTab 基于 [Apache License 2.0](LICENSE) 发布。
