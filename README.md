# sentiment-analysis · 中文情感分析

> ALBERT、TextCNN 与 emoji 的多方法中文情感分析

## 简介
中文情感分析研究项目：包含 ALBERT、TextCNN、emoji 情感等多种方法的训练与评估代码。

## 功能与内容
- ALBERT 情感分类
- TextCNN 基线
- emoji 情感分析变体

## 技术栈
Python、PyTorch、Transformers

## 目录结构
```text
sentiment-analysis/
├── imgs/
├── sentiment_analysis_albert/
├── sentiment_analysis_albert_emoji/
├── sentiment_analysis_bayes/
├── sentiment_analysis_dict/
├── .gitignore
├── README.md
```

## 运行说明
各子目录按 requirements.txt 安装依赖后运行

## 备注
已剔除 zip 压缩包、模型权重与数据集。
本仓库由本地项目整理后上传：已剔除 node_modules、虚拟环境、构建产物、模型权重、数据库等大文件，敏感配置（.env、API Key、口令）已移除或脱敏。
