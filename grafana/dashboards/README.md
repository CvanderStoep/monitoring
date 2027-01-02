# Grafana-dashboards

| Bestand | Dashboard | uid |
|---|---|---|
| `overzicht.json` | "Overzicht": wat levert het op? Vier bedragen over de gekozen periode, daaronder dichtgeklapte secties met details | `overzicht` |
| `weer.json` | "Weer": buiten (OpenWeatherMap, Buienradar), binnen (Hue), wind, regen, steden | `weer` |
| `raspberry-pi.json` | "Raspberry Pi": CPU, temperatuur, geheugen en schijf van de Pi (via de integratie Systeemmonitor in HA) | `raspberry-pi` |

Bovenaan staan links naar elkaar (veld `links`, in alle drie gelijk). Laadscenario's staan bewust niet in
Grafana: die draaien op de Mac en maken een eigen grafiek (`ev-charging/scenarios/`).

De dashboards Energie, Zonnepanelen, Thuisbatterij, Auto laden en het vorige Overzicht zijn op 2027-01-01 verwijderd.
Terughalen kan uit de git-historie, bijvoorbeeld `git show a5fd453:grafana/dashboards/thuisbatterij.json`.

Deze bestanden zijn de **enige bron**: bij `docker compose up` laadt Grafana op de Mac en op de Pi
precies deze versies (provisioning, zie `grafana/provisioning/dashboards/dashboards.yml`; elk `.json`-bestand
in deze map wordt geladen).

Het oude dashboard "Home automation logging RP400" (`home-automation.json`, uid `DtSJnhzgz`) is op
2026-11-29 verwijderd. Terughalen kan uit de git-historie
(`git log -- grafana/dashboards/home-automation.json`).

De bedragen in `overzicht.json` komen uit de measurements `energy_costs` en `battery_revenue`, per kwartier berekend door
`battery-revenue`. Zo blijft het dashboard ook bij een lange periode licht voor de Pi.

De jaar- en maandopbrengst in `overzicht.json` komen uit `power month` (t/m mei 2022), de dagteller van de omvormer
(t/m 2025, alleen de middagwaarde omdat de teller 's nachts soms nog op gisteren staat) en `energy_costs` (vanaf 2026).
Nep-punten van de logger (power > 4000 W, power today > 40 kWh) worden weggefilterd.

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
