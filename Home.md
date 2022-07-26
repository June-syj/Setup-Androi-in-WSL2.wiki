# Welcome to the Setup-Androi-in-WSL2 wiki!
## 1. Install WSL2
https://microsoft.visualstudio.com/Edge/_wiki/wikis/Edge.wiki/72103/Develop-in-WSL2
## 2. Learn basics about WSL2
https://docs.microsoft.com/en-us/windows/wsl/setup/environment
## 3. Use VS Code with WSL
https://docs.microsoft.com/en-us/windows/wsl/tutorials/wsl-vscode
https://code.visualstudio.com/docs/remote/wsl
## 4.


you may meet some problems as follows:
### 1.Setup Goma: ```python goma_ctl.py ensure_start```
![image](https://user-images.githubusercontent.com/80038054/180928230-f1bbca98-90ec-4095-a120-7522e998e4a8.png)  
solution:   
  add Edge Source RW permission via: https://myaccess/identityiq/identityRequest/identityRequest.jsf#/requests  
  ask your manager to help you join the Edge China Security Group: https://idweb.microsoft.com/IdentityManagement/default.aspx  
  if still can not fix this problem, you can add```python $GOMACLIENTDIR/goma_ctl.py ensure_start``` to .bashrc(use code.bashrc can open it in vscode)
ps: after doing all the things above, you run ```python goma_ctl.py ensure_start``` may still have the same problem, don't worry , only if you success when open ubuntu like this, you can move on to the next step.
![image](https://user-images.githubusercontent.com/80038054/180931141-0e3cbd40-9ea0-4ab5-bb43-6ce9b2b3d7b0.png)


 