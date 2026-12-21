# Einsatzerfassung FF Auersthal – Entwicklerhinweise

Tablet-Web-App (PWA) der Freiwilligen Feuerwehr Auersthal zur Einsatzerfassung. Sprache der App und der Kommunikation mit dem Auftraggeber (Wolfgang Matzner): Deutsch.

## Aufbau
- `index.html` – gesamte App (HTML/CSS/JS in einer Datei, kein Build, kein Framework)
- `lib/` – supabase-js 2.119.0 und jsPDF 2.5.1, lokal eingebunden (keine CDNs)
- `sw.js` – Service Worker (Netz zuerst, Cache als Rückfall; `version.txt` wird nie gecacht). Bei Änderung der Dateiliste `CACHE`-Namen erhöhen
- `manifest.json`, `icon*.png`, `icon.svg` – PWA
- `supabase/schema.sql` – Referenz des Datenbankschemas (Live-Änderungen als Migration über den Supabase-Connector, dann hier nachziehen)
- `.github/workflows/pages.yml` – Deploy auf GitHub Pages bei Push auf `main`; stempelt `__BUILD__` in index.html und schreibt `version.txt`
- `.github/workflows/keepalive.yml` – täglicher Ping, damit das Supabase-Gratisprojekt nicht pausiert

Live: https://wolfgangmatzner.github.io/einsatzerfassung/ · Supabase-Projekt `zukookhfrgmffottgrng` (eu-west-1)

## Datenmodell
Ein Einsatz = eine Zeile in `einsaetze` mit JSON-Dokument `data`. Wichtige Felder: `art, einsatz, ort, gemeinde, ueberoertlich, datum, ausfahrt, rueckkehr, rueckkehrDatum, fz[], m{nr:true}, r{nr:true}, el, zuteilung{nr:fz}, fzRollen{fz:{ma,gk}}, as{nr:true} (nur noch Ausnahme: in diesem Einsatz als Atemschutzträger eingesetzt, obwohl nicht als tauglich geführt), asTrupps{id:{nr,auftrag,start,startErfasst(ursprüngliche Startzeit, falls nachgestellt),ende,rueck(Kurzinfo bei Rückkehr),mitglieder{nr:{pos,druck,tm,geraet(200|300, Standard 300)}} (Schlüssel = Mitgliedsnr., Gast-ID oder Platzhalter `x<pos>_<truppId>` für Start ohne Namen, `istPlatz()`),meldungen{id:{t,text}}}} (Atemschutzüberwachung, eigene Ansicht `asView`, `zeichneAS()`), tagebuch{id:{t,text,auto,ein,nach("zeit"|"unb"),erfasst}} (Einsatztagebuch; „eingetroffen“-Einträge über `tbEintreff()`: live oder nacherfasst – `nachHinweis()`/`nachSetzen()`, Anzeige über `tbText()`, nach eingetragener Rückkehr automatisch nacherfasst; Anzeige mischt Trupp-Protokoll dazu, `tbListe()`), gaeste{gID:{name,ff}} (fremde AS-Träger, als Truppmitglied über die ID), ffs{name:{aktiv,fz,mann,extra,gemeldet,fzg{id:{typ,bes("1:8"),t}} (optional Einzelfahrzeuge; fz/mann dann berechnet, `ffFzSpeichern`)}}, kraefte{rettung{NAH,NEF,RTW,Arzt,FR},polizei,stellen{},weitere{id:{text,t}} (freie Einträge, `krWeitere()`; `sonst` = Altfeld)}, atemschutz{}, schaden{}, material{}, wetter[], temp, unfallfz{id:{kennzeichen,marke,lenker,anm,fotos{}}} (beteiligte/geschädigte Fahrzeuge, bei jeder Einsatzart), personen{id:{…,fotos{}}} (beide in der Sektion „Beteiligte / Geschädigte“ `secPers`), fotos{id:{asset,text}}, lage, massnahmen, uebergabe, brandwache, kostenpflichtig, bemerkung, status`.
Schreiben immer als Patch über RPC `einsatz_patch` (tiefes Merge, `null` löscht einen Schlüssel).

## Zentrale Mechanismen in index.html
- `api(a, body, opts)` – einzige Stelle mit Supabase-Aufrufen
- `schreibe(patch)` / `schreibeFuer(id, patch)` → `warteschlange` (localStorage `ffa-queue`) → `qAbarbeiten()` mit Wiederholung; Jobs `{typ:"neu"|"patch", id, …}`
- Offline: `cache` (localStorage `ffa-cache`: Liste, Mitglieder, Rolle), `mitQueue()` legt offene Änderungen über den Serverstand, neue Einsätze bekommen die UUID am Gerät
- `pollen()` + Realtime-Kanal; `fuelleFormular(e)` rendert alles aus dem Dokument
- Sektionen: `sektion(ziel, offen, merken)`, `ALLE_SEKTIONEN`, `zusammenfassung()`, `standardOffen()`; Klappzustand pro Einsatz in localStorage `ffa-klapp-<id>`
- Auto-Update: `BUILD`, `updatePruefen()`, `updateAnwenden()`
- Rollen: `rolle` = "user" | "admin" (aus JWT app_metadata.rolle)
- Atemschutztauglichkeit: Spalte `mitglieder.as_tauglich` → `AS_T` (Set der Nummern), `asFaehig(e,nr)`. In der Mannschaft wird Atemschutz nicht mehr eigens erfasst; die Atemschutzüberwachung bietet in Schritt 1 nur taugliche Mitglieder an (`asListe()` anwesend, `asAbwesend()` nicht anwesend – Auswahl setzt anwesend), andere über „anderes Mitglied oder Gast“ (Blatt `asMehr`, auch zum Ersetzen eines Truppmitglieds: Namen antippen → `asMehrErsatz`). Mehrere Trupps können gleichzeitig in Vorbereitung sein; die Auswahl ist nur bei einem aufgeklappt (`asPickTid`). Import des FDISK-Exports über Optionen (`asCsvLesen()`, RPC `atemschutz_setzen`); es wird nur ja/nein gespeichert, keine Untersuchungsdaten
- Anmeldung: Auswahl der Feuerwehr (`WEHREN`, gemerkt in localStorage `ffa-ff`, `aktFF()`) + Passwort. Konten `<nr>@einsatz.feuerwehr-auersthal.at` (z. B. `n04103`) und `<nr>-admin@…`; `kontoMails()` liefert zusätzlich die früheren Namen (`ALTKONTEN`: tablet@/admin@) als Rückfall. Keine Admin-Anmeldung am Gerät mehr
- Fußleisten: Symbolleiste `.leiste .tab` (Übersicht: Suche `ueSuche()`/`ueFilter`, Statistik `statZeichnen()` aus `letzteListe`, Optionen `einstOeffnen()`, neue Übung, neuer Einsatz; Einsatz: Übersicht/Mannschaft/Tagebuch/Atemschutz/PDF, in der Atemschutzüberwachung Klasse `asmodus`)
- Admin-Bereiche (Mitgliederliste, Statistik, Passwörter ändern `pwAendern()` → RPC `wehr_passwort_setzen` bzw. `auth.updateUser`, aktiven Einsatz löschen) über `adminFrei(titel, dann)`: als Admin sofort, sonst Passwortdialog → `api("admin_login",{pw})` öffnet eine zweite, nicht gespeicherte Supabase-Sitzung `sbAdmin` (für `mitglieder_speichern`); `adminZu()`/`statZu()` melden sie wieder ab. Die Statistik-Sperre ist nur eine Sperre in der Oberfläche (Daten liegen ohnehin am Gerät)

Einsatzarten: Brand, Technisch, Schadstoff, Brandsicherheitswache (Kurz: BSW), Fehlalarm, Übung (früher „Sonstiges“).

## Regeln
- Keine Klarnamen der Mitglieder ins Repo (öffentlich!). Mitglieder liegen nur in der Datenbank.
- Keine Passwörter/Service-Keys ins Repo. Der Publishable Key in index.html ist öffentlich und okay.
- Supabase ist aus der Claude-Sandbox nicht erreichbar: Logik lokal mit gemocktem `api()` (Playwright, file://) testen, echte Tests macht der Nutzer am Gerät.
- Nach jedem Push prüfen, ob der Pages-Workflow erfolgreich war.
- Zielgeräte: Samsung-Android-Tablets (Chrome) und iPhone (Safari) – große Tippflächen, kein seitliches Scrollen.

## Offene Ideen
Foto-Warteschlange für Offline, Export/Backup-Knopf im Admin-Bereich, eigene Domain einsatz.feuerwehr-auersthal.at, Alarm-Taste, Vollständigkeitsprüfung beim Abschließen, automatisches Löschen von Ausweisfotos, Wappen im PDF.
