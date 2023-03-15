# [gbrl.h](https://github.com/SHAR-K/Grbl_Esp32/tree/main/Grbl_Esp32/src/grbl.h)
以下为该文件所包含了所有的库，逐步进行分析

`//#include <sdkconfig.h>`  
[`#include <Arduino.h>`](https://github.com/SHAR-K/Grbl_Esp32/wiki/Arduino.h)  
[`#include <EEPROM.h>`](https://github.com/SHAR-K/Grbl_Esp32/wiki/EEPROM.h)  
```
#include <driver/rmt.h>
#include <esp_task_wdt.h>
#include <freertos/task.h>
#include <Preferences.h>

#include <driver/timer.h>
//我的--------------------

#include "buzzer.h"
#include "motionsensor.h"
#include "flame.h"
#include "ADXL345.h"



// Define the Grbl system include files. NOTE: Do not alter organization.
#include "Config.h"
#include "NutsBolts.h"

#include "Defaults.h"
#include "Error.h"
#include "WebUI/Authentication.h"
#include "WebUI/Commands.h"
#include "Probe.h"
#include "System.h"

#include "GCode.h"
#include "Planner.h"
#include "CoolantControl.h"
```
[`#include "Limits.h"`](https://github.com/SHAR-K/Grbl_Esp32/wiki/Limits.h)  
#include "MotionControl.h"
#include "Protocol.h"
#include "Uart.h"
#include "Serial.h"
#include "Report.h"
#include "Pins.h"
#include "Spindles/Spindle.h"
#include "Motors/Motors.h"
#include "Stepper.h"
#include "Jog.h"
#include "WebUI/InputBuffer.h"
#include "Settings.h"
#include "SettingsDefinitions.h"
#include "WebUI/WebSettings.h"

#include "UserOutput.h"

[`#include <Wire.h>`](https://github.com/SHAR-K/Grbl_Esp32/wiki/Wire.h)  

// Do not guard this because it is needed for local files too
#include "SDCard.h"

#ifdef ENABLE_BLUETOOTH
#    include "WebUI/BTConfig.h"
#endif

#ifdef ENABLE_WIFI
#    include "WebUI/WifiConfig.h"
#    ifdef ENABLE_HTTP
#        include "WebUI/Serial2Socket.h"
#    endif
#    ifdef ENABLE_TELNET
#        include "WebUI/TelnetServer.h"
#    endif
#    ifdef ENABLE_NOTIFICATIONS
#        include "WebUI/NotificationsService.h"
#    endif
#endif

#include "I2SOut.h"
```