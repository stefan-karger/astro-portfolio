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

Die Texte beschreiben das geplante Verhalten von Version 1.0.0. Vor dem Release
sind sie gegen die fertige App zu prüfen: Berechtigungen im Release-Manifest,
Ausschluss von Backup und Geräteübertragung, Inhalt technischer Fehlerberichte
und die Bezeichnungen in der Oberfläche.

Zum Release ersetzt der Google-Play-Link den Hinweis "in Entwicklung" auf den
App-Seiten. Dann ist auch neu zu entscheiden, ob die App-Seiten indexiert werden
sollen.
