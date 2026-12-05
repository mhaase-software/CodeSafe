<p align="center">
  <img src="https://mhaase.ch/assets/codesafe-icon.png" width="96" alt="CodeSafe-Symbol">
</p>

<h1 align="center">CodeSafe</h1>

<p align="center">
  <strong>Ein Code. Alle Zugänge.</strong> · <em>One code. All your logins.</em><br>
  Passwort-Manager · Gratis für Windows · Deutsch und Englisch · Version 1.2 · von <a href="https://mhaase.ch">mhaase software</a>
</p>

<p align="center">
  <a href="https://github.com/mhaase-software/CodeSafe/releases/latest"><strong>⬇ Download</strong></a> ·
  <a href="https://mhaase.ch/codesafe/">Website</a> ·
  <a href="https://mhaase.ch/codesafe/#faq">Häufige Fragen</a> ·
  <a href="https://mhaase.ch/en/codesafe/">English</a>
</p>

---

CodeSafe bewahrt deine Passwörter, 2FA-Codes und Zugangsdaten verschlüsselt in einem Tresor auf, der dir gehört: auf deinem PC, einem USB-Stick oder einem NAS. Ohne Cloud, ohne Konto. Du merkst dir nur noch ein Master-Passwort.

<p align="center">
  <img src="https://mhaase.ch/assets/codesafe-hauptfenster.png" width="720" alt="CodeSafe-Hauptfenster mit Beispiel-Einträgen">
</p>

## Funktionen

- **Stark verschlüsselt** – XChaCha20-Poly1305 für den ganzen Tresor, Argon2id für das Master-Passwort.
- **2FA-Codes eingebaut** – zeitbasierte Codes wie im Google Authenticator, Kopieren mit Strg+T.
- **Weitere Felder und Dateien** – PIN, Kundennummer, Lizenzen oder Notfall-Codes verschlüsselt im Eintrag.
- **KeePass-Import** – .kdbx 3.1 und 4 (auch KeePassXC, KeeWeb, Strongbox) mit Ordnern, 2FA und Anhängen.
- **Zweiter Faktor (freiwillig)** – Schlüsseldatei auf einem USB-Stick oder YubiKey.
- **Tags und Suche**, **mehrere PCs auf einem Tresor**, **10 Backups**, **Journal**.
- **Sperrt sich selbst** nach 5 Minuten, beim Sperren von Windows und im Ruhezustand.
- **Zwischenablage** wird nach 20 Sekunden geleert und nicht im Windows-Verlauf gespeichert.
- **Deutsch und Englisch**, **hell und dunkel**, eingebaute Hilfe.

## Download und Installation

Unter [**Releases**](https://github.com/mhaase-software/CodeSafe/releases/latest) oder auf [mhaase.ch/codesafe](https://mhaase.ch/codesafe/#download):

- **CodeSafe-Setup-1.2.3.exe** – Setup mit Startmenü-Eintrag (Adminrechte nötig)
- **CodeSafe-1.2.3.msi** – für Intune oder Gruppenrichtlinien
- **CodeSafe-1.2.3-Portable.zip** – eine Datei, keine Installation, läuft auch vom USB-Stick

CodeSafe ist nicht digital signiert. Windows SmartScreen zeigt deshalb beim ersten Start eine Warnung: **Weitere Informationen → Trotzdem ausführen**. Die SHA-256-Prüfsumme steht bei jedem Release.

**Systemvoraussetzungen:** Windows 10 oder 11 (64 Bit). .NET ist eingebaut.

## Wichtig

**Merk dir dein Master-Passwort.** Ohne Passwort lässt sich der Tresor nicht öffnen, auch nicht durch mhaase software. Dasselbe gilt für Schlüsseldatei oder YubiKey, wenn du sie einschaltest.

CodeSafe wurde von mhaase software selbst geprüft, aber nicht von einer unabhängigen externen Stelle. Mach regelmässig eigene Sicherungskopien deines Tresors an einem zweiten Ort.

## Datenschutz

CodeSafe arbeitet nur auf deinem Computer, nutzt kein Internet und sendet keine Daten. mhaase software erhält keine Passwörter, Einträge oder Nutzungsdaten.

## Fragen und Kontakt

- Häufige Fragen: [mhaase.ch/codesafe/#faq](https://mhaase.ch/codesafe/#faq)
- Fehler gefunden oder eine Idee? [Issue eröffnen](https://github.com/mhaase-software/CodeSafe/issues) oder an kontakt@mhaase.ch schreiben.
- **Sicherheitslücke gefunden?** Bitte nicht als öffentliches Issue, sondern direkt an kontakt@mhaase.ch. / *Found a security flaw? Please do not open a public issue, write to kontakt@mhaase.ch.*

---

CodeSafe ist Freeware. Der Quellcode ist nicht öffentlich. Verwendete Bausteine: libsodium über NSec, Yubico.YubiKey, Konscious.Security.Cryptography.Argon2.

## Haftungsausschluss / Disclaimer

CodeSafe ist gratis und wird ohne Gewähr zur Verfügung gestellt, so wie es ist. Es gibt keine Zusicherung, dass CodeSafe fehlerfrei, sicher oder für einen bestimmten Zweck geeignet ist. Soweit das Gesetz es zulässt, haftet mhaase software nicht für Schäden aus der Nutzung, insbesondere nicht für Datenverlust, einen Tresor, der sich nicht mehr öffnen lässt, verlorene Zugänge oder die Folgen von Sicherheitslücken. Vorbehalten bleibt die zwingende Haftung nach Schweizer Recht, etwa bei Absicht oder grober Fahrlässigkeit. Es gilt Schweizer Recht.

*CodeSafe is free and provided "as is", without warranty of any kind. To the extent permitted by law, mhaase software accepts no liability for damage resulting from its use, in particular for data loss, a vault that can no longer be opened, lost logins or the consequences of security flaws. Mandatory liability under Swiss law remains unaffected. Swiss law applies. The German text is legally binding.*


© 2026 [mhaase software](https://mhaase.ch) · Ein Code. Alle Zugänge.
