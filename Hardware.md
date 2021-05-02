These are some ideas around hardware.

## gameboy

This looks like a gameboy, with a couple extra buttons. This is the primary target device for the pakemon frontend.


* $10 - [pi-zero-w](https://www.raspberrypi.org/products/raspberry-pi-zero-w/)
* $18 - [small HDMI screen](https://www.aliexpress.com/item/4000345265502.html)
* $20 - [UPS power](https://www.aliexpress.com/item/32954180664.html)
* $12 - [hub + network](https://www.amazon.com/gp/product/B078MNW25Q/ref=ppx_yo_dt_b_asin_title_o04_s00?ie=UTF8&psc=1)
* $22 - [rtl-sdr](https://www.nooelec.com/store/nesdr-nano2.html)
* $8 - [cheap USB controller](https://usa.banggood.com/DATA-FROG-Wired-USB-Gamepad-Gaming-Joypad-for-Windows7-or-8-or-10-or-MAC-Computer-Game-Controller-p-1681258.html)

- pull hub out of case, hook up to pi
- hook pi HDMI up to screen (with short HDMI cable)
- hook HDMI headphones up to amp+speaker/headphone jack
- hook UPS to pi
- plug rtl-sdr into USB hub
- use rpitx for transmit
- chop up controller to fit in gameboy form-factor or use i2c with port-expander


Or another (possibly better/cheaper plan)

- $1.50 - [16 I/O i2c bi-directional port-expander](https://www.aliexpress.com/item/4001289554149.html)
- $7 - [input board](https://www.aliexpress.com/item/32878808986.html)
- $6.50 - [GB case kit](https://www.aliexpress.com/i/32816252415.html)
- $4.75 - [cheap LCD](https://www.aliexpress.com/item/4000654251979.html) there are also touch-options for a couple bucks more. [This](https://www.aliexpress.com/item/1005001365870895.html) also costs a dollar more, but might be easier to work with, includes touch, and has 3 hardware buttons next to screen. Another option might be [this one](https://www.aliexpress.com/item/33039351669.html)
- $10 - [pi-zero-w](https://www.raspberrypi.org/products/raspberry-pi-zero-w/)
- $2 - [UPS power](https://www.aliexpress.com/item/1005001566595177.html)
- $1.50 [Nrf24l01 2.4ghz Transceiver](https://www.aliexpress.com/item/4000310539048.html)
- $1 - [i2c volt-meter](https://www.aliexpress.com/item/33047166203.html) to get battery levels. make sure software mostly sleeps (like wake and take a reading every 5s or less)

You'd also need a 18650 battery, but this gets the price ~$35 without the battery!

## keychain

This is headless device that can do badusb stuff, and be controlled from the trainer, in the field. No frontend, should be fairly autonomous and/or remote-controlled.

* $10 - [pi-zero-w](https://www.raspberrypi.org/products/raspberry-pi-zero-w/)
* $20 - [UPS power](https://www.aliexpress.com/item/32954180664.html)


## thumbdrive

- [MCU-32 virtual keyboard Badusb Leonardo USB ATMEGA32U4](https://www.aliexpress.com/item/1005001392862719.html)
- can be programmed with circuitpython or arduino to interpret ducky script directly, or pre-encode a payload for it
