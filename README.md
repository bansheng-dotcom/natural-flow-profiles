# Natural Flow Profiles

Richard「自然流」技能与个人训练档案的私有仓库。

## 目录结构

| 路径 | 内容 |
|------|------|
| `skill/` | 技能本体：`SKILL.md`、模块、协议、参考资料、脚本、48 周训练库 |
| `Richard/` | 用户档案：用户元数据、训练评估、学习进度、复盘、计划、每个女生一个文件夹（`profile.md` + `state.md`）、个人趋势与会话记录 |

## 运行方式

- 数据根就是本仓库：`RICHARD_FLOW_ROOT=D:\Richard-flow\Richard`
- 用户代号：`Richard`（`current-user.json` 为本机配置，不入库）
- 技能入口：`skill/SKILL.md`；命令行：`skill/scripts/Richard.ps1`
- 训练库：`skill/training/`（4 阶段 × 12 周 = 48 周，336 个每日包）
- 用户档案：`Richard/`（训练、复盘、状态、对象档案）
- 读写都走仓库：读取前 `git pull`，写入后自动 `commit` + `push`；云端是唯一权威版本
