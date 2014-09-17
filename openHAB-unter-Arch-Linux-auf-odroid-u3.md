# Arch Linux auf SD oder eMMC Karte installieren.

## Arch Linux installieren
Hierzu einfach die Anleitung von Arch Linux ARM befolgen. Leider wird hier ein Linuxrechner benötigt. Hierzu habe ich einen Arch Linux Live-USB-Stick erstellt und an einem zweiten PC gestartet. Ein vorhandener Raspberry Pi wollte die eMMC Karte nicht richtig beschreiben.

http://archlinuxarm.org/platforms/armv7/samsung/odroid-u3

## Arch Linux einrichten
Erstmal Hostnamen und Sprache einstellen.
```Shell
echo openhab > /etc/hostname
echo LANG=de_DE.UTF-8 > /etc/locale.conf
echo KEYMAP=de-latin1-nodeadkeys > /etc/vconsole.conf
ln -s /usr/share/zoneinfo/Europe/Berlin /etc/localtime
```

System aktualisieren
```shell
pacman -Syu
```

## JDK installieren
Das JDK von Sun von [hier](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-arm-downloads-2187472.html) herunterladen und nach _/opt/jdk1.8.x_ entpacken.

## openHAB installieren
openHAB herrunterladen und nach _/opt/openhab-1.x.x_ entpacken. Ein Symlink von _/opt/openhab-1.x.x_ nach /opt/openhab_ anlegen. Dann können wir die Versionen leichter aktualisieren.

## start.sh anpassen
Da wir Java nur entpackt haben, müssen wir dies noch im openHAB Startskript _start.sh_ ändern.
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
Einfach einen Symlink von _/usr/lib/udev.so.1_ nach _/usr/lib/udev.so.0_ anlegen, dann klappt es auch mit dem Bundle _org.openhab.io.transport.hid_1.5.0.xxxxxxxxx.jar_.

```
useradd -m -G daemon -s /usr/bin/nologin openhab
chown -R :lock /var/lock/
gpasswd -a openhab uucp
gpasswd -a openhab lock
chown -cR openhab:openhab /opt/openhab-1.5.1/
```

### Javahidapi Fix
Unter Arch Linux hat ein normaler Benutzer kein Zugriff auf USB Geräte. Hierzu muss dann eine neue udev Regel hinzufügen.

Also neue Regel unter _/etc/udev/rules.de/10-local.rules_ anlegen und folgendes Eintragen. Damit erhält die Gruppe _openhab_ Zugriff auf alle USB Devices. Nicht schön, aber funktioniert.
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
Da RXTX leider Probleme mit dem _/var/lock_ Verzeichnis hat, muss dies bei jedem Start von Arch Linux gesetzt werden. Das Verzeichnis _var/lock_ wir bei jedem Start neu gesetzt.

Eine neue Datei _/etc/tmpfiles.d/legacy.conf_ anlegen.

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
