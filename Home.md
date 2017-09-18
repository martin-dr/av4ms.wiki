# AV4MS


## Featureliste
### Version 1
* Visualisierung aller Akkuladerdaten die auch in der AV4MS-Webanwendung sichtbar sind.
* Benachrichtigung über abgeschlossene Ladevorgänge. Dabei Nutzung von Cloud-Messaging um Polling soweit wie möglich zu reduzieren (Schonung der Telefonbatterie)
* Mehrsprachigkeit 
* Benutzerauthentifizierung, SSL-Verbindung bei entsprechender Serverkonfiguration und Freigabe 

### Version 2
* Identifizierung von Batterien: Zunächst manuelle ID-Eingabe für eingelegte Batterien in App
* Alternative ID-Eingabe mit QR-Code/Barcode-Leser (Telefonkamera)
* Ergänzung des AV4MS-Webservice um Datenbankfunktion
* Aufzeichung der Daten identifizierter Batterien
* Aufzuzeichnende Daten: Behandlungsdatum, Strom-Spannungsdaten über die Zeit der Behandlungsvorgänge
* Visualisierung von Lade-/Entladekurven

### Version X (Brainstorming)
* Vergleich von Lade-Entladekurven über mehrere Behandlungsvorgänge (visuell)
* Eingabe und Speichern des Akkutyps
* Eingabe und Speichern des Fabrikats der Akkus
* Entfernung von Akkus aus Datenbank
* Ertüchtigung des AV4MS-Servers, Daten mehrerer Ladegeräte einzulesen (Einsammeln per TCP von anderen Instanzen), um die Daten mehr als eines Geräts in einer Datenbank konsolidieren zu können.
* Mehrere Benutzer, Rechtekonzept (fraglich ob notwendig. Evtl. zu Demozwecken Nur-Leserecht)
* Diverse Assistenzfunktionen:
* Zusammenstellung von Akkusätzen 
* Erinnerung an empfohlene Wiederaufladung / Cycling (abhängig vom Akkutyp)
* Erkennung abgängiger Akkus
* Weitere Empfehlungen aufgrund analysierter Daten
* Markierung, ob Akku benutzt wurde (nach Einlegen, direkt nach Scan des QR-Codes): Berechnung einer Selbstentladungskurve, da letzter Ladezeitpunkt bekannt war
* Prädiktion der Einsatzbereitschaft von Akkus / Akkusätzen (aufgrund vorher erkannter Selbstentladung / oder Akkutyp)

## Einschränkungen
* Mindestversion von Android ist 5.
* Derzeit nicht geplant ist eine Unterstützung des iPhones. Durch die mehrheitliche Verlagerung der Programmlogik in das Back-End ist eine App hierfür jedoch nicht sehr schwierig zu entwickeln.
* Lokalisierung zunächst nur für Deutsch und Englisch

## Architektur

Dreischichtige Architektur:
* App als Front-End mit minimaler Logik zur Visualisierung, Dateneingabe und Anwenderbenachrichtigung
* Verbindung der App mit Webservice, auf dem der Großteil der Geschäftslogik läuft (Erweiterung vorhandener AV4MS-Python-Webservice)
* Datenbank (SQLite) und Ladegerät

Nutzung des bestehenden AV4MS-Webservice als Back-End der App, für
* Datenübergabe vom Ladegerät
* Cloud Messaging Server <https://developers.google.com/cloud-messaging/>
* Datenbank 


## Links
* AV4MS Python Package (Raspi, Debian-deb): <http://av4ms.fahrner.name/>
* Android Studio: <https://developer.android.com/studio/index.html>
* Über Gradle <https://stackoverflow.com/a/24828666/8593807>

