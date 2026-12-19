# "Couldn't connect to Skydive" on Windows? Check your laptop's GPU

[English](#english) · [中文](#中文) · [English-only Markdown](Skydive-Windows-EN.md) · [Codex skill](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/tree/main/.agents/skills/skydive-windows) · [Ask a public question][ask-en] · [公开提问][ask-zh]

## English

**Chat works, but Skydive fails the moment you ask it to control your PC?** On my laptop, the built-in screen used AMD graphics while Skydive ran on NVIDIA. After I changed the app graphics preferences, Skydive opened Notepad and typed `7359`. Switching back to the defaults brought the error back.

**Before changing anything**, try the Notepad task on your current version. If it works, stop here. This is a free community workaround for one Windows laptop setup. Other failures can look identical.

### Start here

- **Have Codex?** Paste the [read-only check](#1-check-without-changing-settings) below. No installation needed.
- **Prefer to do it yourself?** Start with the [error message](#check-the-message-beside-retry). The test includes rollback steps.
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

### Check the message beside Retry

| Message | What to do |
| --- | --- |
| `Couldn't connect to Skydive` | If it occurs when submitting a task on Windows, check the GPU assignment below. Other causes are possible. |
| `Couldn't load saved tasks` | Retry once. If the message persists, stop here. Leave the task database and folder permissions alone. |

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

**这是我在 GitHub 上的第一个开源作品。** 我想把自己踩过的坑讲清楚。如果你也能正常聊天，却一让 Skydive 操作电脑就报错，可以先花几分钟做一次只读检查。

我的笔记本内屏由 AMD 核显驱动，Skydive 却在用 NVIDIA 独显。只给 `Skydive.exe` 设为节能没解决。后来我调整了 ChatGPT 和 Skydive 的应用图形偏好，让它们使用驱动内屏的显卡，完全退出再重开，Skydive 终于能打开记事本并输入 `7359`。

### 先看 Retry 左边的英文

| 屏幕上的提示 | 下一步 |
| --- | --- |
| `Couldn't connect to Skydive` | 如果在 Windows 上提交任务时出现，继续核对显卡。这个提示也可能有其他原因。 |
| `Couldn't load saved tasks` | 已保存的任务加载失败。重试一次，仍是这句就到此为止。不要删任务库、改目录权限或运行数据库命令。 |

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

### 我的对照结果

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
