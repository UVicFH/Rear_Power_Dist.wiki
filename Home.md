Welcome to the Rear_Power_Dist wiki! I've listed the steps for programming the board.

Check to make sure the arduino usb cord is functional***** (Upload arduinoISP sketch)

Using UNO - Burning Bootloader
Upload arduinoISP sketch to the mega
Hook up 5V, GND, reset, MISO, MOSI, SCK on RPD to the digital pins *******NOT ICSP HEADER**********
Use a 100 nF capacitor between 5V and reset on the mega, without this, you will get a sync error. Not necessary on the Uno
Ensure Port in Tools>Port:COM is selected to the genuino uno option
Then change Board in Tools>Board: to "Arduino/Genuino Uno" 
Set Programmer in Tools>Programmer to "Arduino as ISP"
Now burn the bootloader 

Uploading Code
Connect Tx to pin 31 (using the via nearby)
Connect Rx to pin 30 at the top of R25
(also left in MISO, MOSI, SCK, RESET)
Choose Pro 16Mhz (the right board and port)
hold down arduino reset button while uploading
If this doesn't work, try a different cord
Your board needs to be powered separately from the arduino board