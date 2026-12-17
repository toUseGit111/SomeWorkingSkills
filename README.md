# SomeWorkingSkills

工作中用到的 Claude Code skill 集合,长期维护。每个 skill 一个目录,clone 后软链或复制到 `~/.claude/skills/` 即可使用。

## Skill 清单

| Skill | 用途 | 触发方式 | 最近更新 |
|---|---|---|---|
| [doc-reviewer](doc-reviewer/) | 评审需求分析 / 设计方案 / 测试用例 / 接口文档。先对照指定分支的基线代码和线上场景判断需求是否合理,再按主线与范围、结构与表达、逻辑闭环、可实现性四层检查。问题按根因合并,按「不修会出什么错」定级;结论只看 P0/P1 剩余数,通过条件是 P0 = 0 且 P1 全部有处置 | 「评审 <路径>」「对这份设计方案做评审,基线 dev」 | 2026-12-17 |

## 目录约定

```
<skill名>/
├── SKILL.md          # 入口:frontmatter(name / description)+ 流程 + 规则
└── references/       # 按需加载的清单、标准形态、评分与迭代细则
```

- `SKILL.md` 只写路由与边界,细节放 `references/`,用到时再加载
- 新增 skill 按同样结构放一个子目录,并在上表登记

## 本地安装

```bash
git clone git@github.com:toUseGit111/SomeWorkingSkills.git
ln -s "$PWD/SomeWorkingSkills/doc-reviewer" ~/.claude/skills/doc-reviewer
```

软链方式下更新仓库即生效;也可以直接把目录复制到 `~/.claude/skills/` 下。
