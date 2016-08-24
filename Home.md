Welcome to the kingjelly wiki!
More design docs and thoughts here.

LEDscape git revision:

commit 3bd261dc86a15c11424ac164e442e5983b421dc7
Author: Yona Appletree <yona@concentricsky.com>
Date:   Sun Jun 22 22:10:13 2014 -0700

    Fixing stricmp issue


/boot/uboot/uEnv.txt:
cape_enable=capemgr.enable_partno=BB-UART
cape_disable=capemgr.disable_partno=BB-BONELT-HDMI,BB-BONELT-HDMIN




DTS DIFF

root@arm2:/opt/git/kingjelly/scripts# diff /tmp/59.dts /tmp/59.dts.old
581c581
<                       status = "okay";
---
>                       status = "disabled";
1085a1086,1105
>                       };
>
>                       slot@101 {
>                               ti,cape-override;
>                               priority = <0x1>;
>                               compatible = "ti,beaglebone-black";
>                               board-name = "Bone-Black-HDMI";
>                               version = "00A0";
>                               manufacturer = "Texas Instruments";
>                               part-number = "BB-BONELT-HDMI";
>                       };
>
>                       slot@102 {
>                               ti,cape-override;
>                               priority = <0x2>;
>                               compatible = "ti,beaglebone-black";
>                               board-name = "Bone-Black-HDMIN";
>                               version = "00A0";
>                               manufacturer = "Texas Instruments";
>                               part-number = "BB-BONELT-HDMIN";
root@arm2:/opt/git/kingjelly/scripts# diff /tmp/59.dts.old /tmp/59.dts
581c581
<                       status = "disabled";
---
>                       status = "okay";
1086,1105d1085
<                       };
<
<                       slot@101 {
<                               ti,cape-override;
<                               priority = <0x1>;
<                               compatible = "ti,beaglebone-black";
<                               board-name = "Bone-Black-HDMI";
<                               version = "00A0";
<                               manufacturer = "Texas Instruments";
<                               part-number = "BB-BONELT-HDMI";
<                       };
<
<                       slot@102 {
<                               ti,cape-override;
<                               priority = <0x2>;
<                               compatible = "ti,beaglebone-black";
<                               board-name = "Bone-Black-HDMIN";
<                               version = "00A0";
<                               manufacturer = "Texas Instruments