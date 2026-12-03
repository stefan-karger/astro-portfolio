# MECHA//TODO

Die Android-App MECHA//TODO hat je eine App-Seite und eine Datenschutzerklärung
auf Deutsch und Englisch:

| Seite                | Deutsch                         | Englisch                              |
| -------------------- | ------------------------------- | ------------------------------------- |
| App                  | `/apps/mecha-todo/`             | `/en/apps/mecha-todo/`                |
| Datenschutzerklärung | `/apps/mecha-todo/datenschutz/` | `/en/apps/mecha-todo/privacy-policy/` |

Der Sprachumschalter verbindet die Fassungen. Die App-Seite hat in beiden
Sprachen denselben Pfad. Die Zuordnung der Datenschutz-Pfade steht als
`mechaTodoPrivacy` in `src/i18n/routes.ts`. Alle vier Seiten sind mit
`noindex, follow` versehen und stehen weder in der Hauptnavigation noch in der
Sitemap.

In der Google Play Console ist die englische URL
`https://stefan-karger.de/en/apps/mecha-todo/privacy-policy/` als
Datenschutzerklärung einzutragen. Die App verlinkt die Fassung in ihrer
aktuellen Sprache und enthält beide Texte wörtlich. Eine Änderung hier muss
deshalb auch in der App erfolgen und umgekehrt.

Am 3. Dezember 2026 wurden die Texte gegen den Release-Kandidaten 0.1.2 geprüft:
keine Laufzeit-Berechtigungen im Release-Manifest, Backup und Geräteübertragung
ausgeschlossen, keine eigenen Fehlerberichte, Bezeichnungen wie in der
Oberfläche. Ergänzt wurde der Vertrieb der APK über GitHub. Ändert sich das
Verhalten der App, sind die Texte erneut zu prüfen.

Zum Release ersetzt der Google-Play-Link den Hinweis "erscheint demnächst bei
Google Play" auf den App-Seiten. Dann ist auch neu zu entscheiden, ob die App-Seiten indexiert werden
sollen.
