### Q: How do I know what COM port to use?
You can find the COM port by going into device manager and looking under `Ports (COM & LPT)`

![image](https://user-images.githubusercontent.com/58171274/208324820-ebd665f9-d3c1-421a-b480-66e81de254b6.png)

### Q: How do I make the HAM client run when my computer starts?
To do this just press `Windows + R` then type `shell:startup`

![image](https://user-images.githubusercontent.com/58171274/215429170-f6f05c88-8d8f-4a14-adf8-cdd0d200f2fd.png)

Now add a *shortcut* to HAM-WindowsGUI.exe or HAM-Headless.exe to this folder. Provided Windows is working as it should, the HAM client should open up when ever you start your computer! 

### Q: How can I find the process name? You know the one to use when mapping applications.

For [Windows 10](https://docs.celonis.com/en/how-to-discover-a-process-name-for-a-specific-application.html)

For Windows 11 open Task Manager and go to the details tab. 


### Q: Does the potentiometers value make a difference?
Nope! You can use whatever value potentiometers you want. 

### Q: Can I use an ESP or a (insert other microcontroller here)?
Maybe! Although the project isn’t verified to work on said microcontroller, there’s a good chance it will. If the microcontroller is compatible with the Arduino IDE, there's a good chance everything will work perfectly fine. However, you may also need to change the names of the analogue pins used in the firmware if your microcontroller has a different naming scheme. Test the firmware before going any further with a unverified controller. If the serial output is to the same standard as shown, there should be no issues.
