---
id: goal-and-requirements
type: goal-and-requirements
title: GitHub 个人主页仓库目标与需求
status: confirmed
---

# 目标与需求

GitHub profile README 仓库：中英双语自我介绍主页，动态区块由 GitHub Actions 自动刷新。

## 定位
桌面运维 · 计算机科学爱好者 · CSGO 玩家；文案诚实、运维/折腾向，不堆砌虚假技术栈。

## 需求
- README 中英双语，每个区块中文在前、英文在后。
- 动态区块（RECENT_REPOS / RECENT_ACTIVITY）只取 GitHub 公开 API 数据，由 Actions 每日刷新，人工编辑不动标记内内容。
- CI 校验 README 标记成对与 workflow YAML 合法性。

## 长期维护规则（2026-12-22 起生效）
- **每周更新自我介绍**：核对 README.md 的「关于我 / 技能与工具 / 联系我」静态文案是否与用户当前状态一致。
- **实事求是**：有过时内容才改，改完提交推送；无变化则只报告"无需更新"，不为改而改。
- 每周核对时不动两个动态区块。
