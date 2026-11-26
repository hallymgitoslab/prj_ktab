# KTab

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)

English | [한국어](README.ko.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md)

## Overview

KTab is an HTML table preprocessing and serialization project designed for retrieval-augmented generation (RAG), table question answering (Table QA), and document intelligence.

The project focuses on retaining meaningful relationships in complex tabular data while providing text representations suitable for language models and retrieval systems. Its preprocessing engine is deterministic and does not require large language model inference or external AI services.

## Key features

- Support for simple and complex HTML tables, including merged cells, hierarchical headers, and nested tables.
- Structure-aware Fullpath and Compact serialization modes.
- Rule-based preprocessing independent of specific retrievers and language models.
- A lightweight Python implementation and a FastAPI interface.

## Implementation

| Language / framework | Component |
| --- | --- |
| Python | Core HTML table preprocessing and serialization engine |
| FastAPI (Python) | REST API interface for table preprocessing |

KTab is an ongoing research and development project. This repository currently provides a project introduction.

## License

KTab is released under the [Apache License, Version 2.0](LICENSE).
