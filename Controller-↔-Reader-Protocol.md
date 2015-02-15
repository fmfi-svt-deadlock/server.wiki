**Work in progress**

## How the reader works (TODO)

## Desfire card reading workflow (TODO)

## Firmware update workflow (TODO)

## Communication protocol

* Communication consists of packets
* Controller sends commands, client sends only responses. Every command generates a response. (With the exception of an ATR packet)
* Checksum byte in the packet is XOR of all other bytes in the packet.
* If numeric values larger than 1 byte are transmitted their endianness shall be little-endian

### Hardware layer

Controller communicates with the reader through an USART bus with the following settings:

  * **Baud rate:** 19 200 bauds
  * **Frame format:** 1 start bit, 8 data bits, even parity, 1 stop bit

### Packet format

    Field:  |  ID  |  Len  |     …   DATA   …     | Checksum |
    Length: |  1   |   1   |     Len (max 128)    |     1    |

### Communication timing

  * **Receive timeout**: This is the maximal time it could take to transmit a packet. It is measured from the moment the first byte was received. If the whole packet doesn't arrive within this time interval, the packet is considered corrupted (see packet `0xFF`).
    * _Receive timeout shall be 90ms_
  * **Response timeout**: This is the maximal time it could take a Reader to start sending a response. It is measured by the controller from the moment the last byte of a packet was transmitted, to the moment the first byte of a response is received. If the Reader won't start sending a response withing this time interval, it is considered unresponsive and _shall be reset_.
    * _Response timeout shall be 500ms_

### Packets

---

  * **_Name:_** _Invalid packet_
  * **ID:** `0x00`
  * **Length:** None
  * **Data:** None
  * **Description:** Universal answer to the packet with unknown id or to a packet which is not acceptable in the current state.
  * **Allowed:** Always
  * **Direction:** R → C

---

  * **_Name:_** _Answer to reset (ATR)_
  * **ID:** `0x01`
  * **Length:** 4
  * **Data:**
    * **Byte 0:** Bootloader / HW version
    * **Byte 1:** Firmware version
    * **Byte 2:** Firmware checksum
    * **Byte 3 bit 0:** Firmware checksum match 
  * **Description:** This is the first packet which is sent by reader to the controller immediately after the device was reset and bootloader has started.
  * **Allowed:** Bootloader
  * **Direction:** R → C

---

  * **_Name:_** _Continue boot_
  * **ID:** `0x02`
  * **Length:** 0
  * **Data:** None
  * **Description:** This packet is sent by Controller after the reader sent the ATR packet. It instructs the bootloader to start executing existing firmware.
  * **Allowed:** Bootloader
  * **Direction:** R ← C

---

  * **_Name:_** _Firmware upgrade_
  * **ID:** `0x03`
  * **Length:** 0
  * **Data:** None
  * **Description:** This packet can be sent while the Reader is in  the bootloader mode to commence firmware upgrade. It erases everything now present in the flash and awaits new content to write.
  * **Allowed:** Bootloader
  * **Direction:** R ← C

---

  * **_Name:_** _FW upgrade ready_
  * **ID:** `0x04`
  * **Length:** 0
  * **Data:** None
  * **Description:** The flash has been erased and now you can start sending new content.
  * **Allowed:** Upgrade
  * **Direction:** R → C

---

  * **_Name:_** _FW write_
  * **ID:** `0x05`
  * **Length:** 32
  * **Data:** 32 bytes of flash memory to write.
  * **Description:** This instructs the bootloader to write (or prepare for writing) 32 bytes to address pointed to by the internal address counter. After reception of this packet internal flash address counter will be incremented by 32 bytes. This packet is not guaranteed trigger a flash write.
  * **Allowed:** Upgrade
  * **Direction:** R ← C

---

  * **_Name:_** _FW write ack_
  * **ID:** `0x06`
  * **Length:** 0
  * **Data:** None
  * **Description:** Informs the controller that reader is ready for next _FW write_ packet or _FW update finish_.
  * **Allowed:** Upgrade
  * **Direction:** R → C

---

  * **_Name:_** _FW update finish_
  * **ID:** `0x07`
  * **Length:** 0
  * **Data:** None
  * **Description:** Finishes the firmware upgrade (triggers a flash write and flushes cache if necessary) and restarts the bootloader.
  * **Allowed:** Upgrade
  * **Direction:** R ← C

---

  * **_Name:_** _Get status_
  * **ID:** `0x08`
  * **Length:** 0
  * **Data:** None
  * **Description:** Gets status of the Reader.
  * **Allowed:** Normal, Degraded
  * **Direction:** R ← C

---

  * **_Name:_** _Set LED_
  * **ID:** `0x09`
  * **Length:** 1
  * **Data:** LED status
  * **Description:** Changes state of the LEDs. Format of data byte is the same as the corresponding byte in _ACK / Status packet_.
  * **Allowed:** Normal, Degraded
  * **Direction:** R ← C

---

  * **_Name:_** _ACK / Status_
  * **ID:** `0x0A`
  * **Length:** 3
  * **Data:**
    * System status byte
       * **[0]:** RFID Module error flag
       * **[1:7]:** Error code
    * LED status byte
       * **[0]:** RED
       * **[1]:** GREEN
       * **[2]:** BLUE
       * **[3:7]:** RFU
    * Sound status byte
       * `0x00`: No sound playback
       * `0xFF`: Infinite loop playback
       * Other: Number of remaining tones
  * **Description:** This packet reports status of the Reader, and also serves as a general ACK response from the Reader. This is also the first packet which will be sent by the reader after it has executed the main firmware (virtually serving as a response to the _Continue boot packet_).
  * **Allowed:** Normal, Degraded
  * **Direction:** R → C

---

  * **_Name:_** _Beep_
  * **ID:** `0x0B`
  * **Length:** 4n+1 (n <= 8)
  * **Data:**
    * Bytes 4k+0 and 4k+1: Period of the tone
    * Bytes 4k+2 and 4k+3: Length of the tone
    * Bytes 4n+1 (the last one): 0x01 Loop forever
  * **Description:**  Instructs Reader to beep `n` (`n ≤ 8`) tones in sequence. This packet cancels any beeping currently in progress, and is followed immediately by ACK / Status. Period is the period of the tone in microseconds (0 means silence). Length is the length of the tone in milliseconds.
  * **Allowed:** Normal, Degraded
  * **Direction:** R ← C

---

  * **_Name:_** _RFID Send_
  * **ID:** `0x0C`
  * **Length:** n (max 128)
  * **Data:** Bytes to send to the RFID module
  * **Description:** Instructs Reader to send the following bytes to the RFID Module.
  * **Allowed:** Normal
  * **Direction:** R ← C

---

  * **_Name:_** _RFID Send complete_
  * **ID:** `0x0D`
  * **Length:** n (max 128)
  * **Data:** Bytes received from the RFID module
  * **Description:** This serves as a response to _RFID Send_. It contains data received from the reader module during the transmission. The length will be the same as the length of the _RFID Send_ packet because SPI receives one byte for every byte it sends.
  * **Allowed:** Normal
  * **Direction:** R → C

---

  * **_Name:_** _Rx error_
  * **ID:** `0xFF`
  * **Length:** 0
  * **Data:** None
  * **Description:** Incorrect / incomplete packet was received. A retransmission of the last packet by the Controller **may** follow if the Reader sent the _Rx error_ packet. A retransmission of the last non-_Rx error_ packet **must** follow if the Controller sent the _Rx error_ packet. If the **Controller** receives another _Rx error_ packet as a response to the _Rx packet_ it has sent, receives a corrupted packet again or receives no response it shall **try 2 more times** to get the original packet by transmitting _Rx error_. If even the third response is corrupted, the link shall be deemed unstable, and the Reader shall be reset. If this situation occurs again immediately after the Reader reset, communication between the Reader and the Controller should cease.
  * **Allowed:** Always
  * **Direction:** R ↔ C

---

## List of shortcuts

* **ATR**: Answer To Reset
* **Rx / Tx**: Receive / Transmit
* **FW**: Firmware
* **ACK**: Acknowledge
* **RFID**: Radio-frequency identification
* **RFU**: Reserved for future use