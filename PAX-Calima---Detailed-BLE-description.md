Nr | Characteristic Name | Size (bytes) | R / RW | Format | Byte | Min | Max | Definition | Active in mode | Default value after reset
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
9 | Pin code | 2 | W | Uint16 | 1-2 | 10 | 9999 | Sets the PIN to connect to the device |   | 0
  |   |   |   |   |   |   |   |   |   |  
10 | Pin confirmation | 1 | R | Uint16 | 1-2 | 0 | 1 | 1 if the PIN is OK, otherwise 0 |   | 0
  |   |   |   |   |   |   |   |   |   |  
11 | Fan description | 21 | RW | Char | 1-21 |   |   | User name of the fan |   | ""
  |   |   |   |   |   |   |   |   |   |  
12 | Status (Error code) | 1 | R | Uint8 | 1 | 0 | 10 | See error message |   | 0
  |   |   |   |   |   |   |   |   |   |  
13 | Sensor data | 10 | R |   |   |   |   |   |   |  
  |   |   |   | Uint16 | 1-2 | 0 | 1023 | Humidity level, the sensor value, no unit |   |  
  |   |   |   | Uint16 | 3-4 | 0 | 260 | Temperature is given in 1/4 degrees C |   |  
  |   |   |   | Uint16 | 5-6 | 0 | 1023 | Light level, the sensor value, no unit |   |  
  |   |   |   | Uint16 | 7-8 | 0 | 2500 | Fan speed in RPM |   |  
  |   |   |   | Uint8 | 9 | 0 | 255 | Trigger |   |  
  |   |   |   | Uint8 | 10 | 0 | 255 | Used for troubleshooting |   |  
  |   |   |   | Uint8 | 11 | 0 | 255 | Used for troubleshooting |   |  
  |   |   |   | Uint8 | 12 | 0 | 255 | Error code |   |  
  |   |   |   |   |   |   |   |   |   |  
14 | Factory Settings Changed | 1 | R | Uint8 | 1 | 0 | 1 | 0 if no changes are made since the last full reset, otherwise 1 |   | 0
  |   |   |   |   |   |   |   |   |   |  
15 | Mode | 1 | RW | Uint8 | 1 | 0 | 4 | 0 = Multi, 1 = Draft shutter, 2 = Wall switch activated, 3 = Always enabled, 4 = Heat transfer |   | 0
  |   |   |   |   |   |   |   |   |   |  
16 | Level of fan speed | 6 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint16 | 1-2 | 0 | 2400 | Speed fan, high - humidity (2100-2400) | 0, 1, 2, 3 | 2100
  |   |   |   | Uint16 | 3-4 | 0 | 2400 | Speed fan, medium level - presence (1675-2100) | 0, 1 | 1675
  |   |   |   | Uint16 | 5-6 | 0 | 2400 | Speed fan, low level (975-1675) | 0, 1, 2 | 1000
  |   |   |   |   |   |   |   |   |   |  
17 | Sensitivity | 4 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint8 | 1 | 0 | 1 | Humidity Sensitivity active, 1 = on | 0, 1 | 1
  |   |   |   | Uint8 | 2 | 1 | 3 | Humidity Sensitivity, 1 = low, 2 = medium, 3 = high | 0, 1 | 3
  |   |   |   | Uint8 | 3 | 0 | 1 | Presence Sensitivity active, 1 = on | 0, 1 | 1
  |   |   |   | Uint8 | 4 | 1 | 3 | Presence Sensitivity, 1 = low, 2 = medium, 3 = high | 0, 1 | 3
  |   |   |   |   |   |   |   |   |   |  
18 | Time functions | 2 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint8 | 1 | 0 | 10 | Delayed start (minutes) | 0, 1 | 0
  |   |   |   | Uint8 | 2 | 5 | 60 | Run time for presence (minutes) | 0, 1, 2 | 15
  |   |   |   |   |   |   |   |   |   |  
19 | Temp. Heat Distributor | 5 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint8 | 1 | 15 | 35 | Temperature limit | 4 | 25
  |   |   |   | Uint16 | 2-3 | 0 | 2400 | Speed fan, below temperature limit | 4 | 0
  |   |   |   | Uint16 | 4-5 | 0 | 2400 | Speed fan, over temperature limit | 4 | 2100
  |   |   |   |   |   |   |   |   |   |  
20 | Boost (and Test) | 5 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint8 | 1 | 0 | 1 | Function active = 1, off = 0 | all |  
  |   |   |   | Uint16 | 2-3 | 0 | 2400 | Fan speed | all |  
  |   |   |   | Uint16 | 4-5 | 0 | 900 | Time left, starting at 15x60 seconds, counts down by the fan | all |  
  |   |   |   |   |   |   |   |   |   |  
21 | LED | 2 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint8 | 1 | 0 | 8 | Ability to control LED (not used) | all |  
  |   |   |   | Uint8 | 2 | 0 | 16 | LED-mode | all | 0
  |   |   |   |   |   |   |   |   |   |  
22 | Automatic Cycles | 1 | RW | Uint8 | 1 | 0 | 3 | Level (0 = off, 1 = 30 minutes, 2 = 60 min, 3 = 90 min) | 0, 1 | 2
  |   |   |   |   |   |   |   |   |   |  
23 | Clock | 4 | RW |   |   |   |   | Aktuell tid i fläkten, räknar från 0 vid uppstart |   |  
  |   |   |   | Uint8 | 1 | 1 | 7 | weekday | 0, 1 |  
  |   |   |   | Uint8 | 2 | 0 | 23 | hour | 0, 1 |  
  |   |   |   | Uint8 | 3 | 0 | 59 | minute | 0, 1 |  
  |   |   |   | Uint8 | 4 | 0 | 59 | second | 0, 1 |  
  |   |   |   |   |   |   |   |   |   |  
24 | Night mode/Silent hours | 5 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint8 | 1 | 0 | 1 | Function active = 1, off = 0 | 0, 1 | 0
  |   |   |   | Uint8 | 2 | 0 | 23 | start hour | 0, 1 | 23
  |   |   |   | Uint8 | 3 | 0 | 59 | starting minute | 0, 1 | 0
  |   |   |   | Uint8 | 4 | 0 | 23 | final hour | 0, 1 | 6
  |   |   |   | Uint8 | 5 | 0 | 59 | final minute | 0, 1 | 0
  |   |   |   |   |   |   |   |   |   |  
25 | Basic ventilation | 2 | RW |   |   |   |   |   |   |  
  |   |   |   | Uint8 | 1 | 0 | 1 | Weekdays, 0 = disabled, 1 = active | 0 | 1
  |   |   |   | Uint8 | 2 | 0 | 1 | Weekend, 0 = disabled, 1 = active | 0 | 1
  |   |   |   |   |   |   |   |   |   |  
26 | Reset | 2 | RW | Uint8 | 1 | 0 | 255 | 0x55 resets everything except the name and mode, 0x88 reset everything | all |  