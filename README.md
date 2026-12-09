# CnC-TA-RuineCleaner

**CnC-TA-RuineCleaner** ist ein eigenständiges Tampermonkey-Script für **Command & Conquer: Tiberium Alliances**. Es ermöglicht, mehrere Ruinen innerhalb eines einstellbaren Suchradius zu finden und mit wenigen Klicks aus der lokalen Weltkartenplanung zu entfernen. Die entfernten Ruinen können während der laufenden Spielsitzung wiederhergestellt werden.

## Funktionen

- **Direkter Aufruf über das Ruinen-Kontextmenü:** Eine Ruine auf der Weltkarte anklicken und im Kontextmenü **Ruin Cleaner** auswählen.
- **Automatische Mittelpunktübernahme:** Die ausgewählte Ruine wird direkt als Mittelpunkt verwendet.
- **Automatische Suche:** Die Suche startet beim Öffnen des Ruin Cleaners. Wird der Suchradius geändert, wird die Suche automatisch erneut ausgeführt.
- **Einstellbarer Suchradius:** Der Radius kann von 1 bis 50 Feldern eingestellt werden.
- **Mehrere Suchbereiche:** Weitere Ruinen können als neue Mittelpunkte ausgewählt und gesucht werden. Die Treffer werden zusammengeführt.
- **Keine doppelten Treffer:** Überschneidungen zwischen Suchbereichen werden berücksichtigt; eine Ruine wird in der Trefferliste nur einmal geführt.
- **Entfernen und Wiederherstellen:** Gefundene Ruinen können gesammelt entfernt und über die eigene Wiederherstellungsfunktion zurückgesetzt werden.
- **Eigene Sitzungshistorie:** Ruin Cleaner verwaltet die von ihm vorgenommenen Änderungen selbst und verwendet dafür nicht die History von The Movement.
- **Einstellungen bleiben erhalten:** Suchradius, Fensterposition und manuelle Sprachauswahl werden gespeichert.
- **Mehrsprachige Oberfläche:** Deutsch, Englisch, Spanisch und Französisch. Standardmäßig wird die Spielsprache automatisch erkannt; die Sprache kann jederzeit manuell gewählt werden.
- **Kompaktes, verschiebbares Fenster:** Das Fenster kann per Titelleiste verschoben werden.

## Installation

1. [Tampermonkey](https://www.tampermonkey.net/) im Browser installieren, falls noch nicht vorhanden.
2. Die Datei **CnC-TA-RuineCleaner.user.js** aus diesem Repository öffnen.
3. In Tampermonkey auf **Installieren** klicken.
4. C&C: Tiberium Alliances neu laden.

## Verwendung

### 1. Ruin Cleaner öffnen

Eine Ruine auf der Weltkarte anklicken. Im Kontextmenü den Eintrag **Ruin Cleaner** auswählen.

Alternativ kann Ruin Cleaner über den Eintrag im Script-Menü geöffnet werden.

![Ruin Cleaner im Ruinen-Kontextmenü](Screenshot_1.png)

![Alternativer Aufruf über das Script-Menü](Screenshot_2.png)

### 2. Suchradius und Sprache einstellen

Die angeklickte Ruine wird automatisch als Mittelpunkt übernommen. Die Suche startet direkt mit dem aktuell eingestellten Radius.

Der Radius kann jederzeit geändert werden. Ruin Cleaner führt die Suche anschließend automatisch erneut aus.

Die Sprache steht standardmäßig auf **Auto**. Dabei wird die im Spiel verwendete Sprache übernommen. Bei Bedarf kann eine Sprache manuell ausgewählt werden.

![Spracheinstellung und Fenster](Screenshot_6.png)

### 3. Treffer prüfen und Ruinen entfernen

Die gefundenen Ruinen werden mit ihren Koordinaten angezeigt. Weitere Suchbereiche können durch Auswahl weiterer Ruinen hinzugefügt werden. Bereits erfasste Koordinaten werden nicht doppelt gezählt.

Mit **Ruinen entfernen** werden die gefundenen Ruinen nacheinander aus der lokalen Weltkartenplanung entfernt. Währenddessen zeigt das Fenster den Fortschritt an.

![Gefundene Ruinen vor dem Entfernen](Screenshot_3.png)

![Fortschritt beim Entfernen](Screenshot_4.png)

![Entfernung abgeschlossen](Screenshot_5.png)

### 4. Ruinen wiederherstellen

Über **Ruinen wiederherstellen** können die durch Ruin Cleaner entfernten Ruinen zurückgesetzt werden. Nach erfolgreicher Wiederherstellung schließt sich das Fenster automatisch.

## Wichtige Hinweise

- Ruin Cleaner verändert die **lokale Weltkartenplanung**. Die Änderungen werden nicht dauerhaft auf dem Server gespeichert.
- Beim erneuten Laden bzw. Neustart des Spiels wird wieder der vom Spiel gelieferte Weltzustand angezeigt. Die entfernten Ruinen erscheinen dann wieder.
- Die eigene Wiederherstellungsfunktion ist für die laufende Spielsitzung vorgesehen. Sie stellt die vom Ruin Cleaner vorgenommenen Änderungen wieder her.
- Die Sitzungshistorie von Ruin Cleaner ist unabhängig von der History von The Movement.
- Die Geschwindigkeit der Suche und Verarbeitung kann abhängig von Zoomstufe und Leistung des Browsers variieren.

## Version

**Aktuelle Version: 0.3.11**

## Repository

[Harzi66 / CnC-TA-RuineCleaner](https://github.com/Harzi66/CnC-TA-RuineCleaner)




## Lizenz

Die eigenen, von Harzi / Harzi66 erstellten Bestandteile dieses Projekts unterliegen der [Harzi Free Use License](LICENSE). Private und sonstige nicht-kommerzielle Nutzung ist kostenlos gestattet. Jede kommerzielle Nutzung dieser eigenen Bestandteile bedarf der vorherigen ausdrücklichen schriftlichen Erlaubnis von Harzi / Harzi66.

Eingebundene oder mitgelieferte Scripts, Bibliotheken, Frameworks, Assets und sonstige Fremdkomponenten sind ausdrücklich ausgenommen und behalten ihre jeweiligen Urheberrechts- und Lizenzbedingungen. Die Harzi Free Use License ersetzt oder beschränkt keine Rechte Dritter.
