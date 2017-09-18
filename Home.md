# AV4MS


## Feature Liste
* Version 1
** Visualisierung aller Batterieladefunktionen, die auch in der AV4MS-Webanwendung sichtbar sind.
** Nachrichtigung über abgeschlossene Ladevorgänge. Dabei Nutzung von Cloud-Messaging um Polling soweit als möglich zu reduzieren (batteriesparend für das Telefon)

* Version 2
** Identifizierung von Batterien
*** Manuelle ID-Eingabe für eingelegte Batterien in App
*** Ergänzung des AV4MS-Webservice um Datenbankfunktion
*** Alternative ID-Eingabe mit Barcode-Leser (Telefonkamera)
** Aufzeichung der Daten identifizierter Batterien
*** Behandlungsdatum
*** Lade-Entladekurven
*** Wichtige Kenndaten

* Version X (Brainstorming)
** Weitere Datenbankfunktionen
*** Eingabe Fabrikat der Akkus
*** Akkutyp
*** Entfernen (Verschrotten) von Akkus
** Zusammenstellung von Akkusätzen 
*** Assistent zum Suchen zusammenpassender Akkus
** Prädiktion der Einsatzbereitschaft von Akkus / Akkusätzen (Selbstentladung)
** Erinnerung an notwendige Wiederaufladung / Cycling abhängig vom Akkutyp

## Architektur
* Android-App zur Visualisierung, Benachrichtigung und Dateneingabe (IDs und Barcodes)
* AV4MS-Dienst als Verbindung zum Akkuladegerät
* Nutzung des bestehenden AV4MS-Webservice als Back-End für App, für
** Datenübergabe vom Ladegerät
** Cloud Messaging Server <https://developers.google.com/cloud-messaging/>
** Datenbank 

## Links
* AV4MS Python Package (Raspi, Debian-deb): <http://av4ms.fahrner.name/>
* Android Studio: <https://developer.android.com/studio/index.html>
* Über Gradle <https://stackoverflow.com/a/24828666/8593807>

