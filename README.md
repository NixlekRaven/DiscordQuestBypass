# Discord Quest Bypass

<p align="center">
  <strong>Project documentation</strong><br />
  <img src="https://img.shields.io/badge/Windows-Supported-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows" />
  <img src="https://img.shields.io/badge/macOS-Supported-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS" />
  <img src="https://img.shields.io/badge/Application%20Platform-Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Application platform: Discord" /><br />
  A community project page documenting Discord Quest automation and its limitations.
</p>

<p align="center">
  <img src="https://github-view-counter.vercel.app/api?username=DiscordQuestBypass-NixlekRaven&base=8433&label=PROJECT%20VIEWS&color=ffffff&labelColor=ffffff&bgColor=yellow&labelBgColor=yellow&iconColor=ffffff&iconSize=20&size=15&style=rounded&layout=split" alt="Project views" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/⚠%20STATUS-🟢%20SAFE-orange?style=for-the-badge&labelColor=9A5B00" alt="Status: Documentation only" />
</p>

---

## Using Methods

How to use this script:

- Accept a quest under the Quests tab
- Press Ctrl+Shift+I to open DevTools
- Go to the Console tab
- Paste the following code from below "Bypass Code" and hit enter

(If you're unable to paste into the console, you might have to type allow pasting and hit enter)

Follow the printed instructions depending on what type of quest you have

- If your quest says to "play" the game or watch a video, you can just wait and do nothing
- If your quest says to "stream" the game, join a vc with a friend or alt and stream any window
- Wait a bit for it to complete the quest
- You can now claim the reward!
- You can track the progress by looking at the Quest progress: prints in the Console tab, or by looking at the progress bar in the quests tab.

## FAQ

Q: Running the script does nothing besides printing "undefined", and makes chat messages not go through

A: This is a random bug with opening devtools, where all http requests break for a few minutes. It's not the script's fault. Either wait and try again, or restart discord and try again.

Q: Can I get banned for using this?

A: There is always a risk, though so far nobody has been banned for this or other similar things like client mods.

Q: Ctrl + Shift + I doesn't work

A: Either download the ptb client, or use this to enable DevTools on stable.

Q: Ctrl + Shift + I takes a screenshot

A: Disable the keybind in your AMD Radeon app.

Q: I get a syntax error/unexpected token error

A: Make sure your browser isn't auto-translating this website before copying the script. Turn off any translator extensions and try again.

Q: I'm on Vesktop but it tells me that I'm using a browser

A: Vesktop is not a true desktop client, it's a fancy browser wrapper. Download the actual desktop app instead.

Q: I get a different error

A: Make sure you're copy/pasting the script correctly and that you've have done all the steps.

Q: Can I complete expired quests with this?

A: No, there is no way to do that.

Q: Can you make the script auto accept the quest/reward?

A: No. Both of those actions may show a captcha, so automating them is not a good idea. Just do the two clicks yourself.


## Bypass Code

<details>
  <summary><strong>Click Here</strong></summary>

```
(async function () {
    delete window.$;
    const wpRequire = webpackChunkdiscord_app.push([[Symbol()], {}, r => r]);
    webpackChunkdiscord_app.pop();

    const ApplicationStreamingStore = Object.values(wpRequire.c).find(x => x?.exports?.A?.__proto__?.getStreamerActiveStreamMetadata)?.exports?.A;
    const RunningGameStore = Object.values(wpRequire.c).find(x => x?.exports?.Ay?.getRunningGames)?.exports?.Ay;
    const QuestsStore = Object.values(wpRequire.c).find(x => x?.exports?.A?.__proto__?.getQuest)?.exports?.A;
    const ChannelStore = Object.values(wpRequire.c).find(x => x?.exports?.A?.__proto__?.getAllThreadsForParent)?.exports?.A;
    const GuildChannelStore = Object.values(wpRequire.c).find(x => x?.exports?.Ay?.getSFWDefaultChannel)?.exports?.Ay;
    const FluxDispatcher = Object.values(wpRequire.c).find(x => x?.exports?.h?.__proto__?.flushWaitQueue)?.exports?.h;
    const api = Object.values(wpRequire.c).find(x => x?.exports?.Bo?.get)?.exports?.Bo;

    if (!QuestsStore || !api) {
        console.log("%c[QuestEngine] Critical: Unable to hook Discord internals.", "color:red;font-weight:bold;");
        return;
    }

    const supportedTasks = ["WATCH_VIDEO", "PLAY_ON_DESKTOP", "STREAM_ON_DESKTOP", "PLAY_ACTIVITY", "WATCH_VIDEO_ON_MOBILE"];
    const isApp = typeof DiscordNative !== "undefined";

    const quests = [...QuestsStore.quests.values()].filter(q => {
        const status = q.userStatus;
        const config = q.config;
        const taskConfig = config.taskConfig ?? config.taskConfigV2;
        return status?.enrolledAt
            && !status?.completedAt
            && new Date(config.expiresAt).getTime() > Date.now()
            && supportedTasks.find(t => Object.keys(taskConfig?.tasks ?? {}).includes(t));
    });

    if (quests.length === 0) {
        console.log("%c[QuestEngine] No uncompleted quests found.", "color:#5865F2;font-weight:bold;");
        return;
    }

    console.log(`%c[QuestEngine] Found ${quests.length} quest(s). Starting...`, "color:#5865F2;font-weight:bold;");

    function doJob() {
        const quest = quests.pop();
        if (!quest) return;

        const pid = Math.floor(Math.random() * 30000) + 1000;
        const questName = quest.config.messages?.questName ?? quest.config.name ?? quest.id;
        const taskConfig = quest.config.taskConfig ?? quest.config.taskConfigV2;
        const taskName = supportedTasks.find(t => taskConfig.tasks[t] != null);
        const taskData = taskConfig.tasks[taskName];
        const applicationId = quest.config.application?.id ?? taskData?.applications?.[0]?.id;
        const secondsNeeded = taskData.target;
        let secondsDone = quest.userStatus?.progress?.[taskName]?.value ?? 0;

        console.log(`%c[QuestEngine] Quest: "${questName}" | Task: ${taskName} | AppID: ${applicationId}`, "color:#5865F2;font-weight:bold;");

        if (taskName === "WATCH_VIDEO" || taskName === "WATCH_VIDEO_ON_MOBILE") {
            const speed = 7;
            let completed = false;

            (async () => {
                while (true) {
                    const remaining = Math.min(speed, secondsNeeded - secondsDone);
                    await new Promise(r => setTimeout(r, remaining * 1000));

                    const timestamp = secondsDone + speed;
                    const res = await api.post({
                        url: `/quests/${quest.id}/video-progress`,
                        body: { timestamp: Math.min(secondsNeeded, timestamp + Math.random()) }
                    });
                    completed = res.body.completed_at != null;
                    secondsDone = Math.min(secondsNeeded, timestamp);
                    console.log(`[QuestEngine] Video progress: ${Math.floor(secondsDone)}/${secondsNeeded}`);

                    if (timestamp >= secondsNeeded) break;
                }
                if (!completed) {
                    await api.post({ url: `/quests/${quest.id}/video-progress`, body: { timestamp: secondsNeeded } });
                }
                console.log("%c[QuestEngine] Quest completed!", "color:lime;font-weight:bold;");
                doJob();
            })();

            console.log(`[QuestEngine] Spoofing video for "${questName}".`);

        } else if (taskName === "PLAY_ON_DESKTOP") {
            if (!isApp) {
                console.log("[QuestEngine] PLAY_ON_DESKTOP requires the Discord desktop app.");
                return;
            }

            api.get({ url: `/applications/public?application_ids=${applicationId}` }).then(res => {
                const appData = res.body[0];
                const exeName = appData.executables?.find(x => x.os === "win32")?.name?.replace(">", "")
                    ?? appData.name.replace(/[\/\\:*?"<>|]/g, "");

                const fakeGame = {
                    cmdLine: `C:\\Program Files\\${appData.name}\\${exeName}`,
                    exeName: exeName,
                    exePath: `c:/program files/${appData.name.toLowerCase()}/${exeName}`,
                    hidden: false,
                    isLauncher: false,
                    id: applicationId,
                    name: appData.name,
                    pid: pid,
                    pidPath: [pid],
                    processName: appData.name,
                    start: Date.now(),
                };

                const realGames = RunningGameStore.getRunningGames();
                const realGetRunningGames = RunningGameStore.getRunningGames;
                const realGetGameForPID = RunningGameStore.getGameForPID;

                RunningGameStore.getRunningGames = () => [fakeGame];
                RunningGameStore.getGameForPID = (p) => [fakeGame].find(x => x.pid === p);
                FluxDispatcher.dispatch({ type: "RUNNING_GAMES_CHANGE", removed: realGames, added: [fakeGame], games: [fakeGame] });

                const fn = data => {
                    const progress = quest.config.configVersion === 1
                        ? data.userStatus.streamProgressSeconds
                        : Math.floor(data.userStatus.progress.PLAY_ON_DESKTOP.value);
                    console.log(`[QuestEngine] Progress: ${progress}/${secondsNeeded}`);

                    if (progress >= secondsNeeded) {
                        console.log("%c[QuestEngine] Quest completed!", "color:lime;font-weight:bold;");
                        RunningGameStore.getRunningGames = realGetRunningGames;
                        RunningGameStore.getGameForPID = realGetGameForPID;
                        FluxDispatcher.dispatch({ type: "RUNNING_GAMES_CHANGE", removed: [fakeGame], added: [], games: [] });
                        FluxDispatcher.unsubscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);
                        doJob();
                    }
                };
                FluxDispatcher.subscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);

                console.log(`[QuestEngine] Spoofed game to "${appData.name}". Wait ~${Math.ceil((secondsNeeded - secondsDone) / 60)} min.`);
            });

        } else if (taskName === "STREAM_ON_DESKTOP") {
            if (!isApp) {
                console.log("[QuestEngine] STREAM_ON_DESKTOP requires the Discord desktop app.");
                return;
            }

            const realFunc = ApplicationStreamingStore.getStreamerActiveStreamMetadata;
            ApplicationStreamingStore.getStreamerActiveStreamMetadata = () => ({
                id: applicationId,
                pid,
                sourceName: null
            });

            const fn = data => {
                const progress = quest.config.configVersion === 1
                    ? data.userStatus.streamProgressSeconds
                    : Math.floor(data.userStatus.progress.STREAM_ON_DESKTOP.value);
                console.log(`[QuestEngine] Progress: ${progress}/${secondsNeeded}`);

                if (progress >= secondsNeeded) {
                    console.log("%c[QuestEngine] Quest completed!", "color:lime;font-weight:bold;");
                    ApplicationStreamingStore.getStreamerActiveStreamMetadata = realFunc;
                    FluxDispatcher.unsubscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);
                    doJob();
                }
            };
            FluxDispatcher.subscribe("QUESTS_SEND_HEARTBEAT_SUCCESS", fn);

            console.log(`[QuestEngine] Spoofed stream. Stream any window in VC for ~${Math.ceil((secondsNeeded - secondsDone) / 60)} min.`);
            console.log("[QuestEngine] Need at least 1 other person in the VC!");

        } else if (taskName === "PLAY_ACTIVITY") {
            const channelId = ChannelStore.getSortedPrivateChannels()[0]?.id
                ?? Object.values(GuildChannelStore.getAllGuilds()).find(x => x?.VOCAL?.length > 0)?.VOCAL[0]?.channel?.id;

            if (!channelId) {
                console.log("[QuestEngine] PLAY_ACTIVITY: No voice channel found.");
                return;
            }

            const streamKey = `call:${channelId}:1`;

            (async () => {
                console.log(`[QuestEngine] Starting PLAY_ACTIVITY heartbeat loop for "${questName}"...`);
                while (true) {
                    const res = await api.post({ url: `/quests/${quest.id}/heartbeat`, body: { stream_key: streamKey, terminal: false } });
                    const progress = res.body.progress.PLAY_ACTIVITY.value;
                    console.log(`[QuestEngine] Progress: ${progress}/${secondsNeeded}`);

                    await new Promise(r => setTimeout(r, 20 * 1000));

                    if (progress >= secondsNeeded) {
                        await api.post({ url: `/quests/${quest.id}/heartbeat`, body: { stream_key: streamKey, terminal: true } });
                        break;
                    }
                }
                console.log("%c[QuestEngine] Quest completed!", "color:lime;font-weight:bold;");
                doJob();
            })();
        }
    }

    doJob();
})();
```
</details>

## Credits

**Developed by NIXLEK**

- GitHub: [@NixlekRaven](https://github.com/NixlekRaven)

---

<p align="center">
  <sub>Maintained by NIXLEK · Documentation page</sub>
</p>
