# Notenraum · Downloads

Öffentliche Laufzeitdateien für **Notenraum**, die Offline-Notenverwaltung für
Lehrkräfte: Klassenarbeiten, Bewertungen und Rückmeldungen pro Kurs erfassen,
ausrechnen und als PDF, Word oder Excel ausgeben. Ohne Konto, ohne Server.

Der Programmcode liegt in einem privaten Repository. Hier stehen nur die Dateien, die
für die Erstinstallation und für die automatische Aktualisierung gebraucht werden.

## Herunterladen

Die aktuelle Fassung: [releases/latest](https://github.com/siggolis/notenraum-releases/releases/latest)

| Datei | Verwendung |
|---|---|
| `Notenraum_<Fassung>_Setup.exe` | Installationsprogramm, ohne Administratorrechte, deutsche Oberfläche |
| `latest.json` | Update-Manifest; liest das Desktop-Programm selbst |

Voraussetzung ist die Microsoft Edge WebView2 Runtime auf Windows 10 oder 11, 64 Bit.
Das Installationsprogramm kann sie bei Bedarf nachladen.

## Automatische Aktualisierung

Das Desktop-Programm fragt beim Start und auf Wunsch im Bereich
*Speicherung & Wiederherstellung → Aktualisierung* nach einer neuen Fassung. Es liest
`latest.json`, lädt die dort angegebene Datei und prüft sie gegen einen mitgelieferten
Schlüssel. Ein ungeprüftes Paket wird nicht installiert. Zum Einrichten schließt sich das
Programm und startet anschließend neu; der Arbeitsstand wird vorher gesichert.

Bei einer älteren installierten Fassung kannst du „Vor der Installation deinstallieren“
wählen oder die neue Fassung direkt darüber installieren lassen. Beides lässt deine
Projektdateien unberührt.

Die portable Fassung und die Browser-Version aktualisieren sich nicht selbst.

## Hinweise

- Die Programmdateien sind nicht digital signiert. Windows zeigt deshalb einen Hinweis
  auf einen unbekannten Herausgeber.
- Der Arbeitsstand liegt im lokalen Benutzerprofil unter
  `%LOCALAPPDATA%\de.notenraum.desktop`, unabhängig vom Programmordner
  `%LOCALAPPDATA%\Notenraum`. Installation und Aktualisierung wirken nur auf den
  Programmordner; die Projektdateien bleiben erhalten. Es werden keine Personen- oder
  Schülerdaten übertragen; die Update-Prüfung ist eine einfache Anfrage an GitHub und
  macht nur die Programmfassung sichtbar.
- Es gibt keinen Konto-, Bestell- oder Werbedienst.
