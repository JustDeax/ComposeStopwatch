<!--suppress ALL -->
![licence](https://badgen.net/static/license/Apache%202/gray)
![release](https://img.shields.io/github/v/release/JustDeax/ComposeStopwatch.svg)
![minSdk](https://badgen.net/static/minSdk/26/yellow)

> [!WARNING]
> **This project is no longer maintained.** Switch to [**Compose Clock**](https://github.com/JustDeax/ComposeClock) — a full-featured clock app that includes everything from Compose Stopwatch, fixes most of its bugs, and runs reliably.
>
> **[Download latest release](https://github.com/JustDeax/ComposeClock/releases/latest)** · [Official page](https://github.com/JustDeax/ComposeClock)

<div align="center">
  <a href="https://github.com/JustDeax/ComposeClock/releases/latest">
    <img alt="Get Compose Clock on GitHub" src="https://i.ibb.co.com/16WW8Rm/get-it-on-github.png" width="200" />
  </a>
</div>

---

<div align="center">
    <img src="./app/src/main/ic_launcher-playstore.png" width="128" height="128" style="display: block; margin: 0 auto"/>
    <h1>Compose Stopwatch</h1>
    <p>Android stopwatch in the Material You theme, designed for ease of use and best feature</p>
</div>

<div align="center">
    <div style="display: flex; flex-direction: row;">
        <a href='https://f-droid.org/packages/com.justdeax.composeStopwatch/'><img alt='Get it on F-Droid' src='https://fdroid.gitlab.io/artwork/badge/get-it-on.png' style="width:200px"></a>
        <a href='https://github.com/JustDeax/ComposeStopwatch/releases/latest'><img alt='Get it on Github' src='https://i.ibb.co.com/16WW8Rm/get-it-on-github.png' style="width:200px"></a>
    </div>
</div>

<p align="center">
  <img src="./metadata/en-US/images/phoneScreenshots/1.png" height="400">
  <img src="./metadata/en-US/images/phoneScreenshots/2.png" height="400">
  <img src="./metadata/en-US/images/phoneScreenshots/3.png" height="400">

  <img src="./metadata/en-US/images/phoneScreenshots/4.png" height="400">
  <img src="./metadata/en-US/images/phoneScreenshots/5.png" height="175">
  <img src="./metadata/en-US/images/phoneScreenshots/6.png" height="175">
</p>

### Compose Stopwatch
#### Notice! if your app version is 1.8.2 or lower, you need to uninstall the old version to update it

🔑 APK Signature Key Change Notification [click](https://justdeax.github.io/ComposeStopwatch/key-rotation)

</details>

Android stopwatch app in the Material You theme, designed for ease of use and best features

- Stopwatch Settings
  - Enable Auto Start 3 seconds after app launch with override option
  - Enable vibration for better tactile sensation
  - Select action when you tap on the clock (was before)

- Circular progress
  - Displays the progress of the current lap based on the very first one
  - A dash on the lap progress shows the previous lap

- Change theme, new themes are available
  - Dynamic theme is only available with android 12+
  - Extra Dark theme saves charging for Amoled screen

- Change orientation
  - Portrait mode has more space for laps
  - In Landscape mode, time text is larger

- Select an action when you tap on the clock that shows the time
  - Resume or pause
  - Resume or add lap
  - Resume or pause
  - If you don't want to do this, you can remove the action

- Switching notifications on/off
  - Stopwatch control in notifications
  - When switched off, the stopwatch works on ViewModel and DataStore
  - When enabled, the stopwatch works on LifecycleService and ForegroundService

- Screen Awake mode
  - Ability to watch the stopwatch without the screen falling asleep
