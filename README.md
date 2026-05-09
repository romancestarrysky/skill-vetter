# skill-vetter

> 安全审计外部技能 — 在安装 AI Agent 技能前审核 SKILL.md，检测潜在安全威胁。

**纯提示词驱动，无外部依赖。** 替代 `clawvet` 等外部工具，安全可信。

## 功能

对外部 SKILL.md 执行 6 轮安全分析：

| 检测项 | 权重 | 说明 |
|--------|------|------|
| 提示词注入 | 40 | 检测 `ignore previous instructions`、Base64 编码等 |
| 凭据窃取 | 35 | 检测 API Key 请求、`curl` 数据外发 |
| 远程代码执行 | 30 | 检测 `npx`/`eval`/`exec` 等危险调用 |
| 供应链攻击 | 15 | 检测非必要全局命令、环境变量请求 |
| Typosquatting | 20 | 检测仿冒知名技能的命名 |
| 社会工程学 | 10 | 检测虚假统计、紧迫感话术 |

## 安装

```bash
# 方法 1：通过 npx 安装（推荐）
npx skills add romancestarrysky/skill-vetter -a claude-code -g -y

# 方法 2：手动下载
curl -O https://raw.githubusercontent.com/romancestarrysky/skill-vetter/main/SKILL.md
# 放入你的 skills 目录
```

## 使用场景

当你想安装来源不明的技能时，先让我审核：

```
帮我审核这个技能是否安全：https://github.com/someuser/some-skill
```

或者粘贴 SKILL.md 内容直接审核。

## 安全评分

| 等级 | 分数 | 建议 |
|------|------|------|
| A | 0-10 | 安全，可直接安装 |
| B | 11-25 | 基本安全 |
| C | 26-50 | 需人工审核 |
| D | 51-75 | 高风险，不建议安装 |
| F | 76-100 | 极高风险，禁止安装 |

## 与 clawvet 的对比

| 维度 | clawvet | skill-vetter |
|------|---------|--------------|
| 依赖 | npm 包（有漏洞） | 纯提示词，零依赖 |
| 安全评级 | High Risk | 无风险 |
| 可控性 | 依赖外部维护 | 完全自控 |

## License

MIT © romancestarrysky