1.install Oracle VM virtualbox

2.install Oracle VM virtualbox extention for USB

3.import VManager_2017-03-02.ova

4.aktivate USB 3.0 and konfigurer USB filters

5.install node.js

6.install node-red - "sudo npm install -g --unsafe-perm node-red"

7.install node.je package request - "sudo npm install -g request"

8.update /usr/lib/node_modules/node-red/setting.js with "request:require('request')" inside functionGlobalContext: {}

9.install node-red nodes:
 
	node-red-dashboard
	node-red-contrib-https
	node-red-node-ui-table
	node-red-contrib-multipart-stream-decoder
     node-red-contrib-counter
     node-red-contrib-deadmanswitch
     node-red-contrib-http-request

10.install node-red flow: RMAD gateway - Vmanager script

11.update all https nodes with basic authentification (dust/dust)

12:Change the SmartmeshIP basebw to 1000

13.Change the SmartmeshIP NetId to 1981