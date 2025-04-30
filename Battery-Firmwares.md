# BMS 3008
MCU3_LVESS0324A29N01_3008.bin
LVESS0324A29N01_3008.bin


Changelog:

![PHOTO-2025-03-02-14-53-14](https://github.com/user-attachments/assets/7cd2b8ca-6410-499d-9f2e-c01cf9c1c60e)
![PHOTO-2025-03-02-14-53-14 2](https://github.com/user-attachments/assets/f72c1cda-7146-4c76-8f83-60de2c95f859)
![PHOTO-2025-03-02-14-53-15](https://github.com/user-attachments/assets/84b21eaf-fe93-4e3b-b393-c7b4308c07d9)

# BMS 200C

1. Add Penghui 119F_L 1P and 2P battery cell types, MAP table
2. Fix the high temperature value when the SOC of the Rui Pu MAP table is 100%
3. Modify PCS version number to 200C
1. Fix the issue where the upper limit of SOC current integration reaches 100% when the voltage is less than 3.6V due to capacity decay
1. Synchronous hybrid and parallel upgrade function
Synchronous mixing and parallel machine usage related functions:
1. Added system cell type consistency check function, only executed by the host
2. The consistency flag of the system battery cell type is sent to the slave through 803 frames
If the system battery cell inconsistency flag is set to TRUE, the insulation function will not be activated
If the system battery cell inconsistency flag is set to TRUE, the system charging/discharging request current will be based on the lowest standard multiplied by the number of system battery packs
1. PCS requests to modify the charging current limit to limit the current according to the onboard threshold
1. Modify the current offset to 30000
2. Restore PCS version number to 200C
1. Fix counter overflow issue
1. Optimize the way to adjust AFE parameters when setting overcurrent recovery values on the upper computer