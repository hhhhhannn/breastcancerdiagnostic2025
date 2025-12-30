# Breast Cancer Diagnostic Classification (2025)

## 项目简介
本项目基于 UCI Breast Cancer Wisconsin (Diagnostic) 数据集，构建并比较多种监督学习分类模型，
包括逻辑回归（Logistic Regression）、随机森林（Random Forest）和支持向量机（Support Vector Machine），
用于乳腺癌良恶性诊断问题。通过统一的数据预处理流程、模型调参与多指标评估，对不同算法的分类性能进行系统分析。

## 数据集说明
- 数据来源：UCI Machine Learning Repository  
  Breast Cancer Wisconsin (Diagnostic) Dataset  
  https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic)
- 数据文件：`wdbc.data`
- 样本数量：569
- 特征数量：30（肿瘤形态学特征）
- 目标变量：
  - 1：恶性（Malignant）
  - 0：良性（Benign）

## 项目文件说明
- `code.ipynb`  
  包含完整的数据读取、预处理、建模、调参及模型评估流程，涵盖逻辑回归、随机森林和支持向量机三种模型。
- `wdbc.data`  
  原始乳腺癌诊断数据文件。
- `requirements.txt`  
  项目所需 Python 依赖包及其版本信息。
- `README.md`  
  项目说明与复现指南。

## 运行环境
- Python 版本：Python 3.9+（建议 3.10）
- 操作系统：Windows / macOS / Linux 均可

## 主要依赖包
- numpy
- pandas
- scikit-learn
- statsmodels
- matplotlib
- seaborn

可通过以下命令一次性安装依赖：
```bash
pip install -r requirements.txt
