# Sprite Bus and Shift Registers
![image](https://user-images.githubusercontent.com/13053976/80641736-8732dc80-8a22-11ea-9d1d-236d84658c11.png)

## Detail of Shift Register Logic
![image](https://user-images.githubusercontent.com/13053976/80642997-9adf4280-8a24-11ea-9964-609153aa69ee.png)

Note that with the sprites, the output is reset to zero on a new scanline, and the shift register is loaded with zeroes as pixels are shifted out. This means the priority encoder does 'know' where the sprite begins or ends -- it's presumed to cover the whole scanline.

Horizontal match in OCS is against lores pixels which count on color clocks (3.58MHz). Hires and superhires position of sprites can be seen as a "fractional counter" of two extra bits. That is, HPOS is a 9-bit in 140ns resolution.