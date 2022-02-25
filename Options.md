Options are stored in ```%AppData%\Achievement Watcher\cfg\options.ini``` but most of them are configurable via the GUI<br />

1. - [achievement](#achievement)
2. - [achievement_source](#achievement_source)
3. - [notification](#notification)
4. - [notification_toast](#notification_toast)
5. - [notification_transport](#notification_transport)
6. - [souvenir_screenshot](#souvenir_screenshot)
7. - [souvenir_video](#souvenir_video)
8. - [action](#action)

### [achievement]

- lang<br />
  The language to use for both the UI and data fetching (if available; otherwise fall back to English)<br />
  `default to user locale`
  
- showHidden<br />
  Whether or not to show hidden achievements (if any)<br />
  `default to false`
  
- mergeDuplicate<br />
  Try to merge multiple achievement source for the same game<br />
  `default to true`
  
- timeMergeRecentFirst<br/>
  When merging duplicates, show the most recent timestamp instead of the oldest<br/>
  `default to false`
  
- hideZero<br />
  Hide '0% Game'<br />
  `default to false`
  
- thumbnailPortrait<br />
  Game thumbnail orientation: classic or portrait mode (Like the new Steam UI)<br />
  `default to false`
  
### [achievement_source]

- legitSteam<br />
  Steam games : (0) none / (1) installed / (2) owned<br />
  `default to 0 (none)`
  
- steamEmu<br />
  Import Steam Emu achievements<br />
  `default to true`
  
- greenLuma<br />
  Import GreenLuma achievements stored in the registry<br />
  `default to true`
  
- rpcs3<br />
  Import RPCS3 trophies<br />
  `default to true`
  
- lumaPlay<br />
  Import lumaPlay achievements<br />
  `default to false`
 
- importCache<br /> 
  Import Watchdog's (Notification) cache as another source of achievement<br />
  _Use this(true) + mergeDuplicate(true) + timeMergeRecentFirst(false) to correct/fix most SteamEmu quirks_<br />
  `default to true`
  
### [notification]

- notify<br />
  Notify on achievement unlocking (if possible)<br />
  _(`AchievementWatcher.exe` doesn't need to be running for this, but the background process `node.exe watchdog` does)_<br />
  `default to true`

- showDesc<br />
  Show achievement description (if any)<br />
  `default to false`
  
- rumble<br />
  Vibrate (force) first xinput controller when unlocking an achievement<br />
  `default to true`

- notifyOnProgress<br />
  Notify on achievement progress (if available)<br />
  `default to true`

  <p align="center">
    <img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/ach_progress.png" width="800px">
  </p>

- playtime<br />
  Notify on playtime tracking start/end<br />
  `default to true`
  
  <p align="center">
    <img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/playtime_notification.png" width="720px">
  </p>
  
### [notification_toast]
  
- customToastAudio<br />
  Specifies the sound to play when a **toast** notification is displayed<br />
  (0) disable-muted / (1) System default / (2) Custom sound specified by user<br />
  `default to 1 (System default)`
  
- toastSouvenir<br />
  If you enabled the souvenir screenshot feature ([see below](#souvenir_screenshot))<br />
  Display the souvenir screenshot inside the toast (Win10 only)<br />
  (0) disable / (1) header (image crop) / (2) footer (image resized to fit)<br />
  `default to 0 (disable)`

  <table align="center">
  <tr>
    <td align="center">header (image crop)</td>
    <td align="center">footer (image resized to fit)</td>
  </tr> 
  <tr>
    <td align="center"><img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/toastedSouvenir_header.gif" width="400px"></td>
    <td align="center"><img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/toastedSouvenir_footer.gif" width="400px"></td>
  </tr>
  </table>
  
- groupToast<br />
  Group toast by game within the Action Center<br />
  `default to false`

### [notification_transport]
  
- toast <br />
  Use PowerShell to create a Windows 8-10 toast notification<br />
  `default to true`
  
- winRT <br /> 
  Use WinRT API (if available) for faster toast instead of PowerShell<br />
  `default to true`
  
- balloon <br /> 
  Fallback to balloon tooltip on toast notification failure<br />
  `default to true`
  
- websocket<br />
  Broadcast achievement to all connected clients<br />
  [More info](https://github.com/xan105/Achievement-Watcher/wiki/Websocket-Notification-'API')<br />
  `default to true`
  
- gntp <br />
  Send a 'Growl' notification to gntp@localhost:23053<br />
  [More info](https://github.com/xan105/Achievement-Watcher/wiki/GNTP-(Growl-Notification-Transport-Protocol))<br />
  `default to true`
  
### [notification_advanced]

👮 Change these values only if you know what you are doing<br />

- timeTreshold<br />
  Amount of sec an achievement is considered achieved from its timestamp value before being discarded<br />
  `default to 10 (sec)`
  
- checkIfProcessIsRunning<br />
  When an achievement file is modified; Whether to check or not if the corresponding game's binary is running and responding<br />
  If the game's binary is unknown then this check will be skipped<br />
  _This is mainly to mitigate false positive_<br />
  `default to true`
  
- tick<br />
  Ignore file modification within the specified time frame to prevent spam of notification when a game triggers multiple file write at the same time<br />
  Set it to 0 to disable this feature<br />
  `default to 600 (ms)`
  
- iconPrefetch<br />
  If set to false notification icon is passed as an url.<br />
  It is the underlying transport system responsibility to handle the download / cache of said icon<br />
  _For example you can see information of notification assets cached by the Windows notification system in the registry under `HKCU\Software\Microsoft\Windows\CurrentVersion\PushNotifications\wpnidm`_
  
  In some rare cases it can fail, time out, etc... resulting in a notification without any icon.
  
  <p align="center">
    <img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/notification_no_icon.png" width="360px">
  </p>
  
  To work around this you can set this option to *true* and watchdog will handle the download and cache by itself and will pass the file path instead of the url.
  
  Icons will be cached in `%appdata%\Achievement Watcher\steam_cache\icon\[appid]`
  
  When this option is set to true there will be an additional context menu 'Build icon notification cache' available in Achievement Watcher.
  Use this if you would like to download every game's icons beforehand.

  `default to true`
  
- appID<br />
  If not set, default to Xbox Game Bar if available otherwise to Xbox App<br />
  Notification appID ([Application User Model ID](https://docs.microsoft.com/fr-fr/windows/desktop/shell/appids))<br />
  Example: 
  
  |Name| AppID |
  |----|-------|
  |Xbox Game Bar|Microsoft.XboxGamingOverlay_8wekyb3d8bbwe!App |
  |Xbox App| Microsoft.XboxApp_8wekyb3d8bbwe!Microsoft.XboxApp |
  |Xbox App (Win 8)| microsoft.XboxLIVEGames_8wekyb3d8bbwe!Microsoft.XboxLIVEGames |
  
  ⚠️ You need to use a UWP AppID otherwise you won't be able to remotely load img (url); Unless you are using `iconPrefetch = true`
  
  Watchdog is by default using Xbox AppID(s) for three main reasons :
    + They are pre-shipped with Windows
    + They are pre-set to your focus assistant priority list
    + They are UWP app so we are allowed to remotely load img (url)

### [souvenir_screenshot]

- screenshot<br />
  Take a screenshot when you unlock an achievement<br />
  `default to true` 

- custom_dir<br />
  Save location.<br />
  `default to ""` which equals to home folder `"Pictures\[Game Name]\[Achievement Name].png"`

- overwrite_image<br />
  Overwrite existing file<br />
  `default to false`

### [souvenir_video]

- video<br />
  Record a short video when you unlock an achievement using the hardware encoder of your GPU (= low performance hit)<br />
  _This feature requires NVIDIA or AMD GPU with hardware-accelerated encoding capabilities_<br />
  (0) disable / (1) NVIDIA (NVENC) / (2) AMD (AMF)<br />
  `default to 0 (disable)`

- codec<br />
  Video codec to use. (0) H.264/AVC / (1) H.265/HEVC<br />
  _💡 Audio codec is AAC_<br />
  `default to 0 (H.264/AVC)`
  
- colorDepth10bits<br />
  H.265/HEVC : use 8bits (false) or 10bits (true) color depth<br />
  `default to false`

- custom_dir<br />
  Save location<br />
   `default to ""` which equals to home folder `"Videos\[Game Name]\[Achievement Name].mp4"`<br />

- overwrite_video<br />
  Overwrite existing file<br />
  `default to false`

- duration<br />

  + 10 (sec)
  + 15 (sec)
  + 20 (sec)
  + 30 (sec)
  + 45 (sec)
  
  `default to 20`

- framerate<br />
  Frame per second (target input and target output)<br />
  30 (fps) or 60 (fps)<br />
  `default to 60`

- cursor<br />
  Capture mouse cursor or not<br />
  `default to false`

### [action]

- target<br />
  Process to spawn (full path !) when you unlock an achievement. This can be a script (.bat, .cmd, .ps1, ...), a binary, whatever you want really.<br />
  Achievement data will be exposed to the child process using env var as follow:

```
AW_APPID: unique game identifier
AW_GAME: game name,
AW_ACHIEVEMENT: achievement id (api name),
AW_DISPLAYNAME: achievement title,
AW_DESCRIPTION: achievement description (if any),
AW_ICON: unlocked icon url,
AW_TIME: unix timestamp
```

- cwd<br />
Current working dir for the child process (default to the parent dir of the target path).

- hide<br />
Whether to spawn the child silently (no window) or not (default to true).