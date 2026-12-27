# 交接到新会话｜Handoff

Hand off an in-progress task to a fresh agent session: one status file with only the final plan, with an optional independent read for gaps, approved by you.

对话越聊越长，压缩一次忘一点；开新对话，又得从头讲一遍？handoff 把任务写成一份只含最终方案的文件，复杂任务先让一个不知道来龙去脉的子代理试读、补上缺口，再交给你改定。然后开一个全新会话，只读这一份文件，接着做。

## 什么时候用

- **方案刚定下来**：讨论了一下午，否掉三个方向才选定一个。接下来要动手，但上下文里大半是废案。
- **对话太长了**：已经压缩过一两次，模型开始忘事、重复问、把否掉的方案又提回来。
- **换工具或换 Agent**：Claude Code 做到一半，想换 Codex 接着做，或者交给另一个人的 Agent。
- **隔几天再接着做**：下周回来时，不用翻聊天记录回忆做到哪了。

在旧会话里输入 `/jiaojie`（Codex 里是 `$jiaojie`）。jiaojie 是"交接"的拼音。

它只在你输入命令时运行。交接要改文件、关后台任务，什么时候交接应该由你决定；模型也不知道上下文还剩多少，让它自己判断"快满了"容易在不该停的时候打断工作。这样设置还有一个好处：平时它不占上下文。

## 为什么不直接压缩

我们读了 17 个 AI 编程工具和接口的上下文压缩提示词，包括 Claude Code、Codex、Cursor、Gemini CLI、Factory Droid、Amp、opencode、Kimi Code、Cline、OpenHands 等。来源是各家的开源代码、安装包和官方文档。压缩在工作做到一半时很有用，但用来"换个干净的环境接着做"，有五个绕不开的问题：

1. **摘要记的是经过。** Claude Code 的摘要分九段，其中有"错误与修复"、"问题解决"、"全部用户消息"；Factory Droid 旧版的第一段要求按箭头逐轮记流水账。压缩之后，上下文里还是一半弯路，新方案和旧方案混在一起。
2. **摘要套摘要，一层层丢细节。** opencode 2026 年 9 月专门给摘要模板瘦身，代码注释里写着旧摘要什么都记、"附加上下文"一段越滚越长。Amp 在 2025 年曾经干脆取消压缩，改成开新线程，理由是摘要必然丢信息。
3. **你看不到，也改不了。** 自动压缩在后台发生。Codex 连 OpenAI 官方服务时，压缩结果是加密的，人读不到内容。
4. **写摘要的模型查不出自己的盲点。** 17 家里只有 Gemini CLI 做自检：让同一个模型带着全部历史，再看一遍自己写的摘要。它知道来龙去脉，看不出别人哪里读不懂。
5. **摘要只存在这次对话里。** 会话关了就没了，换个工具更带不走。

## handoff 怎么做

| | 常见的上下文压缩 | handoff |
|---|---|---|
| 写什么 | 对话经过：试过什么、错在哪、谁说过什么 | 最终方案和它的理由 |
| 写在哪 | 对话里的一条摘要 | 任务目录里的文件，换会话、换工具都能读 |
| 谁来检查 | 没人检查，或写摘要的模型自己再看一遍 | 复杂任务由不带上下文的子代理试读，再交给你改定 |
| 结构 | 固定模板，九段、七段 XML | 按任务定，只提醒最容易丢的几项 |
| 磁盘上的草稿 | 不管 | 你确认后，作废的草稿移进 `_archive/` |
| 接着做的地方 | 压缩后的旧会话 | 全新会话，只读这一份文件 |

流程是：

1. 把任务主文件（方案文档、README 一类）更新成只含最终方案的现状版。
2. 多次改口、跨项目或接手成本高时，派一个不带上下文的子代理读这份文件，说出它打算怎么接着做、哪里读不懂、缺什么、哪些段落像修改过程。主会话按反馈补齐。
3. 交给你过目，改到你满意。
4. 本次作废的草稿和临时脚本移进 `_archive/`，不再需要的后台任务关掉，给你一句开场白，比如"读 /path/to/plan.md，接着做。"
5. 你开一个新会话，粘贴这句话。

## 它会提醒写进去的东西

这几项是交接里最容易丢的，多数来自各家压缩提示词里做得好的地方：

- **方案的理由**：接手的模型知道为什么这样做，情况变了才能自己调整，不会只能照抄。
- **用户原话**：Codex 和 Kimi Code 压缩时逐字保留用户消息，Claude Code 要求列出全部用户消息。转述最容易跑偏。
- **验证状态**：Kimi Code 和 Factory Droid 新版都要求区分"验证过"和"只是做了"，不然"测试应该能过"会变成"测试通过"。
- **文件里看不出的状态**：opencode 要求写明改动是否已提交、已推送、已合并；Factory Droid 会单独列出还在跑的后台命令和子代理。
- **会话记录的位置**：Claude Code、Kimi Code、Cursor 压缩后都会告诉模型完整记录在哪，细节丢了可以查回来。
- **开工位置和下一步**：工作目录、分支、环境，以及接下来先做什么。

结构不套模板。Kimi Code 的压缩提示词里写着"不要套固定标题，让结构跟着任务走"；Cursor 的博客说，为摘要训练过的模型，一句"请总结这段对话"就够。强模型不需要九段式。

## 什么时候不用它

- **只剩一两步**：直接做完。
- **正在调试中途、停不下来**：压缩更合适，交接会打断节奏。

## 安装

```bash
npx skills add ruodou233/handoff -g
```

不用 Node 的话：

```bash
git clone https://github.com/ruodou233/handoff.git ~/.claude/skills/jiaojie
```

Codex 克隆到 `~/.agents/skills/jiaojie`。仓库名是 handoff，命令名是 jiaojie，克隆时目录名用 jiaojie。其他 Agent 放进对应的 skill 目录，或者在 prompt 里引用 `SKILL.md` 全文。

冷读这一步要求 Agent 能派子代理，Claude Code 和 Codex 都可以。不支持的话，自己开一个新会话，让它只读这份文件、说出哪里读不懂，效果一样。

## 局限

- 没有跑分。和别家的对比来自阅读压缩提示词原文，不是基准测试。
- 它不替代压缩。工作做到一半、上下文满了的时候，压缩还是更合适；handoff 用在阶段之间。

<!-- skill-support -->
<a id="skill-help"></a>

## 需要帮忙，或想给我提个建议？

我是错误乱码。这个技能免费分享给你。

换到新对话后，你又得从头解释哪件事？告诉我交接时漏了什么就好，不用贴整段聊天。

遇到困难或想提建议，可以[在 GitHub 公开留言](https://github.com/ruodou233/handoff/issues/new)，也欢迎直接提 PR。哪怕只留一句话也行。不用 GitHub 的话，在小红书找「错误乱码」、微信公众号找「能工智人错误乱码」，或在 B 站找「若逗道人」。

不知道怎么写，就跟助手说“帮我把刚才的问题整理成给作者的留言”。先看草稿，删掉隐私再发送。只在聊天里说，我还收不到。

**[查看版本](https://github.com/ruodou233/handoff/tags)** · [更新说明](https://github.com/ruodou233/handoff/releases)　想让助手用时自动检查，可以说“以后用这个技能时，允许检查 GitHub 上的新版”。支持运行 Python 3.9+ 的助手可用技能目录里的 `python3 -I scripts/skill_update.py --online` 读取本仓库的公开版本清单，结果按仓库在本机缓存 24 小时。GitHub 能看到请求来源，脚本不上传对话或本地文件，也不会安装更新。可以说“以后不用提示，也不要检查更新”。
<!-- /skill-support -->

## 相关 Skill 推荐

- [agent-orchestration](https://github.com/ruodou233/agent-orchestration)：复杂任务跑到半夜，你不可能一直盯着。让 Agent 分工跑长任务和批量工作，你只管第二天早上收结果<br>Coordinate AI agents for long-running tasks, parallel work, and overnight workflows.
- [upgrade-audit](https://github.com/ruodou233/upgrade-audit)：把对话里的偏好和踩坑经验沉淀下来，定期检查记忆与 skill，更新过时内容、清理冗余，少教 AI 几遍<br>Review conversation history, agent memory, and skills to identify reusable lessons and propose updates to outdated instructions.

完整目录见 [GitHub 主页](https://github.com/ruodou233)。

## License

MIT
