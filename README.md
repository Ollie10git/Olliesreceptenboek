# Ollie & Omi's receptenboek

Persoonlijk receptenboek met ingrediënten, macro's per persoon (koolhydraten, vetten, eiwitten, kcal), porties omrekenen en een boodschappenlijst.

- Draait als statische site op GitHub Pages.
- Recepten en foto's staan in Supabase. Iedereen met de link kan lezen; alleen e-mailadressen in de tabel `editors` kunnen wijzigen.
- Inloggen gaat met een code per e-mail (Supabase Auth).

Bestanden:
- `index.html` – de app
- `vendor/supabase.js` – Supabase JavaScript-client (v2.120.1)
- `manifest.webmanifest`, `icons/` – voor "Zet op beginscherm"

## Nieuwe versie uitrollen
Verhoog bij elke wijziging `APP_VERSION` in `index.html` én `version` in `version.json` (zelfde waarde).
De app ziet dan dat er een nieuwe versie is en toont de melding "Nieuwe versie beschikbaar".
Verander je het icoon, geef de bestanden in `icons/` dan een nieuwe naam (bijv. `-v3`) en pas de verwijzingen in `index.html` en `manifest.webmanifest` aan: iOS onthoudt het icoon op bestandsnaam.
