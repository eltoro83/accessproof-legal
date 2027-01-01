# Datenschutzerklärung — AccessProof für Jira

Stand: 1. Januar 2027

Verantwortlich: Pascal Stier, c/o Akteno#2742, Am Hauptbahnhof 12, 60329 Frankfurt am Main, Deutschland
Kontakt: jira@pascalstier.de

## 1. Zweck der App

AccessProof liest Jira-Projektdaten, um Administratoren einen Zugriffsnachweis zu erstellen: welche Nutzer welche Rechte haben, woher diese Rechte stammen und wann zuletzt gearbeitet wurde. Die App ändert keine Jira-Daten.

## 2. Welche Daten verarbeitet werden

Beim Aufruf einer Prüfung liest die App über die Atlassian-REST-API:

- Projektname, Projektschlüssel und Projekt-ID
- Berechtigungsschemata, Projektrollen, Gruppen und deren Mitglieder
- Anzeigenamen, Account-IDs und – sofern der Schalter „E-Mail-Adressen anzeigen" aktiv ist – E-Mail-Adressen der Nutzer mit Projektzugriff
- Zeitstempel der letzten Aktivität je Nutzer
- Sicherheitsstufen des Projekts

## 3. Wo die Daten verarbeitet werden

Die Verarbeitung findet ausschließlich auf der von Atlassian betriebenen Forge-Plattform statt, in der Datenresidenz-Region der jeweiligen Jira-Instanz. Die App ruft keine externen Dienste auf, verwendet kein Analytics und setzt keine Cookies.

Der CSV-Export wird im Browser erzeugt; die Datei entsteht lokal und wird nicht an uns übertragen.

## 4. Speicherung

Die App speichert in der Version 1 keine Prüfergebnisse dauerhaft. Es fallen lediglich zwei flüchtige Speicherstände an:

- ein Zwischenspeicher für den Lizenzstatus (Forge-Funktionsspeicher, maximal zehn Minuten)
- das Ergebnis einer Prüfung im Arbeitsspeicher der Browser-Sitzung, bis die Seite verlassen wird

Mit späteren Versionen, die Berichtsverläufe anbieten, werden Prüfergebnisse in der Forge-Speicherung der jeweiligen Instanz abgelegt. Diese Erklärung wird dann vor Veröffentlichung angepasst.

## 5. Rechtsgrundlage

Art. 6 Abs. 1 lit. b DSGVO (Vertragserfüllung) für den Betrieb der App, Art. 6 Abs. 1 lit. f DSGVO (berechtigtes Interesse an Zugriffstransparenz und Auditierbarkeit) für die Erstellung der Nachweise.

## 6. Empfänger

Atlassian als Betreiber der Plattform. Eine Weitergabe an sonstige Dritte findet nicht statt.

## 7. Rechte der betroffenen Personen

Auskunft, Berichtigung, Löschung, Einschränkung der Verarbeitung, Datenübertragbarkeit und Widerspruch nach Art. 15–21 DSGVO, jederzeit über jira@pascalstier.de. Beschwerde bei der zuständigen Aufsichtsbehörde ist möglich.

## 8. Dauer

Personenbezogene Daten bleiben so lange lesbar, wie sie in Jira gespeichert sind. Die App führt keine eigene Kopie.

## 9. Änderungen

Änderungen dieser Erklärung werden an dieser Stelle veröffentlicht.

---

# Privacy Policy — AccessProof for Jira

Last updated: 1 January 2027

Controller: Pascal Stier, c/o Akteno#2742, Am Hauptbahnhof 12, 60329 Frankfurt am Main, Germany — jira@pascalstier.de

AccessProof reads Jira project data to produce an access report: which users hold which permissions, where those permissions originate, and when they were last active. The app does not modify Jira data.

**Data processed:** project name, key and ID; permission schemes, project roles, groups and members; display names, account IDs and, if the e-mail toggle is on, e-mail addresses of users with access; last activity timestamps; security levels.

**Where:** exclusively on Atlassian's Forge platform, in the data residency region of the Jira instance. No external services, no analytics, no cookies. The CSV export is generated in the browser and never uploaded.

**Storage:** no persistent storage of results in version 1. Only a licence-status cache (max. 10 minutes) and the in-memory result of the current browser session.

**Legal basis:** Art. 6(1)(b) and (f) GDPR. **Recipients:** Atlassian. **Rights:** access, rectification, erasure, restriction, portability, objection via jira@pascalstier.de, plus complaint to a supervisory authority.
