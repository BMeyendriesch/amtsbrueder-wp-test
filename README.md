# amtsbrueder-wp-test

Test-Harness für das WordPress-Theme **„Arrested Amtsbrüder"** über [WordPress Playground](https://playground.wordpress.net) — ein echtes WordPress, das komplett im Browser läuft (kein Server, keine Installation).

## Sofort testen

**[▶ Theme im Browser testen](https://playground.wordpress.net/?blueprint-url=https://raw.githubusercontent.com/BMeyendriesch/amtsbrueder-wp-test/main/blueprint.json)**

Der Link startet ein frisches WordPress, installiert und aktiviert das Theme und legt drei Beispiel-Termine an. Anmeldung im Backend: **admin / password** (unter `/wp-admin`).

## Was hier liegt

- `amtsbrueder.zip` — das Theme als installierbares Paket (Quelle: Projektordner `WordPress-Theme/amtsbrueder/`).
- `blueprint.json` — Playground-Ablaufplan (installiert Theme + Beispiel-Termine).

## Hinweis

Rein zum Testen. Die Playground-Umgebung ist flüchtig — beim Neuladen ist alles zurückgesetzt.
Nach Abschluss löschbar mit `gh repo delete BMeyendriesch/amtsbrueder-wp-test`.
