Welcome to the LedMatrixSPI wiki!

An Arduino library for controlling multiple 8x8 LED displays in a matrix style format using the MAX7219/7221 display drivers. It does not support 7-segment displays.

The library was written after creating a 48x32 LED dot matrix, and using the LedControl library was simply not fast enough. Initially I wrote the LedMatrix library, which uses a software SPI implementation. It was significantly faster, but displays with more than 16 8x8 displays started getting slow. Because the MAX72XX drivers use a cascading data protocol, the more driver ICs you add, the slower the refresh rate becomes.

The LedMatrix and LedMatrixSPI libraries are identical except that this library requires you to use the Arduino's SPI pins, where the LedMatrix library allows you to specify the pins used.