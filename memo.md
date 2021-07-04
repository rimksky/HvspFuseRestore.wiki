Welcome to the HvspFuseRestore wiki!

# MEMO
[https://github.com/wokwi/attiny-hvsp-programmer](https://github.com/wokwi/attiny-hvsp-programmer)  
AVR High-voltage Serial Fuse Reprogrammer with Chip Erase function

`// See table 20-16 in the datasheet`  
`void chipErase () {`  
  `shiftOut(0b10000000, 0b01001100);`  
  `shiftOut(0b00000000, 0b01100100);`  
  `shiftOut(0b00000000, 0b01101100);`  
`}`  
