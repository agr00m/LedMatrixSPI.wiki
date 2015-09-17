**LedMatrixSPI**(uint8_t rows, uint8_t cols)

Constructor for library. Rows and columns refer to the number of 8x8 display rows and columns. This uses the Arduino's SPI pins: MOSI, SCK, and SS. If you want to change the pins you must use the LedMatrix library.

Pins:  
• MOSI (Data) - digital pin 11  
• SCK (Clock) - digital pin 10  
• SS (chip selct/load) - digital pin 13  
