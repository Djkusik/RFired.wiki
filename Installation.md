# Prerequisites
* ESP32 board
* RFID RC522 Module
* Linux-based OS
* Arudino IDE installed

# Testing the board
Plug-in the ESP32 board to your PC. You can verify if it was detected by issuing USB-devices command. One of the entries should look like this (pay attention to Manufacturer=Silicon Labs)
<screen to be>

# Configuring Arduino IDE
In order to work with ESP32 you need to install Arduino core for the ESP32 using these instructions:

https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/boards_manager.md

Also for exploiter helpful would be Arduino ESP32 filesystem uploader:

https://github.com/me-no-dev/arduino-esp32fs-plugin

Once you do, verify that your board is working:

1. Select your board in Tools > Boards menu (in my case ESP32 Dev Module)
2. Select the appropriate port in Tools > Port (usually there is only one)
3. Open the File > Examples > WiFi (ESP32) > WiFiScan example
4. Upload it to your board
5. Open the Arduino IDE Serial Monitor at a baud rate of 115200
6. You should periodically see the list of nearby wifi networks

# Used assembly
The only difference from the image is GND and 3v3 pins, which are connected on another side:  

[[https://github.com/Djkusik/RFired/raw/master/assets/assembly-scheme.png]]  
Real photo:  

[[https://github.com/Djkusik/RFired/raw/master/assets/real-photo-exploiter.png]]

# Sofware
1. To run the software, download our repository:  
`git clone https://github.com/Djkusik/RFired.git`
2. Open project (_./RFired/exploiter/rfired/rfired.ino_) in Arduino IDE.
3. Transfer files (RFID default keys from _./RFired/exploiter/rfired/data/extended-std.keys_) using Arduino ESP32 filesystem uploader by selecting `Tools -> ESP32 Sketch Data Upload` (this operation is going to upload everything from _data_ folder to the microprocessor).
4. Click _upload_
5. Commands have to be sent over Serial port.