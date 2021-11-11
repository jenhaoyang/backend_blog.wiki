* sudo apt install xfce4 xrdp  
* 選擇gdm3  

* sudo gedit /etc/xrdp/xrdp.ini
port=3389  
port=tcp://.:3389  

* port forwarding  
遠端:3389  local:5070  local:5070

參考:  
http://c-nergy.be/blog/?p=14965  
https://www.ichiayi.com/tech/ubuntu_xrdp  