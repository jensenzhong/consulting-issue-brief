# consulting-issue-brief skill

[English](README.md) | **简体中文**

## 职场整理工具

同一份会议记录可以有两种用法。先看你想拿到什么成品。

| 你想知道什么 | 调用哪个 skill | 输出内容 |
| --- | --- | --- |
| 会上定了什么，谁来跟进？ | [`$meeting-review-minutes`](skills/meeting-review-minutes/SKILL.md) | 专题纪要、待决事项、责任分工与期限 |
| 工作卡在哪，影响了谁？ | [`$consulting-issue-brief`](skills/consulting-issue-brief/SKILL.md) | 合并重复问题，逐条写清场景、依据与影响 |

## 直接复制使用

> $meeting-review-minutes 把会议转写整理成给项目组看的纪要。区分建议和决定，未明确的截止时间标为待确认。

> $consulting-issue-brief 把访谈和周报中的重复问题合并，以项目组的口吻写给部门负责人，说明具体场景和影响。

> 先用 $meeting-review-minutes 做会议复盘，再用 $consulting-issue-brief 提取问题清单。分成两份脱敏文档，用专题编号互相对照。

[查看虚构会议示例](skills/meeting-review-minutes/references/layout-example.md) · [查看虚构问题示例](skills/consulting-issue-brief/references/item-template.md)

## 单独安装或一起安装

下载仓库，把 `skills/` 下需要的子文件夹分别复制到工具的技能目录。保留各自的目录名、`SKILL.md` 和 `references/`。旧版从仓库根目录安装的用户，今后请使用 `skills/consulting-issue-brief/` 更新原有副本，避免重复安装。

上面的示例使用 Codex 调用语法。Claude Code、Muse、DeepSeek Harness、OpenClaw 等工具请按各自支持的方式调用。只能上传文件时，可附上对应的指令和参考文件，并说明想要的成品。

## 问题整理参考

**✨ 被领导疯狂夸夸的「问题整理 Skill」——把零散材料变成清晰、详细的问题清单。**

将问题清单、访谈和会议记录、文档、周报等材料梳理归类，写成有背景、有场景、有依据的问题清单，方便指定读者理解和使用。

- [`SKILL.md`](skills/consulting-issue-brief/SKILL.md)：读者定位、整理方法和交付要求。
- [`references/item-template.md`](skills/consulting-issue-brief/references/item-template.md)：虚构的家电制造问题条目示例。
- [`references/typography.md`](skills/consulting-issue-brief/references/typography.md)：可按需采用的 Word 排版参考。
- [`references/flowchart-template.md`](skills/consulting-issue-brief/references/flowchart-template.md)：可选流程图指南，附占位图、JSON 模板和 Python 绘图脚本（需 Pillow 和授权字体）。
- [`LICENSE`](LICENSE)：MIT 许可证。

## 发布与隐私

不要将客户访谈、录音、周报、台账、成稿、企业标识或其他未获授权的材料提交到公开仓库。`.gitignore` 只能减少误提交，不能识别所有敏感信息；提交前仍需检查文件内容、暂存区和 Git 历史。示例应使用虚构数据。

## 许可证

[MIT License](LICENSE)。
