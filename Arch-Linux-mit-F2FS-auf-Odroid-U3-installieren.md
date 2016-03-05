Wir folgen in groben der Installationsanleitung von https://archlinuxarm.org/platforms/armv7/samsung/odroid-u3, nur das wir zwei Paritionen anlegen, eine zum booten mit ``ext4`` und die andere mit ``f2fs``.

Die erste Partition einfach mit 50MB anlegen und den Rest für die zweite Partition. Ggfls. müssen die ``f2fs-tools`` nachinstalliert werden.

    mkfs.ext4 /dev/sdb1
    mkfs.f2fs /dev/sdb2

Nun können beide Partitionen gemountet werden. Dann werden wie in der Anleitung die Daten entpackt.

    mkdir root
    mount /dev/sdb2 root
    mkdir boot
    mount /dev/sdb1 boot

    bsdtar -xpf ArchLinuxARM-odroid-u2-latest.tar.gz -C root

    cd root/boot
    bash ./sd_fusing.sh /dev/sdb
    cd ../..

Nun kommt etwas Handarbeit auf uns zu.

Wir verschieben das ``~/root/boot`` Verzeichnis von der f2fs Partition auf die ext4 Partition, damit der Bootloader diese lesen kann.

Die Datei ``~/boot/boot/uEnv.txt`` muss überarbeitet werden. Ganz oben fügen wir folgendes ein, um von der zweiten Partition zu booten.

    root=/dev/mmcblk0p2 rw rootwait

Dann wird die ``~/root/etc/fstab`` Datei modifiziert. Ich folgendes eingetragen.

    /dev/mmcblk0p2      /              auto   defaults                           0   1
    /dev/mmcblk0p1      /boot          ext4   noatime,nodiratime,data=writeback  0   0

Dann beide Partitionen wieder unmounten und fertig ist die F2FS Änderung.