# Claude Code 配置管理

> 统一管理多个开发项目的 Claude Code 配置，支持不同编程语言和项目类型

## 简介

当你同时开发多个使用不同编程语言的项目时，每个项目可能需要不同的 Claude Code 配置。本项目提供了一套结构化的配置管理方案，帮助你：

- **统一管理** `settings.json` 配置文件
- **规范编写** `CLAUDE.md` 上下文文件
- **快速复用** 针对不同语言的配置模板

## 目录结构

```
claude-code-config/
├── README.md
└── configs/               # 配置文件（既是模板也是实际配置）
    ├── global/            # 全局配置
    │   ├── CLAUDE.md
    │   └── settings.json
    ├── java/              # Java 项目配置
    │   ├── CLAUDE.md
    │   └── settings.json
    ├── javascript/        # JavaScript/TypeScript 配置
    │   ├── CLAUDE.md
    │   └── settings.json
    └── python/            # Python 项目配置
        ├── CLAUDE.md
        └── settings.json
```