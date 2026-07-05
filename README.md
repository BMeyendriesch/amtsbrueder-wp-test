# amtsbrueder-wp-test

Test-Harness für das WordPress-Theme **„Arrested Amtsbrüder"** über [WordPress Playground](https://playground.wordpress.net) — ein echtes WordPress, das komplett im Browser läuft (kein Server, keine Installation).

## Zwei Test-Varianten

**1. Nur ansehen** (landet auf der Startseite):
[▶ Website ansehen](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/BMeyendriesch/amtsbrueder-wp-test/main/blueprint.json)

**2. Termineingabe ausprobieren** (landet direkt im „Neuer Termin"-Formular, bereits eingeloggt):
[▶ Termin eintragen üben](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/BMeyendriesch/amtsbrueder-wp-test/main/blueprint-musiker.json)

Beide installieren und aktivieren das Theme automatisch und legen Beispiel-Termine an. Backend-Login (falls nötig): **admin / password**.

## Was hier liegt

- `amtsbrueder.zip` — das Theme als installierbares Paket (Quelle: Projektordner `WordPress-Theme/amtsbrueder/`).
- `blueprint.json` — Playground-Ablauf „nur ansehen".
- `blueprint-musiker.json` — Playground-Ablauf „Termineingabe üben".

## Hinweis

Rein zum Testen. Die Playground-Umgebung ist flüchtig — beim Neuladen ist alles zurückgesetzt, jeder Aufruf ist ein eigener Sandkasten. Kein gemeinsamer, dauerhafter Server.
Nach Abschluss löschbar mit `gh repo delete BMeyendriesch/amtsbrueder-wp-test`.
