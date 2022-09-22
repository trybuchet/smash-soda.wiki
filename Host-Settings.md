The Host Settings widget contains some new options, outlined here.

# Kiosk Mode

Smash Soda has a Kiosk Mode setting in the Host Settings widget. This allows you to set a game/application file path (and any launch parameters it requires), and if this application crashes during hosting it will automatically restarted.

It does this by automatically generating a batch file called kioskbatch.bat in the Smash Soda program folder. This batch is then automatically run when clicking the host button.

Some applications, in particular emulators like Yuzu, require you to pass additional parameters to the application. To launch Smash Bros Ultimate automatically, for example, you would have to do something like this:

Kiosk Application Filepath

C:\path\to\your\yuzu\application\yuzu.exe

Kiosk Parameters

-f -g "C:\path\to\your\smash\bros\game\Smash Bros Ultimate.nsp"