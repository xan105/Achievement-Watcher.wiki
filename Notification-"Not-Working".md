1. Not every emulator/client is supported for notification [[wiki/Compatibility]](https://github.com/xan105/Achievement-Watcher/wiki/Compatibility).<br />

2. Make sure that the process `node.exe watchdog` or `watchdog.exe` (old version) is running since it's the one doing all the work.<br />
   💡 _You don't need to have Achievement Watcher running for notification._<br />
   💡 _If you are using Growl then it needs to be running as well._

3. Your game must be set to `"Window borderless"` for the notification to be rendered on top of it.<br />
   You can not "draw" above an exclusive fullscreen application without using a DirectX/Vulkan/OpenGL hook aka overlay.<br />
   _If the game doesn't have said option you can use something like ["Borderless Gaming"](https://github.com/Codeusa/Borderless-Gaming/releases)._

4. Make sure your system settings allow notification for fullscreen application and games (Windows 8 / 10).<br />
   **Most of the time the automatic game and fullscreen rule in focus assistant will be in your way by default !**<br />
   This is better explained here : [[wiki/notification/Toast notification]](https://github.com/xan105/Achievement-Watcher/wiki/Toast-notification).

5. By default Watchdog checks if the game's binary is running when an achievement is unlocked.<br />
   _If the binary info is missing then this check is skipped._<br />
   The binary comes from an automatic generated list and can be wrong (you can report mismatch [here](https://github.com/xan105/Achievement-Watcher/discussions/145)).<br />
   If this check gives you trouble you can disable it by<br /> 
   setting `checkIfProcessIsRunning` to `false` in `%AppData%\Achievement Watcher\cfg\options.ini` under `[notification_advanced]`.

6. In doubt check the logs : `%AppData%\Achievement Watcher\logs\notification.log`.

⚠️ NB:<br />
 The notification "Now Playing" when you start a game is not an indication that achievement notification is enabled and that all is fine.<br />
 It just notifies you that the playtime tracking has started.
    