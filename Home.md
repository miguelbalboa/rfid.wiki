Welcome to the MFRC522 rfid wiki!

# Hardware
## RFID readers
An RFID reader's function is to interrogate RFID tags. The means of interrogation is wireless and because the distance is relatively short; line of sight between the reader and tags is not necessary. A reader contains an RF module, which acts as both a transmitter and receiver of radio frequency signals. The transmitter consists of an oscillator to create the carrier frequency; a modulator to impinge data commands upon this carrier signal and an amplifier to boost the signal enough to awaken the tag. The receiver has a demodulator to extract the returned data and also contains an amplifier to strengthen the signal for processing. A microprocessor forms the control unit, which employs an operating system and memory to filter and store the data. The data is now ready to be sent to the network.

# Software
## ESP32 support
Explicit ESP32 support:
* https://github.com/MasZakky/rfid

## Simplified read and write data to tag
* https://github.com/pablo-sampaio/easy_mfrc522

## NDEF extension
A implementation of NDEF for MFRC522 can be found here:
* https://github.com/Gargantuanman/MFR522_NDEF (seems not maintained)
* https://github.com/BoolLi/RC522_RFID_NFC_Utilities (seems not maintained)

## DESFire extension
* https://github.com/JPG-Consulting/rfid-desfire (seems not maintained)

# Examples / Projects

## Useful code snippets
Can be found [here](https://github.com/miguelbalboa/rfid/wiki/Useful-code-snippets).

## Access control
https://github.com/esprfid/esp-rfid

# TODO's

* Software
  * Antennas
  * Passive tags
  * Active tags
  * Arduino
* Software
  * Access control
  * Simple demos
* Examples / Projects
  * Asset tracking
  * Building management
  * Home automation
  * Parking control
