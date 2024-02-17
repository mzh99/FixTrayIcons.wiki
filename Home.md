**FixTrayIcons** is a utility to fix Tray Icons in Windows 11 to always show.

**Notes:**
* Microsoft removed (unfortunately) the "Show all" options under Windows Settings, so thus this utility was born.

**How it works:**
* Iterates through all HKCU:\Control Panel\NotifyIconSettings subkeys.
* For each key, it looks at the value "IsPromoted" and sets to value=1 where needed.

**Command-line Options:**
`FixTrayIcons -aD|U [-nNameFilter] [-p]`

**-a**: D=Display current Tray settings for each app, U=Update all to show

**-n**: Include a case sensitive name filter in order to target a specific exe name. For instance, -nExplorer.exe will only target the Explorer.exe

**-p**: Pause the console output when the program is done.

You can also use forward slash as a flag prefix. `-aD -nFilter -p`

Running it interactively (**-aD**) will show you all of the potential Tray Icon programs and their current Visibility statuses.

**Example Output:**
\DriverStore\FileRepository\nv_dispi.inf_amd64_2fe7c165c5dd3267\Display.NvContainer\NVDisplay.Container.exe = Shown

\DriverStore\FileRepository\nv_dispi.inf_amd64_493585427225c794\Display.NvContainer\NVDisplay.Container.exe = Shown

\Microsoft OneDrive\OneDrive.exe = Shown

\SecurityHealthSystray.exe = Shown

\Steam\steam.exe = Hidden

\Taskmgr.exe = Hidden

\explorer.exe = Hidden

\rundll32.exe = Hidden

_Note that there may be multiple instances of the same .exe under different subkeys._

Running with **-aU** will set all hidden Tray programs to show. A summary will be displayed at the end of the output.
