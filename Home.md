# Welcome to the Setup-Androi-in-WSL2 wiki!
## 1. Install WSL2
https://microsoft.visualstudio.com/Edge/_wiki/wikis/Edge.wiki/72103/Develop-in-WSL2
## 2. Learn basics about WSL2
https://docs.microsoft.com/en-us/windows/wsl/setup/environment
## 3. Use VS Code with WSL
https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode
https://code.visualstudio.com/docs/remote/wsl
## 4. Download Android Studio  
https://microsoft.visualstudio.com/Edge/_wiki/wikis/Edge.wiki/52/Android
## 5. Download JDK and adb  
https://developer.aliyun.com/article/704959
https://microsoft.visualstudio.com/Edge/_wiki/wikis/Edge.wiki/72130/Use-ADB-in-WSL2-to-install-apk-in-windows-emulator   

**you may meet some problems as follows:**
### 1. Setup Goma: ```python goma_ctl.py ensure_start```
![image](https://user-images.githubusercontent.com/80038054/180928230-f1bbca98-90ec-4095-a120-7522e998e4a8.png)  
solution:   
  add Edge Source RW permission via: https://myaccess/identityiq/identityRequest/identityRequest.jsf#/requests  
  ask your manager to help you join the Edge China Security Group: https://idweb.microsoft.com/IdentityManagement/default.aspx  
  if still can not fix this problem, you can add```python $GOMACLIENTDIR/goma_ctl.py ensure_start``` to .bashrc(use code.bashrc can open it in vscode)  
ps: after doing all the things above, you run ```python goma_ctl.py ensure_start``` may still have the same problem, don't worry , only if you success when open ubuntu like this, you can move on to the next step.  
![image](https://user-images.githubusercontent.com/80038054/181178271-111aff68-b91e-495a-afee-0f939f17b114.png)

### 2. When you Build ```autoninja -C out/debug_x86_android android_apk_and_tests```
error: code too large  
solution: try ```gclient sync``` again.

### 3. When start Andoid Studio
![image](https://user-images.githubusercontent.com/80038054/180931701-f9f5ee44-eb1e-4ab2-afd2-a43630c7c34e.png)
solution:  
change ```sun.java2d.uiScale.enabled=false``` in idea.properties  
add ```export GDK_SCALE=0.5``` ``` export GDK_DPI_SCALE=2``` to .bashrc  
remember to ```source .bashrc```

### 4. Xlaunch error
![image](https://user-images.githubusercontent.com/80038054/180932133-a2a6a0c7-f384-4161-8dc5-855d2c20449a.png)
first allow the firewall to reach this app.  
add ```export WSL_HOST_IP=`awk '/nameserver / {print $2; exit}' /etc/resolv.conf 2>/dev/null` ```  
 ``` export DISPLAY=${WSL_HOST_IP}:0.0``` to .bashrc

### 5. adb start-server failed
try these links:  
https://microsoft.visualstudio.com/Edge/_wiki/wikis/Edge.wiki/72130/Use-ADB-in-WSL2-to-install-apk-in-windows-emulator  
https://microsoft.visualstudio.com/Edge/_wiki/wikis/Edge.wiki/72632/WSL2-adb-redirect-shortcut  
https://github.com/dorssel/usbipd-win/wiki/WSL-support

### 6. Build fails in AD
change the to the right buildtoolversion in ```build.gradle```
![image](https://user-images.githubusercontent.com/80038054/181175854-e2565bee-b966-463f-a379-e8ee60d80028.png)
add ```android:exported="true"``` in ```AndroidManifest.xml```
![image](https://user-images.githubusercontent.com/80038054/181175934-edb72dee-21c6-4ab9-8beb-afedc04731f4.png)



 