# Skydive on Windows — "Couldn't load saved tasks" and "Couldn't connect to Skydive"

[Project home](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide) · [Ask a public question](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/issues/new) · [Codex skill](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide/tree/main/.agents/skills/skydive-windows)

**I saw both errors on the same laptop, one after the other.** When saved tasks finally loaded, I still couldn't get Skydive to control the computer. The wording next to **Retry** told me which problem I was testing.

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

### What I tested

Windows 10 build 19045, Ryzen 9 5900HX with AMD Radeon graphics, RTX 3060 Laptop GPU and the built-in panel.

| Client package | Result on the same laptop |
| --- | --- |
| `26.1215.4371.0` | Changing the Skydive.exe preference alone didn't help. Control worked after I changed several app preferences and reopened the apps. |
| `26.1215.5372.0` | The adjusted configuration passed the Notepad test. Returning to default GPU selection reproduced the connection error. |

I changed both executable preferences, the package family preference and both app ID preferences together. I didn't isolate each of the five entries. Other users reported success with the Skydive app ID alone, which is why I suggest testing that smaller change first. The experiment doesn't identify the exact stage that failed inside Skydive.

To share results, include only your OS and app versions, display setup, observed GPU changes and Notepad outcome. Omit account details, full paths, chat history and raw logs.

This is my first open-source project on GitHub. If you tried the check, a short report of what worked or failed will help others decide whether it fits their setup.

## References

- [Intel UHD + GTX 1660 Ti · Windows 10](https://github.com/openai/codex/issues/68518#issuecomment-7866106106)
- [AMD Radeon + RTX 3070 · Windows 11](https://github.com/openai/codex/issues/69354#issuecomment-7866311007)
- [Microsoft Learn · IDXGIOutput1::DuplicateOutput](https://learn.microsoft.com/en-us/windows/win32/api/dxgi1_2/nf-dxgi1_2-idxgioutput1-duplicateoutput)

Thanks to both community contributors. The Microsoft reference explains one desktop capture API's adapter requirement. It doesn't establish which API Skydive used during the failure.

## License

The original guide and prompts are available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit the author, link the license and indicate changes. Linked material belongs to its respective authors.
