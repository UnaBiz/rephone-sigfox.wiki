# Connecting the RePhone (MediaTek MT2502A) to SIGFOX module (Snootlab TD1208R Breakout)

About the RePhone Create Kit, which contains the Xadow GSM+BLE module (MediaTek MT2502A):
* https://www.seeedstudio.com/RePhone-Kit-Create-p-2552.html
* http://wiki.seeed.cc/Rephone/
* http://wiki.seeedstudio.com/wiki/Eclipse_IDE_for_RePhone_Kit
* http://labs.mediatek.com/site/global/developer_tools/mediatek_linkit_assist_2502/whatis_2502/index.gsp
* http://labs.mediatek.com/fileMedia/download/22008eac-3fdc-4f19-b2d7-1b6aad86ea67

About the Snootlab TD1208R Breakout:


Connect the Xadow GSM+BLE (MT2502A) to the Xadow GSM Breakout (mini prototype board for accessing the MT2502A pins) as follows:

http://wiki.seeedstudio.com/wiki/Xadow_GSM_Breakout

![](http://wiki.seeedstudio.com/images/b/b3/Xadow_GSM_Breakout_Usage.png)

![](http://wiki.seeedstudio.com/images/a/a4/GSM_Breakout_for_Eclipse_IDE.png)

* Connect `5A - UART1_RX` to TD1208R `18 - TX`
* Connect `6A - UART1_TX` to TD1208R `19 - RX`
* Connect `5C - 2V8` (2.8V) to TD1208R `VDD`
* Connect `6E - GND` to TD1208R `GND`

