# Encore Auto Clicker

**It clicks your mouse, presses or holds your keys, and repeats what you do.** A small free auto clicker, key presser and macro recorder for Windows. It is one file, there is nothing to install, and it works without the internet.

<img src="pictures/click.png" width="420" alt="The tab Click and hold: the mouse clicks every 100 ms while Shift + W is held down"> <img src="pictures/record.png" width="420" alt="The tab Record and repeat: a recording shown as a list of steps, such as Left click at 640, 360">

- **Click** with the left, right or middle button, from 200 times per second to once a day
- **Press** a key again and again, or a mix like Shift + W
- **Hold** a mouse button or a key down
- Mouse and keyboard **at the same time**, for example hold W and click
- **Record** your clicks, drags, scrolling and keys, and **repeat** them with the same timing
- Stop with one key (F6) from every window, after a count, or after some time

## Start it

1. Download `EncoreAutoClicker.exe` from the [download page](../../releases).
2. Move it into a new folder of its own. In Downloads, it lies next to files from everywhere.
3. Double-click it.

Windows will probably say **"Windows protected your PC"**. It says that about new apps that are not signed, and this app is not signed. At first, you only see the button **Don't run**. If you trust the app, click **More info**, and the button **Run anyway** appears. The next part helps you decide.

If Smart App Control is on in your Windows 11, Windows can block the app completely. Please do not switch that protection off only for this app.

It is made for Windows 11. Windows 10 (version 1903 or newer) should work too, but that is not tested.

Did it start, or did Windows stop you? [Tell me](https://tally.so/r/RWRx2j). It takes a minute, and you need no account.

## Can you trust this app?

It works with your mouse and your keyboard, so that is a fair question.

- It only listens to what you type in other windows **while you record**. You start that yourself, and the window shows it.
- It does not use the internet.
- It saves your choices and your last recording in `%APPDATA%\Autoclicker`, and nothing else, except the recordings that you save yourself. The folder still has the old name of the app.
- It does not ask for administrator rights.
- It takes the parts of Windows that it needs only from the Windows folder, not from files that lie next to it. This is new in version 1.2.1.
- You can read all the code on this page, and make the app from it yourself, see [below](#for-programmers).
- I publish this app in two places: on [GitHub](https://github.com/yz-tools/encore-auto-clicker) and on [itch.io](https://yz-tools.itch.io/encore-auto-clicker).

Some antivirus programs warn about auto clickers in general. At VirusTotal, 67 of 69 virus scanners found nothing in version 1.2.1, among them Microsoft Defender (28 December 2026, [see the result](https://www.virustotal.com/gui/file/e705ca1ebbc671f1b80ed03a81b26514d201c5fac089ff3c8272d94965ad944c)). Two warn: SecureAge and Trapmine. They also warn about [Microsoft's old Minesweeper](https://www.virustotal.com/gui/file/bcff89311d792f6428468e813ac6929a346a979f907071c302f418d128eaaf41), so I think it is a false alarm.

## Click and hold

1. Switch on **Mouse**, **Keyboard**, or both.
2. Choose the mouse button. For the keyboard, click on the key and press the one you want. For a mix, press the keys together.
3. Choose **Click** / **Press** (again and again) or **Hold down**.
4. Choose the time between two clicks. 1000 ms is one second. The fastest is 5 ms.
5. Choose when it stops.
6. Go to the window where it should work and press **F6**. Press **F6** again to stop.

It clicks where your mouse is. It pauses while your mouse is over the Encore window, so you can always go there and click Stop.

You can also click the Start button. Then you have 3 seconds to go to the right place.

## Record and repeat

1. Open the tab **Record and repeat** and click **Record**. You have 3 seconds to go to the right place.
2. Do it once: move, click, drag, scroll and type.
3. Press **F6** to finish. Your steps appear under **Script**.
4. Press **F6** to repeat them. Press **F6** again to stop.

Good to know:

- **Do not type passwords while you record.** A recording is a normal text file without protection. **Delete** removes the last one.
- **Only open recordings from people you trust.** A recording can press any key on your PC.
- It clicks at the same places on the screen. So put the windows where they were when you recorded.
- It repeats your timing too. If a program is slower this time, a click can come too early. So wait a little longer between the steps when you record.
- The app keeps your last recording. To keep more than one, use **Save as** and **Open**.

## If something does not work

| You see | Do this |
|---|---|
| Nothing happens in one program | That program may run as administrator. Close the app, right-click `EncoreAutoClicker.exe`, and choose "Run as administrator" |
| F6 does something else in your program | Click on the key under **Start/stop key** and choose another one |
| A key stays down after you ended the app in Task Manager | Press that key once |
| The mouse does not turn the camera like in your recording | Many games read the mouse in another way. Clicks and keys should still work |

**Many online games forbid auto clickers and can block your account.** Read the rules of the game first.

## What is not tested

The app was tested on one PC with Windows 11 and one screen. A Windows computer of GitHub ran all 78 checks without a failure (28 December 2026, see [Actions](../../actions)). Not tested yet: real games, more than one screen, Windows 10, programs that run as administrator, and locking the PC while the app is running. [Tell me](https://tally.so/r/RWRx2j) if you try one of these.

## A problem or an idea?

**[Give feedback](https://tally.so/r/RWRx2j)**: four short questions, and you need no account. Your answers are not public. I cannot write back, because I do not ask who you are.

Do you want an answer? Then write to me under [Issues](../../issues). Everyone can read it there, so do not put a recording there if you typed something private in it.

Did you find a security hole? Please [tell me in private](../../security/advisories/new), so that nobody can use it before I repair it.

For Issues and for security holes, you need a GitHub account.

## For programmers

The code is C#. `source\build.cmd` makes `EncoreAutoClicker.exe` with the compiler that is already in Windows, so you do not need Visual Studio.

| File in `source\` | What it does |
|---|---|
| `Runner.cs` | The timing: pressing again and again, holding, repeating a recording, stopping |
| `Recorder.cs` | Writes down what you do while you record |
| `Recording.cs` | The steps of a recording: saving, opening, and the script in plain words |
| `Targets.cs` | Sends the mouse buttons and keys to Windows |
| `App.cs` | The window, the tab Click and hold, and the start/stop key |
| `RecordTab.cs` | The tab Record and repeat |
| `Window.xaml` | How the window looks |
| `Settings.cs` | Saves your choices |
| `Native.cs` | The list of Windows functions that the app uses |

After that, `tests\run-tests.cmd` tests the app in about two minutes. The tests move the mouse and press real keys, so do not touch the PC while they run. They do not change your saved choices or your recording.

## License

MIT, see [LICENSE](LICENSE). An AI (Claude) wrote the code and tested it.
