# HEIMnode Modul mit Raspberry Pi flashen
Wir benötigen avrdude mit einem Patch für Pin 11 GPIO am Raspberry Pi.
Das können wir hier laden [https://github.com/deanmao/avrdude-rpi](https://github.com/deanmao/avrdude-rpi). Damit können wir das Modul resetten und das Modul via Bootloader flashen.

Einfach nach der Readme einrichten und dann folgende Zeile zum flashen verwenden.

`avrdude -pm168 -carduino -P/dev/ttyAMA0 -b38400 -Uflash:w:HEIMnode-receiver.hex:a -Ueeprom:w:HEIMnode-receiver.eep:a`

Unbedingt daran denken, openhab o.Ä. zu beenden, da sonst die Serielle Schnittstelle geblockt ist.

# Virtuellen Serialport via Arduino
`sudo socat -d -d PTY,raw,link=/dev/ttyVA00 TCP:192.168.178.11:23`