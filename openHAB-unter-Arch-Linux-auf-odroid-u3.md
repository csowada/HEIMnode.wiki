# Arch Linux auf SD oder eMMC Karte installieren.
Hierzu einfach die Anleitung von Arch Linux ARM befolgen. Leider wird hier ein Linuxrechner benötigt.
http://archlinuxarm.org/platforms/armv7/samsung/odroid-u3

## Arch Linux einrichten
```Shell
echo myhost > /etc/hostname
echo LANG=de_DE.UTF-8 > /etc/locale.conf
echo LC_COLLATE=C >> /etc/locale.conf
echo KEYMAP=de-latin1 > /etc/vconsole.conf
pacman -Syu
```
## Symlink für für udev lib anlegen
Einfach einen Symlink von _/usr/lib/udev.so.1_ nach _/usr/lib/udev.so.0_ anlegen, dann klappt es auch mit dem Bundle _org.openhab.io.transport.hid_1.5.0.xxxxxxxxx.jar_.

## JDK installieren
Das JDK von Sun von [hier](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-arm-downloads-2187472.html) herunterladen und nach _/opt/jdk1.8.x_ entpacken.

## openHAB installieren

useradd -m -G daemon -s /usr/bin/nologin openhab
chown -R :lock /var/lock/
gpasswd -a openhab uucp
gpasswd -a openhab lock


chown -cR openhab:openhab /opt/openhab-1.5.1/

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
