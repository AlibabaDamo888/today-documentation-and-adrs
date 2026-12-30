# today-documentation-and-adrs

```yaml
skill: documentation-and-adrs
repo: https://github.com/AlibabaDamo888/today-documentation-and-adrs
for: Today (todayai.cn) local skill
category: coding
what: "写决策记录（ADR）和随代码走的文档：记录「为什么这么选」，并发现文档已经跟不上代码的地方。"
use_when:
  - "做了一个架构选择想留个记录"
  - "改了公共 API 或上线新功能要补文档"
  - "怀疑 README / 文档和代码不一致"
not_for:
  - "写营销文案"
  - "自动生成 API 参考全文"
triggers:
  - "记个 ADR"
  - "写一下为什么这么选"
  - "更新下 README"
  - "文档是不是过时了"
skill_path: ~/.today/skills/user/documentation-and-adrs/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-documentation-and-adrs.git ~/.today/skills/user/documentation-and-adrs
commands:
  - "读 references/upstream-skill.md 的完整流程（addyosmani/agent-skills）"
input: "决策说明、代码或要检查的文档"
output: "ADR 文本 / 文档更新 / 漂移清单"
runtime: "纯提示词"
upstream: https://github.com/addyosmani/agent-skills
upstream_stars: "127125"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)（2026-12-28：127125 ★ · MIT · 最近更新 2026-12-23）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-documentation-and-adrs.git ~/.today/skills/user/documentation-and-adrs
```

「把这个决定记成 ADR」或「查下 README 哪些过时了」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)

## 许可证

MIT，见 `LICENSE`。
