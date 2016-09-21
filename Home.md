# Connecting the RePhone (MediaTek MT2502A) to SIGFOX module (Snootlab TD1208R Breakout)

About the RePhone Create Kit, which contains the Xadow GSM+BLE module (MediaTek MT2502A):
* https://www.seeedstudio.com/RePhone-Kit-Create-p-2552.html
* http://wiki.seeed.cc/Rephone/
* http://wiki.seeedstudio.com/wiki/Eclipse_IDE_for_RePhone_Kit
* http://labs.mediatek.com/site/global/developer_tools/mediatek_linkit_assist_2502/whatis_2502/index.gsp
* http://labs.mediatek.com/fileMedia/download/22008eac-3fdc-4f19-b2d7-1b6aad86ea67

About the Snootlab TD1208R Breakout:
* http://snootlab.com/lang-en/snootlab-shields/962-breakout-td1208-connectivity-1-year-accessories-en.html
* http://snootlab.com/attachment.php?id_attachment=229
* http://rfmodules.td-next.com/modules/td1208r/
* https://s3-eu-west-1.amazonaws.com/assetstdnext/download/TD120xR+Datasheet+rev1.2.pdf
* https://s3-eu-west-1.amazonaws.com/assetstdnext/download/TDnext+RF+Modules+Reference+Manual+rev2.0.pdf

The MT2502A exposes a UART at 2.8V, which should work with the TD1208R UART that supports max 3.3V.  Only 4 connections need to be made on the TD1208R: `TX, RX, VDD / 3V3, GND`.

Connect the Xadow GSM+BLE (MT2502A) to the Xadow GSM Breakout (mini prototype board for accessing the MT2502A pins) as follows:

http://wiki.seeedstudio.com/wiki/Xadow_GSM_Breakout

![](http://wiki.seeedstudio.com/images/b/b3/Xadow_GSM_Breakout_Usage.png)

![](http://wiki.seeedstudio.com/images/a/a4/GSM_Breakout_for_Eclipse_IDE.png)

0. Connect MT2502A `5A - UART1_RX` to TD1208R `18 - TX`
0. Connect MT2502A `6A - UART1_TX` to TD1208R `19 - RX`
0. Connect MT2502A `5C - 2V8` (2.8V) to TD1208R `VDD / 3V3`
0. Connect MT2502A `6E - GND` to TD1208R `GND`

Follow the instructions here to install the Eclipse IDE for RePhone and flash the RePhone:

http://wiki.seeedstudio.com/wiki/Eclipse_IDE_for_RePhone_Kit

Compile the code in the run-uart folder in this repo into run-uart.vxp. Copy to RePhone and reboot.  The RePhone LED will slowly change between green and blue every 5 seconds.

The main program is here:

https://github.com/UnaBiz/rephone-sigfox/blob/master/run-uart/main.c

![](https://github.com/UnaBiz/rephone-sigfox/blob/master/images/device.png)