# paper-gap-finder · 从论文里找选题

把论文放在一起读，找出它们还没分清的两种解释，再去查谁已经做过相同的比较。适合准备组会、开题和综述。只含指令与阅读练习，需在 Codex 等支持 Skill 的工具中使用。

**[下载 paper-gap-finder.zip](https://github.com/QXLY-Scholar-AI/paper-gap-finder/releases/download/v1.0.0/paper-gap-finder.zip)**　·　[查看选题练习](references/example.md)　·　[阅读完整规则](SKILL.md)

## 安装

解压后，把含有 SKILL.md 的 paper-gap-finder 文件夹放到研究项目的 .agents/skills/ 下。最终路径应为 `.agents/skills/paper-gap-finder/SKILL.md`。在 Codex 中打开研究项目，输入 `$paper-gap-finder` 选择技能。若未出现，检查有无多套一层目录，再重启 Codex。也可以直接指定读取该路径下的 SKILL.md。

## 先用自带的五篇论文笔记

```text
用 $paper-gap-finder 做离线练习。读技能内的 references/example.md，先比较 P1–P3，再用 P4、P5 排查重复。列出应删的创新点、仍可追问的问题，以及能让我们放弃它的证据。不要联网。
```

## 换成自己的题目

```text
请用 $paper-gap-finder 读项目内“文献”目录。我的问题是【填写】，可用数据和时间是【填写】。在允许访问的公开来源反查最相近工作，分开记录已检索与待查。把文献对照、候选去留、检索记录和一页构想保存到“选题结果”。如果证据不支持，请指出应暂停的原因。
```

只有方向也可以直接请它找起始论文。联网检索依赖当前环境与访问权限。核对原文、公开版本和数据库记录后再决定是否立题。没有证据支持时允许不推荐任何题目。请勿上传无权分享的稿件或个人数据。

[Codex 本地 Skill 目录说明](https://learn.chatgpt.com/docs/build-skills)