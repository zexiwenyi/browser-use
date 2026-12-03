# browser-use · 中文使用说明

> 让 AI Agent 操作真实浏览器的开源框架：用自然语言描述任务，由大模型驱动浏览器完成网页自动化，面向开发者与自动化场景。
>
> 来源仓库：https://github.com/zexiwenyi/browser-use ｜ 可见性：公开 ｜ 主分支：main
> 最后同步：2026-06-21 ｜ 文件数：602

## 一、这是什么

`browser-use` 的目标是"让网站对 AI Agent 可用"，用大模型驱动浏览器自动完成在线任务。仓库是官方开源项目的 fork/镜像副本。0.13 版本引入了新的 beta Agent：由 Rust 核心与浏览器 harness 驱动，提供真实浏览器/计算机动作空间、持久化工具和受编码 Agent 启发的恢复循环。典型任务包括表单填写、网购下单、个人助理式信息检索；同时提供 CLI、Claude Code Skill 与云端托管方案。

## 二、核心机制

- **技术路线**：`Python API → Rust core → Browser harness → Web task done`，即 Python 调用层经 Rust 原生核心与浏览器 harness 完成网页任务。
- **双 Agent 入口**：旧版继续用 `from browser_use import Agent`；新版 Rust 驱动的 beta Agent 用 `from browser_use.beta import Agent`，可搭配 `ChatBrowserUse`、`ChatOpenAI`、`ChatAnthropic`。
- **模型支持**：`ChatBrowserUse` 针对浏览器自动化优化，接受带 provider 前缀的模型 id（如 `anthropic/claude-sonnet-4-6`、`openai/gpt-5.5`、`google/gemini-3-pro`），单一 `BROWSER_USE_API_KEY` 可调用多家模型。
- **浏览器约束**：通过 `BrowserProfile` 配置 `headless`、`allowed_domains` 等，限制 Agent 可访问的域并控制是否显示界面。
- **命令行工具**：`browser-use` CLI 保持浏览器在命令之间持续运行，支持 open/state/click/type/screenshot/close 等命令，便于快速迭代。
- **开源与云分工**：开源版适合自定义工具与深度集成；云端版提供更强的复杂任务能力、隐身与代理轮换、验证码处理、1000+ 集成与持久化文件系统/记忆。
- **基准评测**：官方在 100 个真实浏览器任务上做基准，结果开源在 `browser-use/benchmark`。

## 三、目录结构

```
browser-use/
├── .github/            # GitHub 工作流与模板
├── bin/                # 命令行入口相关
├── browser_use/        # 核心库代码（beta Agent、CLI、skill_cli 等）
├── docker/             # 容器化部署配置
├── examples/           # 使用示例（含 use-cases 用例）
├── skills/             # Claude Code Skill 定义
├── static/             # 文档静态资源与基准图
├── tests/              # 测试代码
├── AGENTS.md           # 面向编码 Agent 的指引（docs.browser-use.com/llms-full.txt）
├── CLAUDE.md           # Claude Code 项目说明
├── Dockerfile          # 容器镜像构建
├── pyproject.toml      # 项目与依赖定义
└── .env.example        # 环境变量示例
```

## 四、快速开始

### 安装（需 Python >= 3.11）

```bash
uv add "browser-use[core]"
# or: pip install "browser-use[core]"
browser
```

`[core]` 扩展会安装对应平台的原生 Browser Use 运行时。

### 配置密钥（可选）

```
# .env
BROWSER_USE_API_KEY=your-key
# GOOGLE_API_KEY=your-key
# ANTHROPIC_API_KEY=your-key
```

### 运行第一个 Agent

```python
from browser_use.beta import Agent, BrowserProfile, ChatBrowserUse
# from browser_use.beta import ChatOpenAI  # ChatOpenAI(model='gpt-5.5')
# from browser_use.beta import ChatAnthropic  # ChatAnthropic(model='claude-opus-4-8')
import asyncio

async def main():
    agent = Agent(
        task="Find the number of stars of the browser-use repo",
        llm=ChatBrowserUse(model='openai/gpt-5.5'),
        browser_profile=BrowserProfile(
            headless=False,
            allowed_domains=["*.github.com"],
        ),
    )
    history = await agent.run()
    print(history.final_result())

if __name__ == "__main__":
    asyncio.run(main())
```

### CLI 用法

```bash
browser-use open https://example.com    # 打开页面
browser-use state                       # 查看可点击元素
browser-use click 5                     # 按索引点击
browser-use type "Hello"                # 输入文本
browser-use screenshot page.png         # 截图
browser-use close                       # 关闭浏览器
```

### 安装 Claude Code Skill

```bash
mkdir -p ~/.claude/skills/browser-use
curl -o ~/.claude/skills/browser-use/SKILL.md \
  https://raw.githubusercontent.com/browser-use/browser-use/main/skills/browser-use/SKILL.md
```

## 五、注意事项

- **上游关系**：本仓库为 fork/镜像，上游为 `browser-use/browser-use`（https://github.com/browser-use/browser-use）；若使用云端能力，相关服务与文档亦以上游为准。
- **Python 版本**：新版 beta Agent 需 Python >= 3.11；旧版 `from browser_use import Agent` 仍可用，两套 API 不要混用。
- **密钥与费用**：`ChatBrowserUse` 需 `BROWSER_USE_API_KEY`；也可自带 OpenAI/Anthropic/Google Key。 Agent 自主操作网页可能产生 API 与云端浏览器费用，注意额度控制。
- **合规与安全**：浏览器自动化应遵守目标网站服务条款与 robots 规则，勿用于绕过访问控制或批量滥用；`allowed_domains` 可限制访问范围。
- **文档完整性**：原 README 约 13 KB，含大量徽章、图片与 FAQ；本说明基于 LLM/Human Quickstart、CLI、Demos 与 FAQ 章节提炼，完整 API 请查阅官方文档。

## 六、相关链接

- 原仓库：https://github.com/zexiwenyi/browser-use
- 上游项目：https://github.com/browser-use/browser-use
- 官方文档：https://docs.browser-use.com
- 基准项目：https://github.com/browser-use/benchmark
