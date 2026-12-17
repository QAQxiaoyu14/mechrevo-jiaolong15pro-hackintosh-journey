# 驱动文件上游与许可

本目录的 zip 是从实验机器的 EFI 里取出的、当时实际使用的驱动版本，只收录许可允许再分发的。每个驱动的版权归其上游作者所有；GPL / APSL 类驱动的对应源码请到上游仓库获取。许可结论逐项核对过上游仓库的 LICENSE 文件（2026-12-18）。

| 文件 | 上游 | 许可 |
| --- | --- | --- |
| AirportMtkWlan-2.4.6.zip | flxxxxddd 的 AirportMtkWlan，源自 [laobamac/SimpleMtkWlan](https://github.com/laobamac/SimpleMtkWlan) | GPL-2.0 |
| SimpleMtkBtFw-1.0.0.zip | [laobamac/SimpleMtkBtFw](https://github.com/laobamac/SimpleMtkBtFw) | GPL-3.0 |
| BlueToolFixup-2.7.3.zip | [acidanthera/BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM) | GPL-2.0 |
| RealtekRTL8111-2.4.2.zip | [Mieze/RTL8111_driver_for_OS_X](https://github.com/Mieze/RTL8111_driver_for_OS_X) | APSL-2.0 |
| XhciNudge-1.0.0.zip | [MonkaKokosowa/XhciNudge](https://github.com/MonkaKokosowa/XhciNudge) | MIT |
| VoodooPS2Controller-2.3.8.zip | [acidanthera/VoodooPS2](https://github.com/acidanthera/VoodooPS2)（含 VoodooInput 插件，[acidanthera/VoodooInput](https://github.com/acidanthera/VoodooInput)，GPL-2.0） | APSL-2.0 |
| VoodooI2C-2.9.1.zip | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)（含 VoodooGPIO、VoodooI2CServices、VoodooInput 插件） | GPL-3.0 |
| VoodooI2CHID-1.0.zip | [VoodooI2C/VoodooI2C](https://github.com/VoodooI2C/VoodooI2C) | GPL-3.0 |
| VirtualSMC-1.3.9.zip | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | BSD-3-Clause |
| SMCBatteryManager-1.3.9.zip | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | BSD-3-Clause |
| SMCLightSensor-1.3.9.zip | [acidanthera/VirtualSMC](https://github.com/acidanthera/VirtualSMC) | BSD-3-Clause |
| Lilu-1.7.3.zip | [acidanthera/Lilu](https://github.com/acidanthera/Lilu) | BSD-3-Clause |
| WhateverGreen-1.7.2.zip | [acidanthera/WhateverGreen](https://github.com/acidanthera/WhateverGreen) | BSD-3-Clause |
| BrightnessKeys-1.0.4.zip | [acidanthera/BrightnessKeys](https://github.com/acidanthera/BrightnessKeys) | BSD-3-Clause |
| RestrictEvents-1.1.7.zip | [acidanthera/RestrictEvents](https://github.com/acidanthera/RestrictEvents) | BSD-3-Clause |
| NVMeFix-1.1.4.zip | [acidanthera/NVMeFix](https://github.com/acidanthera/NVMeFix) | BSD-3-Clause |

以下驱动在完整配置里启用过，但许可不明确或作者保留权利，因此不附文件，请到上游获取：AMFIPass 1.4.1（Dhinak G，保留权利）、ECEnabler 1.0.6（上游无许可文件）、USBToolBox 1.2.0 与 UTBDefault 1.0（上游 kext 仓库无许可文件）、AppleMCEReporterDisabler 1.2（许可未明确）。

nullmoth 显卡驱动 3.4.1 是专有组件，不在本目录，经 1401 app 安装。
