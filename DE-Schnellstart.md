# Schnellstart

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Highlights

- Pairing neuer MAX!-Geraete direkt aus Home Assistant
- Temperatursteuerung fuer Heizkoerper- und Wandthermostate
- Wochenprofile mit Entwurfs-/Speicher-Workflow statt Sofort-Schreiben
- echte Gruppen-IDs und Link-Partner auf Geraeteebene
- virtuelle MAX!-Fensterkontakte fuer externe Sensorquellen wie Zigbee, Matter oder IKEA
- Diagnose-Entitaeten fuer `last_seen`, `stale`, `last_ack`, Retries und Kommunikationsstatus
- JSON-Export und -Import der bekannten MAX!-Topologie
- Urlaubsmodus fuer die ganze Wohnung mit automatischer Rueckkehr zum Wochenprogramm


## Schnellstart

Neu bei MAX! in Home Assistant? So kommt man zum fertigen Heizungs-Dashboard:

1. **Installieren** ueber HACS (benutzerdefiniertes Repository
   `https://github.com/thnow/MAX-via-Cul`, Kategorie Integration) und Home
   Assistant neu starten.
2. **Integration hinzufuegen:** *Einstellungen > Geraete & Dienste >
   Integration hinzufuegen > MAX! via CUL*. Netzwerk oder USB waehlen, die
   vorgeschlagene MAX!-Adresse uebernehmen ([Einrichtung](DE-Einrichtung#einrichtung)).
3. **Karten aufs Dashboard:** Die [Dashboard-Vorlage](#dashboard-vorlage) unten
   laesst sich direkt einfuegen – Anlernen, Urlaub, Funk-Warteschlange und
   eine Wochenprogramm-Karte pro Raum.
4. **Geraete anlernen** mit der Karte zum Anlernen: *Anlernen starten*, dann
   das Geraet in den Anlernmodus bringen (Heizkoerperthermostat: *Boost* etwa
   3 s halten). Das Geraet erscheint in der Karte: Name und Bereich waehlen,
   *mit den MAX!-Geraeten im Bereich verknuepfen* anhaken, *Uebernehmen*.
   Fuer jedes Geraet des Raums wiederholen.
5. **Wochenprogramm pruefen** in der Wochenprogramm-Karte und bei Bedarf
   anpassen. Das Programm laeuft auf dem Thermostat selbst, auch wenn Home
   Assistant einmal nicht laeuft.
6. Optional: nach einem [Raumthermometer regeln](DE-Raumfuehler#externer-raumfuehler-virtuelles-wandthermostat)
   und vor der Abreise den [Urlaubsmodus](DE-Urlaub-und-Sommermodus#urlaubsmodus) nutzen.

Geraete, die vorher an einem MAX! Cube hingen, muessen zuerst
**zurueckgesetzt** werden – sie merken sich ihre alte Zentrale
([Reset und Anlernen](DE-Anlernen-und-Reset#reset-und-anlernen)).

### Dashboard-Vorlage

Als neue Ansicht einfuegen (*Dashboard bearbeiten > ⋮ >
Raw-Konfigurationseditor*) und die Entitaets-IDs anpassen:

```yaml
title: Heizung
cards:
  - type: custom:cul-max-vacation-card
  - type: custom:cul-max-week-profile-card
    entity: climate.thermostat_wohnzimmer
  - type: custom:cul-max-week-profile-card
    title: Kueche
    entities:            # mehrere Thermostate eines Raums in einer Karte
      - climate.thermostat_kuche_links
      - climate.thermostat_kuche_rechts
  - type: custom:cul-max-queue-card
  - type: custom:cul-max-topology-card
  - type: custom:cul-max-pairing-card
```

Alle Karten werden automatisch registriert und stehen auch in der
Kartenauswahl. Sieht eine Karte nach einem Update alt aus: Browser ohne Cache
neu laden (Strg+F5, in der App nach unten ziehen).

### Begriffe

| Begriff | Bedeutung |
| --- | --- |
| CUL / CUNO | Kleiner 868-MHz-Funkstick bzw. Netzwerkbox. Mit der Firmware CULFW spricht er das MAX!-Funkprotokoll. Ein MAX! Cube mit a-culfw ist auch einer. |
| Zentrale | Das Geraet, an dem die MAX!-Komponenten angelernt sind – frueher der Cube, jetzt diese Integration. |
| Wochenprogramm | Der Zeitplan, der in jedem Thermostat gespeichert ist (bis 13 Schaltpunkte pro Tag). |
| Verknuepfung / Gruppe | Direkte Funkbeziehungen innerhalb eines Raums: Fensterkontakt senkt die Heizkoerper ab, Wandthermostat steuert sie – ohne Home Assistant dazwischen. |
| Sendebudget | Der CUL darf nur 1 % der Zeit senden. Grosse Aenderungen (z. B. Wochenprogramme fuer die ganze Wohnung) werden eingereiht und dauern ein paar Minuten. |
