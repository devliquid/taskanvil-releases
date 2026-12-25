# TaskAnvil downloads

TaskAnvil does things for you at the right time: reminders, backups, programs, scripts, and turning the computer off. Say what should happen and when, close the window, and it goes on working quietly next to the clock. It is free, with no account, ads or tracking.

Get the newest version from [Releases](https://github.com/devliquid/taskanvil-releases/releases/latest):

- **Windows:** `TaskAnvil-<version>-Setup.exe`
- **Linux:** `TaskAnvil-x86_64.AppImage`. Make it executable (`chmod +x`), then open it.

**What it needs**

- Windows 10 or 11, 64-bit, with Microsoft Edge WebView2, which Windows 11 and most Windows 10 PCs already have. Setup tells you when it is missing.
- Or 64-bit Linux, such as Linux Mint 22 or Ubuntu 24.04. The icon needs a desktop that shows tray icons; without one, tasks still run and you open the window from the app menu.

**Good to know**

- Closing the window does not stop your tasks. Quit is in the menu of the icon next to the clock.
- In Settings you choose whether it starts when you sign in, or with the computer before anybody signs in. For the second, Windows asks for permission once.
- Was the computer off or asleep when a task was due? It catches up once, or skips it; you choose for each task.
- It looks for a new version once a day (you can turn that off) and updates when you say so. Every update is checked against its SHA-256 file.
- A task can wake the computer from sleep and let it go back to sleep afterwards. Most Linux computers ask for your permission once. A computer that is turned off stays off.
- Backups are ordinary .zip files. When you save only what changed, use "Get files back" in TaskAnvil: it puts the right files together from all of them.
- Phone messages are off until you turn them on. They go through ntfy.sh, or your own ntfy server, with the name of the task, what went wrong and the name of the computer.
- Your tasks stay on your computer, in `%APPDATA%\TaskAnvil` or `~/.config/taskanvil`.
- The files are not signed, so Windows may show a "Windows protected your PC" notice the first time.

The open-source parts it uses are listed in `LICENSES.txt`, which comes with it.

More free apps: https://games.kb3dprints.com/#apps
