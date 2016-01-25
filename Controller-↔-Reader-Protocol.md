# Controller ↔ Reader Protocol

Controller and Reader are interconnected using a simple RS-232 based interface capable of supplying power to the Reader, resetting it and switching it to 'Firmware Upgrade' mode.

## Physical layer

Physically on the Reader and on the Controller there are RJ11 (6P6C) connectors. The Reader and Controller are then interconnected with 6-wire standard telephone cable. Maximum length of the cable is 3m.

#### Pinout

Pin | Function
----|---------
 1  | RST
 2  | Vcc
 3  | RxD
 4  | TxD
 5  | GND
 6  | Boot

Note that RxD and TxD pins are relative to the Reader, therefore TxD pin is the pin Reader transmits on. It should be connected to the RxD pin of the Controller.

## Electrical layer

GND and Vcc are the power supply pin. The voltage may be anywhere between +4 to +25 volts, and the Controller must have capability to supply at least 100mA of current at +5V (less at higher voltages).

RST and Boot pins are driven by the Controller. Logical signalling level on those pins is +3.3V. RST is active LOW, idle HIGH. Boot is idle LOW, active HIGH.
LOW pulse with the duration of at least (TODO figure out the exact time)ms will generate reset of the Reader.
If Boot signal is active during power-up or reset the Reader enters the 'Bootloader mode'.

RxD and TxD pins are RS-232 compatible UART communication lines, with voltage levels as specified by RS-232 standard.

## Protocol layer

TODO.