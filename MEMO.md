
# OutTransfer() breaks first byte of data when NAK
https://github.com/felis/USB_Host_Shield_2.0/issues/462

OutTransfer() have to write only first byte into FIFO again when it gets NAK and resends data, according to Maxim Application Note 4000.

https://www.maximintegrated.com/en/app-notes/index.mvp/id/4000

Arduino SPI API transfer(buffer, size) used in bytesWr() is destructive and overwrites the buffer to receive data from slave. This is not what users and other parts of library expect and we have to keep buffer untouched there.

https://github.com/arduino/ArduinoCore-avr/blob/3ba80468d56485f9a078dbd0854b80beaacbcbd4/libraries/SPI/src/SPI.h#L244-L257

https://github.com/felis/USB_Host_Shield_2.0/blob/5c303ed62c29d8088d1b113870715b9d198d1cb4/usbhost.h#L219-L269

Meanwhile, UHS3's bytesWr() is undestructive and it won't mess up OutTransfer() when NAK occurs.

https://github.com/felis/UHS30/blob/6f78c4e486be9033b79e8b3eaf1972e8cf5a95cd/libraries/UHS_host/USB_HOST_SHIELD/USB_HOST_SHIELD_INLINE.h#L80-L96

We have to make UHS2's byteWr() nondestructive like UHS3.