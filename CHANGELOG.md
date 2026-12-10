# Changelog

## Next

- 

## 1.6.1

- Fix: Nutzung von Standardkonfiguration für die Objektklasse von LDAP-Gruppen, falls keine Umgebungsvariable gesetzt wurde

## 1.6.0

- Feature: Konfigurationsoption für die Objektklasse von LDAP-Gruppen zur besseren Unterstützung von OpenLDAP
- Fix: keine doppelte Anzeige von Mitarbeitern, die sowohl der Zugangs- als auch der Admin-LDAP-Gruppe angehören

## 1.5.0

- Feature: SSH-Schlüssel-Authentifizierung für SFTP ([#3](https://github.com/Landesarchiv-Thueringen/x-man/pull/3), danke [@weihmann](https://github.com/weihmann))
- Fix: Verzögerung bei der Anzeige der Formatverifikation

## v1.4.1

- Fix: Anzeige der Lade-Indikatoren (Spinner) beim Test des Transferverzeichnisses und Abschluss der Bewertung

## v1.4.0

- Feature: Konfigurierbare Unterverzeichnisse für gesendete Nachrichten
- Feature: Option für das ignorieren von unsicheren TLS-Zertifikaten für WebDAV hinzugefügt
- Feature: automatische Anpassung des xdomea-Namensschemas an empfangene Nachrichten
- Fix: Speicherung von WebDAV-Passwörtern mit Sonderzeichen korrigiert
- Fix: Anzeige Passwortfeld für das Transferverzeichnis angepasst
- Fix: LDAP-Anfrage zur Ermittlung von Gruppenzugehörigkeiten korrigiert
- Fix: Anmeldung mit Nutzer ohne hinterlegte E-Mail-Adresse ermöglicht
- Intern: Frontend auf Angular v22 aktualisiert

## v1.3.3

- Feature: Einlesen von Nachrichten mit verkürzten Namensschema
- Dokumentation: SBOM für Container-Images bereitgestellt
- Intern: Abfangen von Schadsoftware durch NPM-Abhängigkeiten
- Intern: Abhängigkeiten aktualisiert
- Fix: Aufführung aller Schriftgutobjekte in 0506-Nachricht inklusive Kindelemente der Paketierungsebene

## v1.3.2

- Fix: Borg Timeout angepasst

## v1.3.1

- Fix: Anzeige von Dokumenten innerhalb einer Akte
- Fix: Kleinere UI-Fixes
- Intern: Erhalt der originalen Groß-/Kleinschreibung von UUIDs aus eingehenden Nachrichten

## v1.3.0

- Feature: Integration Borg Version 2.1.0
- Fix: Suche nach Gruppenmitgliedern im LDAP

## v1.2.1

- Feature: Berichte als PDF/A-2b
- Fix: Versionsangabe
- Fix: Versionsprüfung für Borg
- Intern: Abhängigkeiten aktualisiert
- Intern: Versionen für Docker-Images festgeschrieben
- Security: Patch für https://nvd.nist.gov/vuln/detail/CVE-2025-30204

## v1.2.0

- Feature: Bewertungsbericht
- Feature: Unterstützung für tiefere Paketierungsebenen in Übernahmebericht
- Fix: Fehler beim Einlesen von nicht UTF-8 kodierten Dateinamen aus der Nachricht
- Fix: Setze Dateiname für Meta-Dateien beim Import nach DIMAG
- Fix: Kleinere UI-Fixes
- Fix: Zeitangaben teilweise in UTC
- Fix: Kompatibilität Borg Version 1.4.0
- Intern: Benutze "Import"-Ordner für Upload zu DIMAG
- Intern: Docker-Image von Server optimieren
- Intern: Abhängigkeiten aktualisiert
- Intern: Netzwerkanfragen optimiert

## v1.1.0

- Feature: Anpassbare Paketierung
- Feature: Bestätige Erhalt der Abgabe mit 0507-Nachricht (xdomea >= 3.0)
- Feature: Überarbeiteter Übernahmebericht
- Feature: Verbesserte Fehlerausgabe in verschiedenen Fällen
- Feature: Laufzeit bei Sammelpaketen für Dokumente ohne Akte oder Vorgang
- Feature: Warnung bei nicht zugeordneten Dokumenten
- Feature: Prüfsummen bei Archivierung in Dateisystem
- Feature: Archiviere Ergebnisse der Formatverifikation
- Feature: xdomea-Nachrichten an zentrale Poststelle weiterleiten
- Feature: Filtern nach Laufzeit
- Feature: Anzeige und Filter für feder- und aktenführende Organisationseinheit
- Fix: Fehler beim Übertragen von Bewertungsentscheidungen im Objekt-Baum
- Fix: Benachrichtigungen und Bestätigungen von xdomea-Nachrichten bei Fehlern
- Fix: Import nach DIMAG mit unbekannter Laufzeit
- Fix: Einstellung NO_PROXY wird nicht angewendet
- Fix: Kleinere UI-Fixes
- Fix: Fehler bei Erstellung des Übernahmeberichtes in manchen Fällen
- Fix: Löschen von unbekannten Ordnern in Transfer-Verzeichnis
- Fix: Login mit Umlauten im Nutzernamen
- Intern: Verbesserte Kompatibilität mit Podman
- Intern: Verbesserte Fehlerbehandlung beim Versenden von xdomea-Nachrichten
- Intern: Prüfe Borg-Version
- Intern: Migration zum Signals-Mechanismus in Angular
- Intern: Konfigurierbare Ports für Dienste
- Intern: Binde Volumes für persistente Daten ins Dateisystem
- Intern: Migration auf PNPM

## v1.0.0

- Feature: Formatverifikation und Archivierung können pausiert und abgebrochen werden
- Feature: Verbesserungen bei der Anzeige der Ergebnisse der Formatverifikation
- Feature: Zusätzlich angezeigtes Metadatum: Aktenplan-Titel
- Feature: Server-Konfiguration wird beim Programm-Start getestet
- Fix: Zugriff auf WebDav mit nicht-leerem Wurzel-Pfad
- Intern: Migration von PostgreSQL nach MongoDB
- Intern: Import nach DIMAG mittels BagIt
- Intern: Asynchrone API für Import nach DIMAG
- Intern: Fehlerbehandlung überarbeitet
- Intern: Automatische Seitenaktualisierung optimiert
- Intern: Abhängigkeiten aktualisiert

## v0.9.1

- Fix: Fehler bei Datenbank-Migration
- Fix: Nachricht beim Löschen nicht vollständig aus Datenbank entfernt
- Test: Automatisierter Test für kompletten Durchlauf
