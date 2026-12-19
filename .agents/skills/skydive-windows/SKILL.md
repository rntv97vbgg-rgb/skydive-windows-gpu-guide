---
name: skydive-windows
description: Investigate "Couldn't connect to Skydive" when a Windows laptop can chat but cannot run a computer-control task. Compare the built-in panel's GPU with the active Skydive GPU, then offer a reversible test. Distinguish saved-task errors, missing access and other unrelated symptoms.
---

# Skydive connection check for Windows

Start read-only. Answer in the user's language. A matching error message alone cannot establish the cause.

## Decide whether the test fits

1. Confirm Windows, the exact message next to Retry and when it appears. If the installed version already performs the task, stop. For "Couldn't load saved tasks", suggest one retry, then report a separate storage issue. Leave files, task databases and permissions untouched. Missing feature access, exhausted usage, startup failures and macOS need a different diagnosis.
2. Limit this test to a local session with a single active built-in laptop display. Stop for external, virtual or remote displays, or if the display arrangement is unclear. Never disconnect displays or change drivers to make this test fit.
3. When local Windows tools are available, identify the running app versions, package family and app IDs. Match the running executable to its current-user package. Use Get-AppxPackage and Get-AppxPackageManifest on the matched package if needed. The executable path, package family and packaged app ID are distinct. Do not assume a fixed version, drive, package name or ID. Do not open chats, credentials, task files or raw logs.
4. In Windows Advanced display, identify the GPU connected to the internal panel. Compare that adapter with Skydive's GPU engine during a failed task in Task Manager. Match GPU numbers to device names in Performance. If local inspection is unavailable, ask for just the relevant device names. A list of installed GPUs, memory allocation or a configured preference alone cannot identify the active engine.
5. Continue only when the built-in panel is on an integrated GPU, Skydive runs on a different discrete GPU, and Windows Graphics settings identifies the panel GPU as the power-saving choice. Otherwise explain which condition failed or what evidence is missing. Do not guess a GPU or force a change.

## Offer a reversible test

- Report the observations, confidence, exact target and rollback plan. For a diagnosis-only request, stop. Before any change, obtain the user's approval for that specific test. Keep the previous setting and whether an override existed. If it cannot be restored, stop.
- Prefer Settings > System > Display > Graphics. Target the verified Skydive app alone first. Select the adapter connected to the internal display. Preserve other apps and unrelated fields. If only the executable is listed and the active GPU does not change, explain that a packaged app ID can have a separate preference. Do not create registry entries or apply blanket changes. A broader test involving ChatGPT needs a new plan and the user's approval.
- Have the user save work, fully exit the affected apps, including tray instances, then reopen them and check the active GPU again. If restarting will interrupt the current chat, give the rollback steps first. Do not terminate processes, alter networking, change permissions, disable hardware or download tools.
- Ask the user to hide private windows and give **Skydive itself** the instruction "Open Notepad, type 7359, and don't save." Never perform this test on Skydive's behalf. A successful chat response or a changed GPU preference is insufficient.
- On failure, restore the prior setting under the agreed rollback plan. Remove only a newly created override. If the package or setting has changed independently, stop and resolve the conflict first. Reopen and verify. On success, confirm whether to keep the tested change.

Finish with the before/after observations, the actual Notepad result and the current rollback status. Mark unobserved results as unverified. This community workaround was tested on one laptop. Results can vary.

[Guide, evidence and limitations](https://github.com/rntv97vbgg-rgb/skydive-windows-gpu-guide) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
