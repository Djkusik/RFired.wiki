# Possible problems when using Manjaro/Arch as OS
1. **ArduinoIDE version**  
Pay attention to the version of Arduino IDE -> version 1.8.9.3 has got a bug with the serial port. Downgrading to version 1.8.9.1 solves the problem.
Error when trying to upload program:
> Exception in thread "EventThread /dev/ttyUSB0" java.lang.NoSuchMethodError: java.nio.ByteBuffer.flip()Ljava/nio/ByteBuffer;

2. **Freezing boards_manager**  
I wasn’t able to download arduino-esp32 using boards_manager (download freeze, not sure if the problem was with an internet connection or based on OS). Manual install using for example guide for Ubuntu ended this issue.
> https://github.com/espressif/arduino-esp32/blob/master/docs/arduino-ide/debian_ubuntu.md 
3. **/dev/ttyUSB permissions**  
There was a funny problem with permissions for using /dev/ttyUSB*, which theoretically could be solved by adding used user to group tty/uucp (using Arduino IDE as root is not the best option), but somehow it was not enough for my computer.   
Fastest fix (need to repeat it every time after disconnecting and connecting it again):
`chmod a+rw /dev/ttyUSB{used_port}`  
**EDIT 13.01.2020:**  
After updates, everything works fine when adding a user to the correct group (remember to relogin after changing groups):  
```
sudo usermod -a -G tty user  
sudo usermod -a -G uucp user
```

# Problems with ESP32 board & RFID RC522 module
1. You cannot use the RFID RC522 module with unsoldered pins, beginner's mistake. Better buy soldering iron or loan one from your friend.

2. Trying to use 3D array for storing whole data from an RFID card/tag is not the best idea. First time when I saw backtrace on the serial port when working on this project.

# Problems with MFRC522 library
1. **Authentication timeout when using correct key**  
This is a tricky one and we still are not sure why.  
In the situation of trying to brute force authentication key (or just writing/reading to/from the tag/card in a short time with repeatable authentications), we encountered error _Authentication timeout_. After a few brainstorms why it happens, we thought that is a problem with some delay time. Wrong guess.  
We tried reconnecting to the tag/card by using library functions _PICC_RequestA_ and _PICC_ReadCardSerial_ every loop iteration.  
At first sight, it was a successful fix, but later we had a similar situation with reading (to be precise - when using _PICC_DumpMifareClassicToSerial_ from the ESP32 library).  Overwriting function with reconnecting fix happened to be a weird experience because then, every third loop iteration (of printing) was timeout error. Fast fix - reconnect only if timeout in the last connection happened.  
And now we are going to the wonderland because after every second timeout (intended) we still had timeout on the third iteration.  
```
0. Invalid key -> timeout                           0. Invalid key -> timeout
1. Invalid key -> timeout                           1. Correct key -> successful authentication
2. Correct key -> timeout
3. Correct key -> successful authentication
```  
And for now - we still do not know why it happens and how to repair it correctly (maybe it is some sort of stupid mistake which we are omitting).  
Our fix is this hacky code:  
``` C
void isTimeout(MFRC522::MIFARE_Key* key) {
  byte bufferATQA[2];
  byte bufferSize = sizeof(bufferATQA);
  
  if (timeoutFlag) {
    counter++;
    mfrc522.PICC_RequestA(bufferATQA, &(bufferSize));
    mfrc522.PICC_ReadCardSerial();
    if (counter%2 == 0) {
      mfrc522.PCD_Authenticate(MFRC522::PICC_CMD_MF_AUTH_KEY_A, 0, key, &(mfrc522.uid));
      mfrc522.PICC_RequestA(bufferATQA, &(bufferSize));
      mfrc522.PICC_ReadCardSerial();
    }
    counter %= 2;
  }
  else {
    counter = 0;
  }
}
```  
Every second timeout, we are making a fake authentication attempt that "resets" our problem. We know this is a really bad one.  
> Note: We do not want to use _PICC_HaltA_, because then we have to move our card/tag away from the module and approach it again.

2. **Different keys on different sectors + library dumping functions**  
Somehow connected with the previous one. The fastest way to read every sector from an RFID tag/card is to use library function _PICC_DumpMifareClassicToSerial_, which prints content in an elegant way, using one authentication key (we cannot pass more than one).  
Logical would be, that if not every sector is encrypted with the key which we specified, then others (which are encrypted with this key) would be printed. That is not going to work - we have to write our own function or overwrite existing one (we are discussing between us about pull request to the library) using reconnecting method or even hacky one with counters.

# Miscellaneous problems and considerations
1. **EEPROM library deprecation for ESP32**   
As per [Espressif EEPROM library README](https://github.com/espressif/arduino-esp32/blob/master/libraries/EEPROM/README.md) this way of using ESP32's memory is deprecated in favor of Preferences library, so this is what was used in Exploitable module for storing master tag UID.
2. **Tags/cards could be broken easily**  
One of our main problem was destroying tags/cards when writing the cloning function. Writing data to the card/tag is really sensitive operation, which could easily break it.  
[[https://github.com/Djkusik/RFired/raw/master/assets/broken-sector.png]]  
It is possible also to write wrong bytes, which leads to sector encrypted with an unknown key:  
[[https://github.com/Djkusik/RFired/raw/master/assets/unknown-key.png]]