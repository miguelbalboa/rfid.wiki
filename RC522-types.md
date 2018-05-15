There are a few types of RC522 chips and boards.

Chip types
----------
[NXP](https://www.nxp.com/) has made RC522 chip as the heart of RFID boards. According to [datasheet](https://www.nxp.com/documents/data_sheet/MFRC522.pdf) there are two revisions of RC522, but in fact there are a few more in a wild.
The chips may (hopefully precisely) be identified by Version code obtained with reading VersionReg (37h register).
Known chips:

### MFRC522 version 0.0
software version is: [90h](https://github.com/miguelbalboa/rfid/blob/master/src/MFRC522.cpp#L343)

### MFRC522 version 1.0
software version is: [91h](https://github.com/miguelbalboa/rfid/blob/master/src/MFRC522.cpp#L346). (due to datasheet)

### MFRC522 version 2.0
software version is: [92h](https://github.com/miguelbalboa/rfid/blob/master/src/MFRC522.cpp#L349). (due to datasheet)

### Fudan Semiconductor FM17522 clone
software version is: [88h](https://github.com/miguelbalboa/rfid/blob/master/src/MFRC522.cpp#L340)

### Ultracheap Chinese board with label "RFID-RC522"
software version is: **12h**
This chip is crippled, doesn't execute all commands, [details](Chinese_RFID-RC522).

See also
--------
1. [README](https://github.com/miguelbalboa/rfid#hardware)
2. [datasheet](https://www.nxp.com/documents/data_sheet/MFRC522.pdf)
