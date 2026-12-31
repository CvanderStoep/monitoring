# Grafana-dashboards

| Bestand | Dashboard | uid |
|---|---|---|
| `overzicht.json` | "Overzicht": eerste blik met grote getallen, daaronder per onderwerp de grafieken (één meetwaarde per grafiek) | `overzicht` |
| `energie.json` | "Energie": overzicht van zon, net, thuisbatterij, auto en stroomprijs onder elkaar | `energie` |
| `zonnepanelen.json` | "Zonnepanelen": opbrengst nu/vandaag/maand/jaar, zelfverbruik, dit jaar vs. vorig jaar | `zonnepanelen` |
| `thuisbatterij.json` | "Thuisbatterij": winst zonder salderen, laden/ontladen, laadniveau, prijzen | `thuisbatterij` |
| `auto-laden.json` | "Auto laden": wanneer de auto echt laadt, laadstatus, prijs en kWh per dag | `auto-laden` |
| `weer.json` | "Weer": buiten (OpenWeatherMap, Buienradar), binnen (Hue), wind, regen, steden | `weer` |

Bovenaan elk dashboard staan links naar de andere (veld `links`, in alle zes gelijk). Laadscenario's staan bewust niet in
Grafana: die draaien op de Mac en maken een eigen grafiek (`ev-charging/scenarios/`). Het dashboard "Laadalgoritme"
(`ev-charging.json`) is vervangen door "Auto laden".

Deze bestanden zijn de **enige bron**: bij `docker compose up` laadt Grafana op de Mac en op de Pi
precies deze versies (provisioning, zie `grafana/provisioning/dashboards/dashboards.yml`; elk `.json`-bestand
in deze map wordt geladen).

Het oude dashboard "Home automation logging RP400" (`home-automation.json`, uid `DtSJnhzgz`) is op
2026-11-29 verwijderd; de dashboards hierboven nemen alles over. Terughalen kan uit de git-historie
(`git log -- grafana/dashboards/home-automation.json`).

In `zonnepanelen.json` rekenen de dagtotalen bewust in UTC: de omvormer zette `power today` (in elk geval
t/m 2025) pas om middernacht UTC op 0, dus dagvensters in Nederlandse tijd zouden het totaal van gisteren
dubbel tellen. Nep-punten van de logger (power > 4000 W, power today > 40 kWh) worden weggefilterd.

- Formaat: klassiek Grafana-dashboard-JSON (schemaVersion 42).
- Opslaan in de Grafana-interface staat uit (`allowUiUpdates: false`), zodat Grafana en git
  nooit uit elkaar lopen.

## Dashboard aanpassen
1. Pas het dashboard aan in Grafana (op de Mac of de Pi). Opslaan kan niet; dat is de bedoeling.
2. Kies **Export > Export as JSON** (klassiek formaat) en sla het op over het bestand van dat dashboard.
   Laat het veld `id` weg als het erin staat; de `uid` moet gelijk blijven (zie de tabel).
3. Commit en push.
4. Op de Pi: `git pull`. Grafana neemt de nieuwe versie binnen een minuut over,
   een herstart is niet nodig. Op de Mac geldt hetzelfde.

## Let op
- Haal een dashboard nooit rechtstreeks uit `grafana.db`: in Grafana 13 kan de oude
  `dashboard`-tabel verouderd zijn. Gebruik de interface of de API
  (`GET /api/dashboards/uid/<uid>`, veld `dashboard`).
- Een bestand verwijderen of hernoemen haalt het dashboard ook uit Grafana.
- De dashboards gebruiken de datasource met uid `FcHP1367k` ("InfluxDB RP400"), die ook via
  provisioning wordt aangemaakt.
