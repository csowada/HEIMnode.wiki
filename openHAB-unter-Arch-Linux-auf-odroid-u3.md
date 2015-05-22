# Arch Linux auf SD oder eMMC Karte installieren.

## Arch Linux installieren
Hierzu einfach die Anleitung von Arch Linux ARM befolgen. Leider wird hier ein Linuxrechner benötigt. Hierzu habe ich einen Arch Linux Live-USB-Stick erstellt und an einem zweiten PC gestartet. Ein vorhandener Raspberry Pi wollte die eMMC Karte nicht richtig beschreiben.

http://archlinuxarm.org/platforms/armv7/samsung/odroid-u3

## sshd keys generieren
Bei mir wurden nur leere keys angelegt und sshd startete deshalb nicht. Dazu nehmen wir ``key-gen``.

## eth0 startet nicht
Wollte auch nicht, per systemd installieren.

## MAC Adresse ändert sich immer
Das ausführen
```
ifconfig eth0 down
rmmod smsc95xx
rm /etc/smsc95xx_mac_addr
modprobe smsc95xx
rmmod smsc95xx
modprobe smsc95xx
reboot
```

## Arch Linux einrichten
Erstmal Hostnamen und Sprache einstellen. [Hier](https://wiki.archlinux.de/title/Arch_Linux_auf_Deutsch_stellen) gibt es mehr Infomationen dazu.
```Shell
echo openhab > /etc/hostname
echo LANG=de_DE.UTF-8 > /etc/locale.conf
echo KEYMAP=de-latin1 > /etc/vconsole.conf
ln -s /usr/share/zoneinfo/Europe/Berlin /etc/localtime
```

Dann mussen wir noch die _Locals_ gnerieren lassen. Dazu in der Datei ``/etc/locale.gen`` den Eintrag ``de_DE.UTF-8 UTF-8`` auskommentieren und anschließend den Befehl ``locale-gen`` ausführen.

Danach einfach mal den Rechner neu starten.

System aktualisieren
```shell
pacman -Syu
```

## JDK installieren
Das JDK von Sun von [hier](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-arm-downloads-2187472.html) herunterladen und nach ``/opt/jdk1.8.x`` entpacken.

## openHAB installieren
openHAB herunterladen und nach ``/opt/openhab-1.x.x`` entpacken. Ein Symlink von ``/opt/openhab-1.x.x`` nach ``/opt/openhab`` anlegen. Dann können wir die Versionen leichter aktualisieren.

## start.sh anpassen
Da wir Java nur entpackt haben, müssen wir dies noch im openHAB Startskript ``start.sh`` ändern.
````
java $debug_opts -Xmx1024M ........
````
ändern wir in
````
/opt/jdk1.8.0/bin/java $debug_opts -Xmx1024M ........
````

## openHAB als root starten
```
cd /opt/openhab
./start.sh
```
Damit läuft openHAB erst mal.

# Weiteres

## Symlink für für udev lib anlegen
Einfach einen Symlink von ``/usr/lib/libudev.so.1`` nach ``/usr/lib/libudev.so.0`` anlegen, dann klappt es auch mit dem Bundle ``org.openhab.io.transport.hid_1.5.0.xxxxxxxxx.jar``.

```
useradd -m -G daemon -s /usr/bin/nologin openhab
chown -R :lock /var/lock/
gpasswd -a openhab uucp
gpasswd -a openhab lock
chown -cR openhab:openhab /opt/openhab-1.5.1/
```

### Javahidapi Fix
Unter Arch Linux hat ein normaler Benutzer kein Zugriff auf USB Geräte. Hierzu muss dann eine neue udev Regel hinzufügen.

Also neue Regel unter ``/etc/udev/rules.de/10-local.rules`` anlegen und folgendes Eintragen. Damit erhält die Gruppe ``openhab`` Zugriff auf alle USB Devices. Nicht schön, aber funktioniert.
```
SUBSYSTEM=="usb", GROUP="openhab", MODE="0660"
```

Gleichzeitig kann man natürlich auf die USB-Seria-Adapter fest binden. Hier ein Beispiel.

```
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="FTHEAOSN", SYMLINK+="ttyUSB_CA"
SUBSYSTEM=="tty", ATTRS{idVendor}=="0403", ATTRS{idProduct}=="6001", ATTRS{serial}=="AH010M31", SYMLINK+="ttyUSB_HN"
SUBSYSTEM=="tty", ATTRS{idVendor}=="2341", ATTRS{idProduct}=="003b", ATTRS{serial}=="649363339363512020B1", SYMLINK+="ttyUSB_EB"
```

### RXTX Serial /var/lock Fix
Da RXTX leider Probleme mit dem ``/var/lock`` Verzeichnis hat, muss dies bei jedem Start von Arch Linux gesetzt werden. Das Verzeichnis ``var/lock`` wir bei jedem Start neu gesetzt.

Eine neue Datei ``/etc/tmpfiles.d/legacy.conf`` anlegen.

```shell
# /etc/tmpfiles.d/legacy.conf
# Type Path Mode UID GID Age Argument
d /var/lock 0775 root lock - -
d /var/lock/lockdev 0775 root lock - - 
```

## Service anlegen

## start.sh anpassen
- Serielle Schnittstellen angeben
- Java Pfad anpassen

## Service Benutzer anlegen

## SSH-Authentifizierung mit Schlüsselpaaren
https://wiki.archlinux.de/title/SSH-Authentifizierung_mit_Schl%C3%BCsselpaaren