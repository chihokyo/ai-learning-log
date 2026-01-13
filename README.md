# ai-learning-log

这个仓库主要用于我从 2026 年开始学习 AI 新建
主要是记录一下学习 AI 的进度，学习心得，和一些资源。

## 本人环境介绍

- 有前端基础 +后端基础
- 日常参与开发工作

## 具体文件结构

```
ai-learning-log/
├─ README.md
├─ docs/
│  ├─ 00_meta/
│  ├─ 01_journal/     # 目前只有这里，也只会更新这里
│  ├─ 02_notes/
│  ├─ 03_resources/
│  └─ 04_reflections/
├─ labs/
├─ datasets/
├─ assets/
└─ scripts/
```

详细的文件结构如下，省的自己忘记了。

```
ai-learning-log/
├─ README.md
├─ docs/                      # 主要写作区（Markdown）
│  ├─ 00_meta/                # 写作规范、模板、索引
│  │  ├─ templates/
│  │  │  ├─ monthly.md
│  │  └─ glossary.md          # 术语表（中英日对照可放这里）
│  │  └─ conventions.md       # 写作规范等等
│  ├─ 01_journal/             # ⭐️现在每天只写这里⭐️
│  │  ├─ monthly/
│  │     └─ 2026-01.md
│  ├─ 02_notes/               # 主题笔记（沉淀复用）
│  │  ├─ fundamentals/        # 概念：监督/无监督、loss、优化等
│  │  ├─ llm/                 # LLM、token、attention、prompt等
│  │  ├─ rag/                 # RAG、向量库、评估、检索策略
│  │  ├─ training/            # fine-tuning、LoRA、数据处理
│  │  ├─ evaluation/          # 指标、A/B、离线评测、rubric
│  │  └─ tooling/             # LangChain/Dify/HF/ruff/uv等工具笔记
│  ├─ 03_resources/           # 资料索引（不建议大量搬运原文）
│  │  ├─ courses.md           # 课程链接+你看过的进度
│  │  ├─ papers.md            # 论文清单+一句话结论
│  │  └─ bookmarks.md         # 文章/视频收藏夹
│  └─ 04_reflections/         # 感悟/观点/复盘（更偏随笔）
│     ├─ 2026/
│     └─ topics/
├─ labs/                      # 可运行的实验代码（项目化）
│  ├─ 00_setup/               # 环境/依赖说明
│  ├─ 01_python-refresh/
│  ├─ 02_embeddings-rag/
│  ├─ 03_finetune-lora/
│  └─ 04_eval-playground/
├─ datasets/                  # 小样本/合成数据（注意不要放隐私与大文件）
│  └─ README.md
├─ assets/                    # 图片、流程图、截图等
│  ├─ images/
│  └─ diagrams/
├─ scripts/                   # 通用脚本（例如生成周报索引）
├─ .gitignore
└─ LICENSE
```
