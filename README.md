# today-task-observer

```yaml
skill: task-observer
repo: https://github.com/AlibabaDamo888/today-task-observer
for: Today (todayai.cn) local skill
category: workflow
what: "每次多步任务里的纠正、重复做法、判断，先落成结构化的观察（编号、出处、类型），不立刻改技能；同一主题积累后走批准再改。"
use_when:
  - "任务中用户纠正了做法，想把这条留下"
  - "发现同一个重活的第 N 次"
  - "想给现有技能攒改动提案（先暂存后批）"
not_for:
  - "直接改 SKILL.md（要走批准）"
  - "记流水账日记"
triggers:
  - "记一下这个纠正"
  - "把这条写成观察"
  - "观察日志"
  - "task observer"
  - "改技能提案"
skill_path: ~/.today/skills/user/task-observer/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-task-observer.git ~/.today/skills/user/task-observer
commands:
  - "bash scripts/new-observation.sh <slug> [工作区]"
  - "python3 scripts/validate-skill-bundle.py --help"
input: "一条纠正 / 重复做法 / 判断（带出现位置与原文）"
output: "观察条目文件（带 id、日期、出处、状态）+ 可选的暂存补丁"
runtime: "bash + Python 3（纯标准库）"
upstream: https://github.com/rebelytics/one-skill-to-rule-them-all
upstream_stars: "4,286"
upstream_license: CC-BY-4.0
license: CC-BY-4.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all)（2026-12-28：4,286 ★ · CC-BY-4.0）。

上游是「观察 → 证据 → 暂存补丁 → 批准 → 改技能」的一整套流程。它在 Claude Code 里靠 hook 自动触发，Today 里**手动触发**：说「记一条观察」即可。脚本读写的目录由 `TASK_OBSERVER_WORKSPACE` 或参数指定，默认工作区下 `skill-observations/`。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-task-observer.git ~/.today/skills/user/task-observer
```

装好后说「记一条观察：以后做预算表先问币种」，会写一条带日期和出处的观察。

## 实测（2026-12-28，Today Linux 沙箱）

`bash scripts/bin-check.sh` 输出用法（可跑）；`python3 scripts/validate-skill-bundle.py --help` 可跑；`--selftest` 在本沙箱超时（60 秒未跑完，仅见前段 ok 输出）。其余脚本随仓。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/
scripts/
  add-evidence.sh
  bin-check.sh
  diff-staged.sh
  extend-observation.sh
  migrate-log.py
  new-observation.sh
  readback-issue.py
  session-start-scan.sh
  set-fields.sh
  skill-load.sh
  stage-patch.sh
  validate-skill-bundle.py
```

## 致谢

- 上游：[rebelytics/one-skill-to-rule-them-all](https://github.com/rebelytics/one-skill-to-rule-them-all)

## 许可证

CC-BY-4.0，见 `LICENSE`。
