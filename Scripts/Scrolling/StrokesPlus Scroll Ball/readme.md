### StrokesPlus Scroll Ball

https://github.com/user-attachments/assets/f973d807-d68f-4000-951b-ae5c24158e76

Middle mouse button — drag the ball.  
Settings are stored in StrokesPlus Scroll Ball.json in the program root folder.  
Wheel delivery uses PostMessage(WM_MOUSEWHEEL / WM_MOUSEHWHEEL).  
Does not work in: UWP/WinUI/Store apps, games/apps using raw input, and windows that ignore synthetic wheel messages.  
In classic Win32 apps, scrolling is stepped in 120-unit notches; pixel-smooth scrolling works in Chrome/Electron/Firefox.  
