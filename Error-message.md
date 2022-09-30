Nr | Type of error | Comment | Responsibility | LED
-- | -- | -- | -- | --
0 | Nothing wrong |   |   |  
1 | No power to the fan | not implemented | Bluetooth-module |  
2 | Clock not synchronized |   | Bluetooth-module | Red light
3 | STM8 not responding |   | Bluetooth-module |  
4 | BT module is not responding | Multi-mode running | STM8 |  
5 | Motor does not work | After 30 s and the engine does not spin | STM8 |  
6 | For high temperature | The fan stops at a temperature of 60C or higher | STM8 | Red light
7 | For low temperature | Humidity detection is switched off below 10C | STM8 |  

Error 2 should only occur when a timer function is active.