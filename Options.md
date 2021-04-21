Options are stored in ```%AppData%\Achievement Watcher\cfg\options.ini``` but most of them are configurable via the GUI<br />

### [achievement]

- lang<br />
  default to user locale<br />
  Both UI and data from Steam.<br />
  
- showHidden<br />
  default to false<br />
  Wether or not show hidden achievements if any.<br />
  
- mergeDuplicate<br />
  default to true<br />
  Try to merge multiple achievement source for the same game.<br />
  
- timeMergeRecentFirst<br/>
  default to false<br />
  When merging duplicates, show the most recent timestamp instead of the oldest.
  
- hideZero<br />
  default to false<br />
  Hide 0% Game.<br />
  
- thumbnailPortrait<br />
  default to false<br />
  Game thumbnail orientation: classic or portrait mode (Like the new Steam UI)
  
### [achievement_source]

- legitSteam<br />
  default to 0<br />
  Steam games : (0) none / (1) installed / (2) owned.<br />
  
- steamEmu<br />
  default to true<br />
  Import Steam Emu achievements
  
- greenLuma<br />
  default to true<br />
  Import GreenLuma achievements stored in the registry
  
- rpcs3<br />
  default to true<br />
  Import RPCS3 trophies
  
- lumaPlay<br />
  default to false<br />
  Import lumaPlay achievements
 
- importCache<br /> 
  default to true<br />
  Import Watchdog's (Notification) cache as another source of achievement<br />
  Use this(true) + mergeDuplicate(true) + timeMergeRecentFirst(false) to correct/fix most SteamEmu quirks 
  
### [notification]

- notify<br />
  default to true<br />
  Notify on achievement unlocking if possible. <br />
  (`AchievementWatcher.exe` doesn't need to be running for this, but `watchdog.exe` does).<br />
  
- souvenir<br />
  default to true<br />
  Take a screenshot when you unlock an achievement in<br />
  `"Pictures\[Game Name]\[Achievement Name].png"`<br />
 
- showDesc<br />
  default to false<br />
  Show achievement description if any.<br />
  
- rumble<br />
  default to true<br />
  Vibrates first xinput controller when unlocking an achievement.<br />
  
- notifyOnProgress<br />
  default to true<br />
  Notify on achievement progress when possible.<br />
  
  <p align="center">
    <img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/ach_progress.png" width="800px">
  </p>
  
- playtime<br />
  default to true<br />
  Notify on playtime tracking start/end.
  
  <p align="center">
    <img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/playtime_notification.png" width="720px">
  </p>

- videoHighlight<br />
  default to 0<br />
  Record a short video when you unlock an achievement using the hardware encoder of your GPU (= low performance hit) in<br />
  `"Videos\[Game Name]\[Achievement Name].mp4"`<br />
  (0) disable / (1) NVIDIA (NVENC) / (2) AMD (AMF)<br />
  
  _This feature requires NVIDIA or AMD GPU with hardware-accelerated encoding capabilities._
  
### [notification_toast]
  
- customToastAudio<br />
  default to 1<br />
  Specifies the sound to play when a toast notification is displayed.<br />
  (0) disable-muted / (1) System default / (2) Custom sound specified by user<br />
  
- toastSouvenir<br />
  default to 0<br />
  Display souvenir screenshot inside the toast (Win10 only).<br />
  (0) disable / (1) header (image crop) / (2) footer (image resized to fit) <br />
  <br />
  Example:
  
  <table >
  <tr>
  <td align="center">header</td>
  <td align="center">footer</td>
  </tr> 
  <tr>
  <td align="left"><img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/toastedSouvenir_header.gif" width="400px"></td>
  <td align="left"><img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/toastedSouvenir_footer.gif" width="400px"></td>
  </tr>
  </table>
  
  Both will show the screenshot within their toast in the action center if there is enough space.<br />
  Otherwise there will be an arrow to show/hide (collapse).<br />
  
- groupToast<br />
  default to false<br />
  Group toast by game within the Action Center

### [notification_transport]
  
- toast <br />
  default to true<br />
  Use powershell to create a Windows 8-10 toast notification.<br />
  
- winRT <br /> 
  default to true<br />
  Use Windows 10 WinRT API if available for faster toast instead of PowerShell.<br />
  
- balloon <br /> 
  default to true<br />
  Fallback to balloon tooltip on toast notification failure.<br />
  
- websocket<br />
  default to true<br />
  Broadcast achievement to all connected clients<br />
  [More info](https://github.com/xan105/Achievement-Watcher#Websocket)
  
- gntp <br />
  default to true<br />
  Send a gntp@localhost:23053 if available.<br />
  [More info](https://github.com/xan105/Achievement-Watcher#GNTP)
  
### [notification_advanced]

👮 Change these values only if you know what you are doing.<br />

- timeTreshold<br />
  default to 10 (sec)<br />
  Amount of sec an achievement is considered achieved from its timestamp value before being discarded.<br />
  
- checkIfProcessIsRunning<br />
  default to true<br />
  When an achievement file is modified; Wether to check or not if the corresponding game is running and responding.<br />
  <br />
  Both options are mainly there to mitigate false positive.<br />
  
- tick<br />
  default to 600 (ms)<br />
  Ignore file modification within specified timeframe to prevent spam of notification when a game triggers multiple file write at the same time.<br />
  Set it to 0 to disable this feature.<br />
  
- iconPrefetch<br />
  default to true<br />
  If set to false notification icon is passed as an url.<br />
  It is the underlying transport system responsability to handle the download / cache of said icon.<br />
  _For example you can see information of notification assets cached by the Windows notification system in the registry under `HKCU\Software\Microsoft\Windows\CurrentVersion\PushNotifications\wpnidm`_
  
  In some rare cases it can fail, time out, etc... resulting in a notification without any icon.
  
  <p align="center">
    <img src="https://github.com/xan105/Achievement-Watcher/raw/master/screenshot/notification_no_icon.png" width="360px">
  </p>
  
  To work around this you can set this option to *true* and watchdog will handle the download and cache by itself and will pass the file path instead of the url.
  
  Icons will be cached in `%appdata%\Achievement Watcher\steam_cache\icon\[appid]`
  
  When this option is set to true there will be an additional context menu 'Build icon notification cache' available in Achievement Watcher.
  Use this if you would like to download every game's icons beforehand.
  
- appID<br />
  If not set, default to Xbox Game Bar if available otherwise to Xbox App<br />
  Notification appID ([Application User Model ID](https://docs.microsoft.com/fr-fr/windows/desktop/shell/appids)).<br />
  Example: 
  
  |Name| AppID |
  |----|-------|
  |Xbox Game Bar|Microsoft.XboxGamingOverlay_8wekyb3d8bbwe!App |
  |Xbox App| Microsoft.XboxApp_8wekyb3d8bbwe!Microsoft.XboxApp |
  |Xbox App (Win 8)| microsoft.XboxLIVEGames_8wekyb3d8bbwe!Microsoft.XboxLIVEGames |
  
  ⚠️ You need to use a UWP AppID otherwise you won't be able to remotely load ach. img.
  
  Watchdog is by default using Xbox AppID(s) for three main reasons :
    + They are pre-shipped with Windows
    + They are pre-set to your focus assistant priority list
    + They are UWP app so we are allowed to remotely load img.

### [souvenir_custom_dir]

- screenshot<br />
	If set, override default root folder (Pictures homefolder) where screenshot souvenirs are saved.<br />
	eg: `D:\Pictures\Achievement Watcher`
	
- video<br />
	If set, override default root folder (Videos homefolder) where video souvenirs are saved.<br />
	eg: `D:\Videos\Achievement Watcher`  