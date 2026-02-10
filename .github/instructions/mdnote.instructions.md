---
description: 'Copilot instructions in the repository.'
applyTo: '**/*.md, **/*.h, **/*.c'
---

# Calling Relationships
当我需要分析生成"调用关系"/"调用链"时，使用 calling-relationships skill 输出 Mermaid。

# Generate note
- 当我需要把内容生成到x.md笔记文件时，除非我特别说明“选中区域”，否则请尽量把同目录下的x.c和x.h文件（如果存在）全部包含到分析的上下文。
- 当我要"分析整个工程"的时候，上下文必须包含根目录下的所有.c文件和include下的所有.h文件。其他目录下的文件视情况包含。


# For Ask
当我在Ask模式使用"In short"开头时，请把回答控制在200字以内，结论先行。