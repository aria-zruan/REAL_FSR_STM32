# FSR STM32 Guide

This folder contains code for FSR hardware. All the FSR are connected to ADCs on an STM32. Here are the steps to follow through to build, upload, and test the connection and communication.

## Pinout

![STM32 FSR pinout](./pinout.png)

## Build
```bash
make
```

## Upload
Once the STM32 is connected to the host laptop with ST-link, you can upload by the following command.
```bash
openocd -f interface/stlink-v2.cfg -f target/stm32f0x.cfg -c "program build/FSR_STM32.hex verify reset exit"
```

## Test
To test, connect the STM32 to laptop via UART to USB. 
```bash
ls /dev/tty* # identify port
screen /dev/tty<port> 38400
```
To exit screen, ```ctrl + A, ctrl + K, y```.