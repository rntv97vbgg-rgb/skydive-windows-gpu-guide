# ChatGPT Skydive Windows Fix Guide — Can't connect or load saved tasks?

[English](#english) · [中文](#中文) · [English-only Markdown](Skydive-Windows-EN.md) · [Codex skill](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/tree/main/.agents/skills/skydive-windows) · [Ask a public question][ask-en] · [公开提问][ask-zh]

## English

**I saw both errors on the same laptop, one after the other.** When saved tasks finally loaded, I still couldn't get Skydive to control the computer. The wording next to **Retry** told me which problem I was testing.

**ChatGPT Skydive not working on Windows?** If chat works but Skydive cannot control your computer, start with the message next to **Retry**. You don't need to know which graphics card you have.

### Check the message beside Retry

| Message | When I saw it | What worked on my laptop |
| --- | --- | --- |
| `Couldn't load saved tasks` | Opening the task list | I backed up and narrowed an overly broad Windows permission, then clicked Retry. |
| `Couldn't connect to Skydive` | Submitting a computer-control task | I matched the app graphics preferences to the GPU driving the built-in screen, then reopened both apps. |

### 1. Saved tasks wouldn't load

**First try the latest available app update, reopen the app and click Retry.** The [reporter of #69243](https://github.com/openai/codex/issues/69243#issuecomment-7867760396) restored their original permissions before testing `26.1215.5372.0` and could load tasks on that build. I haven't repeated that rollback on my own machine.

**Still seeing `Couldn't load saved tasks`?** Open Codex on the affected Windows PC, start a new chat and paste the entire block below. No skill installation is needed. If the message changed to `Couldn't connect to Skydive`, skip to section 2.

```text
Skydive on Windows says "Couldn't load saved tasks". Please do a read-only check.
Locate the task storage folder using local evidence. If you cannot verify the location or lack access, stop and tell me what you couldn't check.
Inspect only the permissions on that folder and its parent folders. Does Everyone have Full control? If so, where does it come from?
Don't open tasks, change permissions, delete files or request elevation.
Explain the result in plain English, hide my username and suggest one safe next step. Stop there.
```

**How to read the result:** If Codex finds no match or can't check, leave permissions alone. A match is only a clue. Ask an administrator to verify it and back up the original permissions before considering changes.

**What happened on my laptop**  
On my earlier build, an `Everyone` entry granted **Full control** along the path to Skydive's task storage. After backing up the original permissions, I reduced that existing entry to **Modify** on five directories along that path and kept access for my account, SYSTEM and Administrators. I clicked **Retry** and the saved-tasks warning disappeared. I didn't delete the database. Don't add an Everyone entry or grant Modify to reproduce this.

That was specific to my Windows profile. If updating doesn't help, ask an administrator to inspect the effective permissions and inheritance first. The presence of `Everyone` alone proves nothing. Don't reset profile permissions, apply recursive changes or delete task data. **If this is your only error, stop here.** The GPU test and Codex skill below address the second error.

### 2. Skydive couldn't connect

Chat still worked. Changing network settings hadn't cleared this error. My built-in display was connected to AMD integrated graphics while Skydive ran on NVIDIA. Setting a preference for `Skydive.exe` alone didn't move it. I selected **Power saving (AMD)** for ChatGPT and Skydive, including their packaged app IDs, then fully quit and reopened both.

On `26.1215.5372.0`, Skydive opened Notepad and typed `7359`. Returning to default GPU selection brought the error back. I changed several preferences together, so I can't say that every one was required.

**Try that Notepad task before changing anything.** If Skydive already performs it, there's nothing to fix. The steps below are for a laptop using its built-in screen only. Other failures can look identical.

### Free checks for the connection error

- **Have Codex?** Paste the [read-only check](#1-check-without-changing-settings) below. No installation needed.
- **Prefer to do it yourself?** [Test one change at a time](#2-test-one-change-at-a-time) and keep the rollback steps handy.
- **Want to reuse the check?** Review the [English Codex skill](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/tree/main/.agents/skills/skydive-windows) and use the two prompts below.
- **Still stuck after the free check?** [Ask a public question][ask-en] for free. Optional one-on-one text guidance is US$9.90 for one Windows PC, up to 20 minutes. Please keep personal and payment details out of public issues.

### Use the Codex skill

In Codex, ask the built-in installer to install the skill from this repository.

```text
$skill-installer Install the skill from https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/tree/main/.agents/skills/skydive-windows
```

If the skill doesn't appear, restart Codex. Then ask it to check your own Windows laptop.

```text
$skydive-windows Check why Skydive won't connect. Start read-only. Show me which GPU drives the internal screen and which one Skydive uses. Ask before changing anything.
```

The skill contains instructions and a suggested prompt. It can guide you through a reversible test. It has no installer executable and needs no account credentials for diagnosis. [How Codex discovers skills](https://developers.openai.com/codex/skills/)

This guide assumes an available Skydive feature, remaining usage allowance and a single built-in display. It doesn't cover external or virtual displays, multiple monitors or remote desktop sessions. Leave your displays and drivers enabled.

### 1. Check without changing settings

Search Windows Settings for **Advanced display** and identify the GPU connected to your internal panel. In Task Manager, show the **GPU engine** column under **Details**. While submitting a task, check `Skydive.exe` and the ChatGPT graphics processes. Map the GPU numbers to names on the **Performance** tab. An empty reading while a process is idle is inconclusive.

If you use Codex with access to your own PC, you can paste this prompt.

```text
Skydive shows "Couldn't connect to Skydive" after I submit a task on Windows. Start with a read-only check.
1. Verify the app version, packaged app ID and active display layout.
2. While I reproduce the error, identify the built-in display's GPU, the GPU Windows labels Power saving, and the GPUs actually used by Skydive.exe and ChatGPT's graphics processes. Distinguish runtime evidence from preferences.
3. Compare the preferences for the Skydive.exe path and the packaged app ID. GPU numbers, memory usage or saved preferences alone are insufficient.
4. Report the evidence, unknowns, smallest reversible change and exact rollback steps. Stop for confirmation before changing anything.
Do not open task or chat content, read credentials, download scripts, upload logs, end processes, or change networking, permissions, drivers or displays.
```

### 2. Test one change at a time

Proceed only if the built-in display runs on the integrated GPU, Skydive actually runs on the discrete GPU, and **Power saving** identifies that same integrated GPU. Stop if the adapters already match, you can't confirm them, or you can't restore the previous configuration.

1. **Save your work.** Record the app version and the exact prior preference for each app you plan to test, including whether a custom preference existed.
2. **Try Skydive alone first.** Search Windows Settings for **Graphics settings**. If you can select Skydive separately, open **Options**, select the GPU driving the built-in display and save.
3. **Check the app identity.** A Store app can have different preferences for the executable path and packaged app ID. Mine was `OpenAI.Codex_2p2nqsd0c76g0!Skydive`. If only the executable is listed, or the runtime GPU did not change, verify your local package manifest before proceeding.
4. **Reopen and verify.** Fully quit the affected apps, including tray instances, then reopen ChatGPT and launch Skydive. Check the runtime GPU again. Hide private windows and give **Skydive itself** the task “Open Notepad, type 7359, and don't save.” Only count success if Skydive performs the task.
5. **Roll back** if the test fails or you don't want to keep the change. Restore each previous setting. Remove only entries you created. If the package was updated or someone else changed a value, stop and check first. Reopen and verify. The system default might differ from your original setting.

If the UI only lists the executable, this optional second prompt asks Codex for a targeted plan.

```text
Verify the actual Skydive packaged app ID in the current user's installed package manifest. Show a plan to back up, change, retest and restore only that ID. Wait for my explicit approval before writing.
Proceed only if all GPU conditions above hold. In the current user's DirectX UserGpuPreferences, back up that value's existence, type and full original data locally and verify the backup. Preserve unrelated fields. Set only GpuPreference to 1 for that ID. Do not overwrite unknown formats or change other apps. If no value existed, remove only the new value on rollback. Stop on conflicts, backup failure, uncertain package identity or insufficient permissions.
Verify the write and give me retest and rollback steps for after restart. Leave the Notepad test to me.
```

### FAQ

**Why does Skydive say “Couldn't connect to Skydive” when ChatGPT works?**

Chat and computer control can fail independently. For a quick check, ask Skydive to open Notepad and type four digits without saving. If it only replies in chat, the control test hasn't passed. A connection error alone doesn't identify the cause.

**What if the Skydive Windows connection failed after an update?**

Record the app version and the exact message. If the task list opens but sending a command fails, use the connection checks above. If saved tasks won't load, start with section 1 and leave graphics settings alone.

**Is this a Windows 11 fix?**

I tested Windows 10. On Windows 11, use the read-only checks first and compare your setup before considering changes. I haven't verified the workaround there.

### What I tested

Windows 10 build 19045, Ryzen 9 5900HX with AMD Radeon graphics, RTX 3060 Laptop GPU and the built-in panel.

| Client package | Result on the same laptop |
| --- | --- |
| `26.1215.4371.0` | Changing the Skydive.exe preference alone didn't help. Control worked after I changed several app preferences and reopened the apps. |
| `26.1215.5372.0` | The adjusted configuration passed the Notepad test. Returning to default GPU selection reproduced the connection error. |

I changed both executable preferences, the package family preference and both app ID preferences together. I didn't isolate each of the five entries. Other users reported success with the Skydive app ID alone, which is why I suggest testing that smaller change first. The experiment doesn't identify the exact stage that failed inside Skydive.

To share results, include only your OS and app versions, display setup, observed GPU changes and Notepad outcome. Omit account details, full paths, chat history and raw logs.

This is my first open-source project on GitHub. If you tried the check, a short report of what worked or failed will help others decide whether it fits their setup.

## 中文

### Windows 版 ChatGPT 能聊天，Skydive 却无法控制电脑？

遇到连接失败、连不上 Skydive 或任务加载失败，先看重试按钮旁的提示。不用先弄清电脑有几块显卡。

**我的电脑先后出现了两种报错。** 任务列表恢复后，提交控制指令又报错了。排查时先看 **Retry** 左边的英文。

### 先看 Retry 左边的英文

| 屏幕上的提示 | 我在什么时候看到 | 我这台电脑上有效的处理 |
| --- | --- | --- |
| `Couldn't load saved tasks` | 打开已保存的任务时 | 备份并收紧了过宽的目录权限，再点 Retry。 |
| `Couldn't connect to Skydive` | 提交控制电脑的指令时 | 调整应用的显卡偏好，让它们使用驱动内屏的显卡，再完全退出重开。 |

### 第一个问题，已保存的任务加载失败

**建议先检查更新，完全退出重开后点 Retry。** [#69243 的报告者](https://github.com/openai/codex/issues/69243#issuecomment-7867760396) 在恢复原权限后测试了 `26.1215.5372.0`，任务可以正常加载。我自己的电脑没有做这项权限回退测试。

**还是提示 `Couldn't load saved tasks`？** 在出问题的电脑上打开 Codex，新建对话，复制下面整段发过去。不用安装 Skill。如果报错已经变成 `Couldn't connect to Skydive`，直接看第二个问题。

```text
我的 Windows 版 Skydive 提示 Couldn't load saved tasks。请帮我只读检查。
先根据本机信息确认 Skydive 把任务存在哪个文件夹。找不到或没有权限查看就停下，告诉我哪一步没查到。
只检查这个文件夹和上级文件夹的权限。看看 Everyone（所有人）有没有“完全控制”权限，如果有，是从哪里继承的？
不要打开任务内容，不要改权限、删文件或申请管理员权限。
请用大白话说明结果，隐藏我的用户名，只建议一个安全的下一步，然后停下。
```

**怎么看结果？** 没查到或无法确认，就保持原样。查到了也只能算一条线索，先请管理员核实。确实需要调整时，先备份原权限。

**我这台电脑当时怎么处理的？** 下面的“修改”是 Windows 里一种权限的名称。你不用去找一个叫“修改”的按钮。

我当时使用的旧版本中，通往 Skydive 任务库的目录上有一条 `Everyone`（所有人）完全控制权限。我先备份原权限，再只在这条路径的五级目录上把已有的这项权限从“完全控制”收紧到“修改”，保留本人、SYSTEM 和管理员的访问权限。点 **Retry** 后，任务加载报错消失了，任务数据库也保留了下来。请勿为了复现而新增 Everyone 或授予修改权限。

这是我这台电脑的具体情况。更新后仍报错，建议先让管理员只读核对实际权限和继承来源。仅凭出现 `Everyone` 无法判断原因。不要重置整个用户目录的权限、递归修改子目录或删除任务数据。**如果只有这条报错，先停在这里。下面的显卡测试和 Codex Skill 针对第二个问题。**

### 第二个问题，提交任务时连不上 Skydive

我能正常聊天，但换过网络设置后，电脑控制依然失败。笔记本内屏由 AMD 核显驱动，Skydive 却在用 NVIDIA 独显。只给 `Skydive.exe` 设置节能偏好没有解决。我把 ChatGPT 和 Skydive 的图形偏好都调到**节能（AMD）**，包括打包应用 ID，完全退出再重新打开。

更新到 `26.1215.5372.0` 后，Skydive 能打开记事本并输入 `7359`。恢复默认选卡后，同样的连接错误又出现了。我当时同时改了多项设置，无法断定每一项都必须改。建议先让 Skydive 自己做一次记事本测试，能用就不用再调整。

没有功能入口、额度已用尽，或者正在使用外接屏、多屏、虚拟屏、远程桌面时，先别照搬本例。无需关闭屏幕、禁用独显或安装新驱动。

### 第一步，先只读检查

在 Windows 中搜索“高级显示”，查看内置屏幕连接的显卡。打开任务管理器，在“详细信息”中显示“GPU 引擎”列。自己提交一次任务，观察 `Skydive.exe` 及 ChatGPT 图形进程，再到“性能”页把 GPU 编号对上显卡名称。进程空闲时这一列可能是空白，不能据此下结论。

也可以将下面一段复制给有本机检查权限的 Codex。

```text
我在 Windows 上提交 Skydive 任务后看到 Couldn't connect to Skydive。请先只读检查。
1. 核实当前客户端版本、应用 ID 和实际显示器布局。
2. 在我复现时，核对内屏连接的 GPU、Windows 节能选项指向的 GPU，以及 Skydive.exe 和 ChatGPT 图形进程实际使用的 GPU。把实际运行证据与偏好设置分开说明。
3. 比较 Skydive.exe 路径与打包应用 ID 各自的偏好。不要根据 GPU 编号、显存占用或设置项单独推断。
4. 给出证据、未知项、最小可逆方案和具体撤销方式。先停下来等我确认，不修改设置。
不要打开任务或聊天内容、读取凭证、下载脚本、上传日志、结束进程或改变网络、权限、驱动及显示器状态。
```

### 第二步，只在条件匹配时测试

**继续的条件**是只用自带屏幕，内屏由核显驱动，Skydive 实际运行在独显上，Windows 的节能选项又明确指向这块核显。已经在同一块显卡上、无法确认实际用卡或无法恢复原设置时，先停下。

1. **保存工作，记录原值。** 记下客户端版本、每个要调整的应用及原来的图形偏好，包括原来没有自定义项的情况。
2. **先试一个应用。** 在 Windows 设置里搜索“图形设置”，如果能单独选择 Skydive，选择“选项”里与内屏对应的 GPU，保存。一次只改一项。
3. **核对应用身份。** 商店版的程序路径和打包应用 ID 可能分别有偏好。我这台的应用 ID 是 `OpenAI.Codex_2p2nqsd0c76g0!Skydive`。若只看到 exe，或改后实际用卡没变，先核对本机包清单。下方有给 Codex 的第二段指令。
4. **退出、重开、验收。** 保存工作后从托盘完全退出相关应用，重开 ChatGPT 并启动 Skydive。重新查实际用卡。收起私人窗口，让 **Skydive 自己** 执行“打开记事本，输入 7359，不保存”。能正常聊天、偏好已经写入、Codex 代打都不算通过。
5. **撤回。** 如果失败或不想保留，恢复先前记录的选择。只撤回本次新增项，不要清空其他偏好。若应用已升级或值已被别人修改，停下核对。重开后复查。默认值未必是你的原值。

如果界面只能选 exe，可在第一步有证据后，把这段也交给本机 Codex。先让它列出方案，确认无误后再授权。

```text
核对当前用户安装包的清单，找出实际的 Skydive 打包应用 ID。请先展示仅针对该 ID 的备份、变更、复测和撤销方案，等我明确同意再写入。
只有上述显卡条件全部符合才继续。针对当前用户的 DirectX UserGpuPreferences，备份该 ID 对应项的存在状态、类型和完整原值，保存到本机并回读。保留其他字段，仅把该项的 GpuPreference 设为 1。不要覆盖未知格式，不改其他应用。若原来无此值，撤销时仅删除本次新增值。发生冲突、备份失败、包身份不明或权限不足就停止。
写入后核对结果，告诉我重开后的复测和恢复步骤。不要替我做记事本验收。
```

### 常见问题

**聊天正常，怎么确认 Skydive 真的能操作电脑？**

让它打开记事本，输入自己选的四个数字，不保存。要看到它自己打开窗口、打出数字。只在聊天框里回复，不能算通过。

**更新后还是连不上怎么办？**

记下版本和完整报错。任务列表能打开，发指令才失败，按第二种情况查。任务列表都加载不出来，先看第一种，别急着改显卡设置。

**Windows 11 能用这个方法吗？**

我实测的是 Windows 10。Windows 11 可以先做只读检查，确认环境是否匹配。我还没有在 Windows 11 上验证这套办法。

### 我的对照结果

这是我在 GitHub 上的第一个开源作品。欢迎分享成功和失败的情况，帮助大家判断哪些电脑适用。

Windows 10 19045，Ryzen 9 5900HX，AMD Radeon 核显与 RTX 3060 Laptop，笔记本内屏。以下对照都在同一台电脑上完成。

| 客户端 | 实测情况 |
| --- | --- |
| `26.1215.4371.0` | 仅调整 Skydive.exe 没解决。调整多个应用偏好并重开后，恢复电脑控制。 |
| `26.1215.5372.0` | 调整后的配置能完成记事本任务。换回默认选卡后，连接报错再次出现。 |

我当时一起处理了 ChatGPT 和 Skydive 的程序路径、包族及两个应用 ID，没有逐个隔离变量。**这不能证明每个人都必须修改全部五项。** 其他用户报告只改 Skydive 应用 ID 就成功了，因此建议先做改动最少的测试。这个结果也不能证明所有报错都源于屏幕捕获、编码器或网络。

如果你愿意跟进，只需提供系统和客户端版本、显示器布局、实际使用的 GPU 及记事本结果。请勿公开账号、完整路径、聊天或日志。

## References / 参考与致谢

- [Intel UHD + GTX 1660 Ti · Windows 10](https://github.com/openai/codex/issues/68518#issuecomment-7866106106)
- [AMD Radeon + RTX 3070 · Windows 11](https://github.com/openai/codex/issues/69354#issuecomment-7866311007)
- [Microsoft Learn · IDXGIOutput1::DuplicateOutput](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgioutput1-duplicateoutput)

Thanks to both community contributors. The Microsoft reference explains one desktop capture API's adapter requirement. It doesn't establish which API Skydive used during the failure.

感谢两位社区用户分享对照结果。微软文档说明了一种桌面捕获接口的适配器要求，不能据此认定 Skydive 内部使用了哪种接口。

[Single-file Gist / 单文件 Gist](https://gist.github.com/rntv97vbgg-rgb/a141a3aa9eb3c8c426089a0181a96b58)

## Questions and optional help / 公开提问与可选指导

**[Ask a free question in this repository][ask-en]**　Share the error message and the step where you got stuck. Check the same issue for replies. Everything you post is public. Please leave out contact details, account information, raw logs and unredacted screenshots. Opening an issue is free.

The guide, checks and rollback steps are free. If you’ve tried the checks and still aren’t sure which GPU to choose, or Skydive still won’t connect, I can review the results with you.

**One-on-one text support · US$9.90 per session** (one Windows PC, up to 20 minutes). We’ll check whether this workaround fits your setup. If it does, we’ll test it with Notepad and restore your original settings if it doesn’t help. You stay in control. I won’t ask for passwords, verification codes or remote access. The fee covers my time. I can’t guarantee a fix.

**[在我的仓库免费提问][ask-zh]**　告诉我报错原文和卡在哪一步。提交后，回到同一条 Issue 查看回复。提问内容对所有人公开，请勿留下联系方式、账号信息、原始日志或未打码截图。提问不产生费用。

指南、检查指令和恢复步骤全部免费。如果你已经照着检查过，仍不确定该选哪块显卡，或者改完后依旧连不上，我可以陪你核对结果。

**一对一文字指导 · US$9.90 / 次**（一台 Windows 电脑，最多 20 分钟）。我们一起判断这个方法是否适用。适用就用记事本测试，没效果就按备份恢复原设置。你全程自己操作，无需提供密码、验证码或远程控制权。费用仅包含本次指导，不保证修复。

[ask-zh]: https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/issues/new?title=%5BWindows%5D%20Skydive%20%E6%8E%92%E6%9F%A5%E6%B1%82%E5%8A%A9&body=%E8%BF%99%E6%98%AF%E5%85%AC%E5%BC%80%E8%AE%A8%E8%AE%BA%E3%80%82%E8%AF%B7%E5%8B%BF%E5%A1%AB%E5%86%99%E9%82%AE%E7%AE%B1%E3%80%81%E5%AF%86%E7%A0%81%E3%80%81%E9%AA%8C%E8%AF%81%E7%A0%81%E3%80%81%E8%AE%BE%E5%A4%87%E8%AF%86%E5%88%AB%E7%A0%81%EF%BC%8C%E6%88%96%E4%B8%8A%E4%BC%A0%E5%8E%9F%E5%A7%8B%E6%97%A5%E5%BF%97%E3%80%81%E6%9C%AA%E6%89%93%E7%A0%81%E6%88%AA%E5%9B%BE%E3%80%82%0A%0A-%20%E6%8A%A5%E9%94%99%E5%8E%9F%E6%96%87%EF%BC%88%E4%BB%85%E4%B8%80%E8%A1%8C%EF%BC%89%0A-%20Windows%20%E5%92%8C%E5%BA%94%E7%94%A8%E7%89%88%E6%9C%AC%EF%BC%88%E4%B8%8D%E7%A1%AE%E5%AE%9A%E5%8F%AF%E4%BB%A5%E8%B7%B3%E8%BF%87%EF%BC%89%0A-%20%E5%86%85%E5%B1%8F%E8%BF%98%E6%98%AF%E5%A4%96%E6%8E%A5%E5%B1%8F%0A-%20%E8%AF%95%E5%88%B0%E4%BA%86%E5%93%AA%E4%B8%80%E6%AD%A5%EF%BC%8C%E9%81%87%E5%88%B0%E4%BA%86%E4%BB%80%E4%B9%88%E6%83%85%E5%86%B5%0A
[ask-en]: https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/issues/new?title=%5BWindows%5D%20Skydive%20troubleshooting%20question&body=This%20issue%20is%20public.%20Do%20not%20share%20email%20addresses%2C%20passwords%2C%20verification%20codes%2C%20device%20IDs%2C%20raw%20logs%20or%20unredacted%20screenshots.%0A%0A-%20Error%20message%20(one%20line%20only)%0A-%20Windows%20and%20app%20versions%20(if%20known)%0A-%20Built-in%20or%20external%20display%0A-%20Which%20step%20did%20you%20try%2C%20and%20what%20happened%3F%0A

## License / 许可

The original guide and prompts are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the author, link the license and indicate changes. Linked material belongs to its respective authors.

原创指南与提示词采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。转载或改编请署名、提供许可链接并说明改动。外部链接的内容归原作者所有。
