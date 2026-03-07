# Ideensammlung

## weitere Ideen 

* Zufällige Reihenfolge für Abrechnung
* Kassiererfunktion + Kassenstand + Trinkgeld
* Schnapsrundenverwaltung
* Reihenfolge pro Strafe (Pumpe+Glocke)
* Abmeldung über App + automatische Strafenverwaltung
* Couchsurfing-Feature
* Strafenupdate möglich
* König eintragen
* Zeutpunkt der strafen erfassen
* Individuelle Endpoints pP
* offene Umfragen anzeigen

## Soll und Kann unterscheidungen
### Soll
- Gruppenfunktion
- Member-Zuordnungen
- Spieldatenerfassung (Strafen)
- Strafenerfassung
  - Global und Lokal
- Statistikausführung
  - Live-Statistiken (so dass manche Strafen an Spielern zB dauerhaft angezeigt werden)
  - Userstatistiken (Pumpen, Geld etc
- Abrechnung
  - Auch Teilbeträge
- Sync an Cloud

### Kann
- Zufälliger Bild-Generator für Kegel-Bilder als Strafe für jedes Kegeln, so dass es bei jedem Kegeln neue Strafbilder gibt
- Temporäres Spiel
- Fuchsjagdmanagment
- Andere kleinere Spiele (Tannenbaum, etc)
- PayPal Integration
- NFC-Abbuchungen
- Top und Protokollfunktionen
- Belegmanagement (Soll/Ist-Übersicht)
- Webfrontend für Statistiken
- Accountverwaltung
- Überlegung wie öffentliche Statistken abgerufen werden können (Zurücksetzbare URL oder Accounts)
- Direkte Datenanbindung and die Kegelbahn 💯


# Weitere Ausführungen

## Technologiebasis
Entweder native Android-App oder eine Web-App.

Oder als Kombinierte Applikation als umsetzung mit neuen Technolgien, so dass der Main-Stack als Web-Applikation verfügbar ist, aber die jeweilge Zielplattform native unterstützung in App-Format hat. Es soll aber grundsätzlich eine Mobile- und Offline-First-App werden.

## Gruppen & User-Funktionen
Ein Kegelverein gilt als Gruppe. Man muss einen Namen festlegen und kann ein Logo hinterlegen. Es muss sicher gestellt sein, dass jeder Verein tatsächlich nur seine eigenen Daten sieht. Auch wenn mehrere Vereine nur ein Tablet nutzen.
Jeder Kegelclub ist ein Account. Offline wird hier keine Mail-Adresse benötigt, lediglich, wenn auf einen Server gesynced werden soll. Offline werden einfach alle Tresore angezeigt, die mal auf dem Tablet genutzt wurden. Wer dann Benutztername und Passwort für einen online-gesynced Verein hat, kann alles an diesem Verein ändern und einsehen und das von jedem Gerät, dass die App installiert hat und eine Online-Anbindung hat.

Jeder Benutzer wird als "leerer" User angelegt, der auch Online freigeschaltet werden kann. Dann kann dieser Nutzer seine Statistiken und Daten einsehen, jedoch nicht ändern.

## Strafenerfassung & Abrechnung
Strafen sollen für jeden Club einzeln angelegt werden können. Dabei soll zwischen globalen und lokalen Strafen unterschieden werden. Globale Strafen sind z.B. Nicht/Anwesenheitsbeitrag bzw. Sockelbetrag, Nicht erscheinen etc. alle Strafen, die nicht von einem Spiel abhängig sind. Lokale Strafen sind zB Pumpen oder Fehlwürfe, die auf ein Spiel abzielen.

Bei Strafen muss unterschieden werden, ob das geworfene für diesen Spieler gilt oder für alle anderen, außer dem Spieler, der geworfen hat.

Spieler müssen nach ihrem Anwesenheitstatus aktiviert oder deaktviert werden können.

Gastspieler sollen möglich sein. Auch mehrfache Gastspieler mit übernahme-Möglichkeit als normales Mitglied.

Urlaub und Benutzerabmelde-Service für längere Zeiträume.

Abrechnungen sollten nach jedem Kegeln passieren. Jedes Mitglied hat ein eigenes "Konto" und hat die Möglichkeit es variabel auszugleichen. Man kann den übertrag Spenden oder als "Plus" im Konto führen.

Alle Kegelkonten zusammen ergeben das Klubkonto, welches aber noch Zusatzkosten enthalten kann. Aus den Kegelkonten kann nichts ausgezahlt werden, aus dem Klubkonto jedoch schon.

Es muss beachtet werden, dass sich Preise für Strafen verändern können im Laufe eines Kegelclub-Lebens. Wenn diese gändert werden, sollen diese natürlich nicht Rückwirkend verändert werden. (Revisionen des Strafbuchs)

## Statistik
Man soll im Menü einstellen können, welche der Strafen kommuliert im Header angezeigt werden sollen. Des weiteren sollen an den Usern auch variabel einstellbar Strafen angezeigt werden können.

Für alle Strafen soll es eine Übersicht geben, die Sortierbar ist.

Für alle Spiele muss es Geld-Strafen Übersichten geben.

Es muss Jahresübersichten für die Geld-Strafen des Clubs geben.

Man sollte auf User-Basis sehen könenn, wie sich die Häufigkeit von Strafen entwickeln.