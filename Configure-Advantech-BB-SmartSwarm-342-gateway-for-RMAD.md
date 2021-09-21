1. Connect the SmartSwarm 342 to internett.
1. Log on the [BB Hub](https://hub.bb-smartworx.com) and claim the device. 
1. Install the Wzzard Mesh, DustCli and NodeRed apps on the device.
1. Log on to the Smartswarm 342 LEWS using a browser (IP and default PW????)
1. Change the password
1. Open system firewall ports 8000 and 9900 on interfaces WAN0 and VPN1
1. Open the Dust CLI application
1. Change the SmartmeshIP common join key to default _(set config commonjoinkey=4455 5354 4E45 5457 4F52 4B53 524F 434B)_
1. Change the SmartmeshIP basebw to 1000 _(set config basebw=1000)_
1. Change the SmartmeshIP netid on all SmartmeshIP motes to 1981. This can be done individualy on each mote using the [SmartmeshIP Mote CLI](http://www.analog.com/media/en/reference-design-documentation/design-notes/smartmesh_ip_mote_cli_guide.pdf), or using the [SmartmeshIP Manager CLI](http://www.analog.com/media/en/reference-design-documentation/design-notes/SmartMesh_IP_Embedded_Manager_CLI_Guide.pdf) on an existing network (_exec exchNetId=1981)_
1. Configure the cellular WAN APN
1. Install OpenVPN on the RMAD server
1. Configure OpenVPN on the SmartSwarm 342 Tunnel 1