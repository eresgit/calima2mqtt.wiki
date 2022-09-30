Nr | Service | UUID | Characteristic | UUID | Size (bytes) | R / RW | Default value | Comments
-- | -- | -- | -- | -- | -- | -- | -- | --
1 | Generic Access Profile | 0x1800 | Device Name | 0x2A00 |   | R | "PAX Calima" |  
2 | Generic Access Profile | 0x1800 | Appearance | 0x2A01 |   | R | 0 |  
3 | Device Information | 0x180A | Manufacturer Name String | 0x2A29 |   | R | "PAX" |  
4 | Device Information | 0x180A | Model Number String | 0x2A24 |   | R | "10" | 10=Calima
5 | Device Information | 0x180A | Serial Number String | 0x2A25 |   | R | "0001000" |  
6 | Device Information | 0x180A | Hardware Revision String | 0x2A27 |   | R | "01.00" |  
7 | Device Information | 0x180A | Firmware Revision String | 0x2A26 |   | R | 0x10 | Refers to the version of STM8
8 | Device Information | 0x180A | Software Revision String | 0x2A28 |   | R | "01.00" | Refers to the version of Bluetooth-module
9 | PAX Connection | e6834e4b-7b3a-48e6-91e4-f1d005f564d3 | Pin code | 4cad343a-209a-40b7-b911-4d9b3df569b2 | 2 | W | 0 |  
10 | PAX Connection | e6834e4b-7b3a-48e6-91e4-f1d005f564d3 | Pin confirmation | d1ae6b70-ee12-4f6d-b166-d2063dcaffe1 | 1 | R | 0 |  
11 | PAX Connection | e6834e4b-7b3a-48e6-91e4-f1d005f564d3 | Fan description | b85fa07a-9382-4838-871c-81d045dcc2ff | 21 | RW | "" |  
12 | PAX Status | 1a46a853-e5ed-4696-bac0-70e346884a26 | Status (Error code) | 25a824ad-3021-4de9-9f2f-60cf8d17bded | 1 | R | 0 |  
13 | PAX Status | 1a46a853-e5ed-4696-bac0-70e346884a26 | Sensor data | 528b80e8-c47a-4c0a-bdf1-916a7748f412 | 10 | R | - |  
14 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Factory Settings Changed | 63b04af9-24c0-4e5d-a69c-94eb9c5707b4 | 1 | R | 0 |  
15 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Mode | 90cabcd1-bcda-4167-85d8-16dcd8ab6a6b | 1 | RW | 0 |  
16 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Level of fan speed | 1488a757-35bc-4ec8-9a6b-9ecf1502778e | 6 | RW |   |  
17 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Sensitivity | e782e131-6ce1-4191-a8db-f4304d7610f1 | 4 | RW |   |  
18 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Time functions | 49c616de-02b1-4b67-b237-90f66793a6f2 | 2 | RW |   |  
19 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Temp. Heat Distributor | a22eae12-dba8-49f3-9c69-1721dcff1d96 | 5 | RW |   |  
20 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Boost (and Test) | 118c949c-28c8-4139-b0b3-36657fd055a9 | 5 | RW |   |  
21 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | LED | 8b850c04-dc18-44d2-9501-7662d65ba36e | 2 | RW |   |  
22 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Automatic Cycles | f508408a-508b-41c6-aa57-61d1fd0d5c39 | 1 | RW |   |  
23 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Clock | 6dec478e-ae0b-4186-9d82-13dda03c0682 | 4 | RW |   |  
24 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Night mode | b5836b55-57bd-433e-8480-46e4993c5ac0 | 5 | RW |   |  
25 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Basic ventilation | faa49e09-a79c-4725-b197-bdc57c67dc32 | 2 | RW |   |  
26 | PAX Config | c119e858-0531-4681-9674-5a11f0e53bb4 | Reset | ff5f7c4f-2606-4c69-b360-15aaea58ad5f | 1 | W |   |  