# Main function
* Show state of Capslock and NumsLock in tray。
# Environment
* Viusal Stdio 2017
## How it work
* Use C#'s WinForm tray,hidden form.Use Globe Hook monitoring key，when keydown，read key map,and keep tracking keydown in 4 seconds. 
* Right Click tray icon, the first means start with system start,this will use regedit. This need administation authority,if don't have this  authority ,the program will open UAC.
## How to use
* Donwload and click,suppose to use administrator authority.
* If you want to auto start.Please right Click tray icon, select the first item.
* Right Click tray icon,the second to exit.
### Icon means
* No Key Down          ![](http://upload-images.jianshu.io/upload_images/6940610-85a53fdea6d44f5d.PNG?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* NumsLock Down![](http://upload-images.jianshu.io/upload_images/6940610-a097f5d85db688d4.PNG?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* CapsLock Down ![](http://upload-images.jianshu.io/upload_images/6940610-f90a7539a20e2893.PNG?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
* All Down             ![](http://upload-images.jianshu.io/upload_images/6940610-ec3a43830ebcaa91.PNG?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)
## Problems
* If auto start. You need UAC,may UAC will show each time when your enter system.
* Tray Icon may hidden at first time,just drag out from hidden zone.
##Release 
### V 0.9.0
* Finish the function.
