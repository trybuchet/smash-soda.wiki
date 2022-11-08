The Host Settings widget contains some new options, outlined here.

# Kiosk Mode

Smash Soda has a Kiosk Mode setting in the Host Settings widget. This allows you to set a game/application file path (and any launch parameters it requires), and if this application crashes during hosting it will automatically restarted.

It does this by automatically generating a batch file called kioskbatch.bat in the Smash Soda program folder. This batch is then automatically run when clicking the host button.

Some applications, in particular emulators like Yuzu, require you to pass additional parameters to the application. To launch Smash Bros Ultimate automatically, for example, you would have to do something like this:

**Kiosk Application Filepath**
```
C:\path\to\your\yuzu\application\yuzu.exe
```

**Kiosk Parameters**
```
-f -g "C:\path\to\your\smash\bros\game\Smash Bros Ultimate.nsp"
```

Admins and moderators can force the kiosk application to restart with the `!restart` command. Note that it will look for a process that matches the filename set in the filepath...so might cause problems if your kiosk application doesn't have aunique name!

# Hotseat

```
Warning: The hotseat is experimental and does stuff with virtual devices and gamepads, 

and so may cause your computer to crash if something goes wrong!
```

Smash Soda has a **Hotseat** setting in the **Host Settings** widget. When enabled, this will automatically swap your guests in to the gamepad 1 slot...useful for when hosting single player games!

In order for the hotseat to work correctly it's important to have the one Xbox gamepad enabled, and to have it to be the slot/ID 1 (as single player games will only work with the first gamepad). If you have your own gamepad plugged up, disconnect it before enabling the gamepad.

The hotseat system will automatically go down the list of guests in your room, giving them pad 1:

```
[HOTSEAT] | MickeyUK now has the gamepad!
```

You can set a **Hotseat Duration** in minutes which will automatically count down in the background. During this time, the **ChatBot** will say how much time the hotseat guest has left to play in regular intervals:

```
[HOTSEAT] | MickeyUK has 4 minutes left!
```

When a guest is about to be switched in to the gamepad 1 slot, they will receive a 10 second warning (so that they're not about to jump to their death!):

```
[HOTSEAT] | THE GAMEPAD WILL BE SWAPPED IN 10 SECONDS!
```

Sometimes guests are happy to spectate and want to be skipped by the hotseat system. They can be skipped by using the `!spectate` command.

```
[HOTSEAT] | MickeyUK is now spectating.
```

Sometimes a moderator might want to give the current hotseat guest a bit more time. They can do that with the `!extend` command, adding the number of minutes you wish to extend their time.

```
[HOTSEAT] | The current hotseat guest's time was extended by: 5 minutes
```