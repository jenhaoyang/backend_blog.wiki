一個master process:處理設定檔、管理worker processes  
多個worker processes:處理request，可以在設定檔調整  

設定檔位置:/usr/local/nginx/conf 或是 /etc/nginx 或是 /usr/local/etc/nginx

控制nginx:  nginx -s _signal_

_signal_ 有下列幾種
* stop:強制停止
* quit:緩和停止
* reload: 再次讀取設定檔
* reopen:再次打開log files

## 設定檔
simple directive:一個指令和參數並以;結尾

block directives:以大括號{ } 包住一組指令，如果block directives裡面還有用大括號包住的指令，這些指令叫做context 

指令放在任何contexts 以外的地方就稱為放在main context，例如events 和http放在main context， server 在 http裡面, location在server裡面