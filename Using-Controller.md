You can play NoMoskito! with a controller.  
To do so, make sure your controller is connected to your device and then start the game.  
Start a game. Then, press a button or move a joystick of your controller. You'll switch in "controller mode".  
You just have to move your mouse to take the control back with your mouse.  
You can use any button to automatically switch to next menu, or just use your swatter.  
If your controller supports it, then it will rumble when you kill a moskito.  
## Troobleshoot problems
* Make sure your controller is recognized by the system. Make it ready and launch the game after !  
* If you are using the windows precompiled version, try running ``TestController.exe`` which is in the NoMoskito! app directory.  
Or, just run ``python -m pygame.examples.joystick``. If your device is not listed, Then I can't do anything.  
Your controller is probably unsupported by pygame.  
* You can change the joystick used to move the swatter or invert it if needed. Go in the NoMoskito! app folder,  
and edit the ``controller_joystick_id.txt`` file. Then RESTART your game. The axis ids can be found using the TestController listed above.  
* If you want to play with your Nintendo Switch Joy-cons, you can. Download [BetterJoy](https://github.com/Davidobot/BetterJoy) for that.  
> Note: the ``NoMoskito! App folder/directory`` is either ``%LOCALAPPDATA%\Programs\NoMoskito!`` if you used the installer or where you extracted the zip !  
* Unfortunately, even if the latest SDL2 releases fully support Motion sensors of controllers, pygame doesn't support it for now 😭