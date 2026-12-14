# Topologie, Sicherung und Migration

*Deutsch · [English](Home) · [Übersicht](DE-Startseite)*

## Geraeteseiten und Topologie

- Jedes MAX!-Geraet ist in Home Assistant „verbunden ueber“ das Geraet
  *MAX! CUL*; dessen Seite listet alle Geraete mit Raum auf.
- Alle Entitaeten haben deutsche bzw. englische Namen (je nach Sprache von
  Home Assistant); die Entity-IDs bleiben unveraendert.
- Komfort-, Absenk- und Fenster-offen-Werte werden nach kurzer Pause (5 s)
  automatisch uebertragen, ohne Speichern-Knopf.
- Die frueheren Text-Editoren pro Wochentag sowie „Konfiguration
  uebertragen“/„Entwurf verwerfen“ sind standardmaessig deaktiviert (die
  Wochenprogramm-Karte ersetzt sie). Bestehende Installationen deaktivieren sie
  einmalig; sie lassen sich in den Entitaetseinstellungen wieder aktivieren.
- *Diagnosedaten herunterladen* gibt es fuer die Integration und jedes Geraet
  (Topologie, Sendebudget, Warteschlangen, Status).

### Topologie-Bild

Das Geraet *MAX! CUL* hat eine Bild-Entitaet **Topologie**: eine Uebersicht
aller Raeume (Home-Assistant-Bereiche) mit Wandthermostaten, Heizkoerper-
thermostaten und Fensterkontakten. Linien zeigen die Verknuepfungen auf den
Geraeten, gestrichelte Rahmen virtuelle Geraete, gruen einen externen
Raumfuehler. Rot markiert Handlungsbedarf: Verknuepfungen in einen anderen
Raum (oft ein falsch zugeordneter Bereich), „an anderer Zentrale angemeldet“,
keine Meldung, schwache Batterie oder ausstehende Konfiguration. Virtuelle
Geraete ohne Bereich erscheinen im Raum ihres verknuepften Thermostats. Jedes
Geraet zeigt ausserdem seine MAX!-Adresse und Seriennummer.

Im Dashboard zeigt die Karte `custom:cul-max-topology-card` das Bild; ein
Klick darauf oder auf „In neuem Tab oeffnen“ oeffnet es in voller Groesse in
einem neuen Browser-Tab, wo es lesbar ist und sich beliebig zoomen laesst.

```yaml
type: custom:cul-max-topology-card
# entity: image.max_cul_topologie   # optional, sonst alle CULs
```

![Topologie](https://raw.githubusercontent.com/thnow/MAX-via-Cul/main/docs/images/topology.png)


## Topologie sichern

Die Datei muss eine `.json`-Datei im Home-Assistant-Konfigurationsordner sein
(Unterordner gehen, versteckte Ordner wie `.storage` nicht) oder in einem
Ordner aus `allowlist_external_dirs` liegen. Export und Import sind nur fuer
Administratoren.

```yaml
service: cul_max.export_topology
data:
  path: backups/cul_max_topology.json
```


## Topologie wieder einspielen

```yaml
service: cul_max.import_topology
data:
  path: backups/cul_max_topology.json
  create_virtual_devices: true
  update_names: true
  apply_group_ids: true
  apply_links: true
  apply_week_profiles: true
```


## Migration und Altlasten aufraeumen

Bei Migrationen kann es vorkommen, dass Geraete zuerst nur als `discovered`
auftauchen oder alte Device-/Entity-Registry-Eintraege aus frueheren Adressen
stehen bleiben.

Empfohlenes Vorgehen:

1. Betroffene Geraete bei Bedarf resetten und wirklich neu ueber
   `cul_max.start_pairing` anlernen.
2. Danach `Pairing State` pruefen:
   `paired` bedeutet sauber uebernommen, `discovered` bedeutet nur gesehen.
3. Anschliessend Altlasten bereinigen.

Erst pruefen:

```yaml
service: cul_max.cleanup_superseded_devices
data:
  dry_run: true
```

Der `dry_run` liefert die gefundenen Kandidaten auch direkt als Service-Response
zurueck. Damit ist kein erhoehtes globales Log-Level noetig.

Falls auch alte, nur `discovered` uebernommene Altgeraete entfernt werden
sollen, kann der Cleanup diese zusaetzlich beruecksichtigen:

```yaml
service: cul_max.cleanup_superseded_devices
data:
  dry_run: false
  remove_registry_entries: true
  remove_discovered_devices: true
```

Dann wirklich entfernen:

```yaml
service: cul_max.cleanup_superseded_devices
data:
  dry_run: false
  remove_registry_entries: true
```

Der Cleanup entfernt:

- ersetzte (`superseded`) Altgeraete aus dem internen `cul_max`-Bestand
- auf Wunsch auch verwaiste Device- und Entity-Registry-Eintraege in Home Assistant


## Exportformat

Der JSON-Export enthaelt insbesondere:

- alle bekannten Geraete
- Geraeteadresse und Typ
- Anzeigenamen
- Gruppen-ID
- Link-Partner
- Wochenprofil als Hex und als lesbare Tageszeilen
- virtuelle Kontakte
- zuletzt bekannten Zustand des Geraets

Die erste Import-Version arbeitet bewusst defensiv:

- vorhandene Geraete werden aktualisiert
- fehlende virtuelle Fensterkontakte koennen angelegt werden
- Gruppen-IDs, Links und Wochenprofile koennen wiederhergestellt werden
- unbekannte physische Geraete werden nicht automatisch erzeugt
- bestehende zusaetzliche Links werden nicht aggressiv geloescht
