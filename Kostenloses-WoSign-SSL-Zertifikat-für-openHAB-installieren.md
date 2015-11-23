#

In das openhab Verzeichnis wechseln

    cd /opt/openhab

Alten Keystore löschen

    rm etc/keystore

Neuen Keystore anlegen und Fragen zu Namen und Organisation etc. ausfüllen und Passwort setzen

    /opt/jdk/bin/keytool -genkey -keyalg RSA -keystore etc/keystore -alias myopenhab

CSR Datei für WoSign erstellen

    /opt/jdk/bin/keytool -certreq -Keystore etc/keystore -alias myopenhab -file etc/openhab.csr

Inhalt der CSR Datei in die Zwischenablage kopieren und auf der WoSign als CSR einfügen. Wenn alles geklappt hat, solltet Ihr eine ZIP Datei (Bsp. ``mywebsite.com_sha256_en.zip``) heruntergeladen haben. Diese Entpacken und den Inhalt der ZIP Datei ``for Other Server.zip`` in das openhab Verzeichnis kopieren.

    root.crt
    1_cross_Intermediate.crt
    2_issuer_Intermediate.crt
    3_user_mywebsite.com

Nun müssen die Dateien in den Keystore importiert werden. Also folgendes ausführen und bei Rückfragen alles abnicken. (Ob das alles so korrekt ist kann ich nicht sagen, aber es läuft.)

    /opt/jdk/bin/keytool -import -trustcacerts -alias root -file root.crt -keystore etc/keystore
    /opt/jdk/bin/keytool -import -trustcacerts -alias 1_cross_Intermediate -file 1_cross_Intermediate.crt -keystore etc/keystore
    /opt/jdk/bin/keytool -import -trustcacerts -alias 2_issuer_Intermediate -file 2_issuer_Intermediate.crt -keystore etc/keystore
    /opt/jdk/bin/keytool -import -trustcacerts -alias myopenhab -file 3_user_mywebsite.com.crt -keystore etc/keystore

Nun bei Punkt 9 in dieser Anleitung weiter machen. 

[https://gist.github.com/jpmens/8029383#9-create-passwords-for-jettyxml](https://gist.github.com/jpmens/8029383#9-create-passwords-for-jettyxml)