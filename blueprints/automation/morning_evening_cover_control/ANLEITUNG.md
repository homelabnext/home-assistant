# Rollos automatisch steuern – mit Weihnachtszeit-Schalter

Anleitung zum Home-Assistant-Blueprint **HomeLabNext – Morning & Evening Cover Control**.

[English documentation](README.md)

## Was macht der Blueprint?

- Öffnet dein Rollo morgens und schließt es abends, nach Sonnenstand oder fester Uhrzeit.
- **Weihnachtszeit:** Ist der Schalter an, bleibt das Rollo abends länger offen (z. B. bis 22:00 Uhr), damit man die Lichterkette im Fenster sieht.
- Bedienst du das Rollo von Hand, hält sich die Automation auf Wunsch zurück.
- Optional: eigene Zeiten im Urlaub, und bei offenem Fenster wird mit dem Schließen gewartet.

## Was du brauchst

- Home Assistant 2024.10 oder neuer
- Ein Rollo, das in Home Assistant als `cover`-Entität vorhanden ist und auf eine Position in Prozent fahren kann (z. B. ein kalibrierter Shelly)

Mehr ist nicht nötig. Alle Helfer sind optional.

## Schritt 1: Blueprint importieren

[![Blueprint in Home Assistant importieren](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fraw.githubusercontent.com%2Fhomelabnext%2Fhome-assistant%2Fmain%2Fblueprints%2Fautomation%2Fmorning_evening_cover_control%2Fmorning_evening_cover_control.yaml)

Klappt der Button nicht? Dann in Home Assistant **Einstellungen → Automationen & Szenen → Blueprints → Blueprint importieren** öffnen und diese Adresse einfügen:

```text
https://github.com/homelabnext/home-assistant/blob/main/blueprints/automation/morning_evening_cover_control/morning_evening_cover_control.yaml
```

## Schritt 2: Schalter „Weihnachtszeit“ anlegen

1. **Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen**
2. **Schalter** auswählen
3. Name: `Weihnachtszeit`, Symbol: `mdi:pine-tree`

Ein Schalter reicht für alle Rollos.

## Schritt 3: Automation erstellen

Unter **Blueprints** den Eintrag **HomeLabNext – Morning & Evening Cover Control** wählen und eine Automation erstellen. Die Feldnamen sind englisch:

| Feld | Bedeutung | Beispiel |
|---|---|---|
| **Cover** | Dein Rollo (einziges Pflichtfeld) | `cover.esszimmer` |
| **Morning mode** | Wann morgens geöffnet wird | Sunrise with offset, but not before configured time |
| **Morning time / not before** | Früheste Öffnung, getrennt nach Mo–Fr und Sa/So | 07:00 / 08:30 |
| **Evening mode** | Wann abends geschlossen wird | Sunset with offset, but not after configured time |
| **Sunset offset** | Abstand zum Sonnenuntergang | `00:15:00` = 15 Minuten danach |
| **Evening time / not after** | Späteste Schließung, getrennt nach Mo–Fr und Sa/So | 22:30 |
| **Late evening helper** | Der Weihnachtszeit-Schalter | `input_boolean.weihnachtszeit` |
| **Late evening time** | Schließzeit, solange der Schalter an ist | 22:00 |

Speichern, fertig. **Für jedes Rollo legst du eine eigene Automation an.**

## Schritt 4: Weihnachtszeit ein- und ausschalten

- **An:** Das Rollo ignoriert den Sonnenuntergang und schließt jeden Tag zur eingestellten späten Uhrzeit.
- **Aus:** Es gelten wieder die normalen Zeiten.

Gut zu wissen:

- Den Schalter **vor** Sonnenuntergang einschalten. Ein schon geschlossenes Rollo öffnet er nicht wieder.
- Schaltest du ihn nach Sonnenuntergang aus, schließt das Rollo innerhalb von etwa 5 Minuten.
- Nach der Saison das Ausschalten nicht vergessen.
- Der Urlaubsmodus hat Vorrang vor der Weihnachtszeit.

## Optional: Handbedienung respektieren

1. Pro Rollo einen weiteren Schalter-Helfer anlegen, z. B. `Rollo Esszimmer Handbetrieb`.
2. Ihn bei **Manual override** auswählen.
3. **Detect manual movement from Home Assistant UI** einschalten, damit die Bedienung in der App erkannt wird.
4. Für den Wandschalter bei **Physical wall switch inputs** die passende Eingangs-Entität wählen. Bei Shelly ist das je nach Einstellung ein `event` (Taster) oder ein `binary_sensor` (Schalter). Die `binary_sensor` sind oft deaktiviert und müssen erst im Gerät aktiviert werden.

Danach bewegt die Automation das Rollo nicht mehr, bis es am nächsten Morgen regulär öffnet oder die Zeit bei **Manual override fallback duration** abgelaufen ist (Standard: 12 Stunden).

## Weitere Optionen

| Feld | Wofür |
|---|---|
| **Vacation mode** | Schalter-Helfer für eigene Urlaubszeiten |
| **Window / door contacts** | Schließt erst, wenn Fenster oder Tür zu sind |
| **Debug status helper** | Text-Helfer (Maximallänge 255), der anzeigt, was die Automation gerade macht |
| **Day Mode helper** | Nur nötig zusammen mit dem Blueprint [Adaptive Solar Shading](../solar_shading/README.md) |

## Häufige Probleme

**Das Rollo fährt zur falschen Zeit.**
Prüfe, ob noch eine andere Automation dasselbe Rollo steuert, zum Beispiel in Apple Home, Alexa oder der Shelly-App.

**Das Rollo bewegt sich gar nicht.**
Prüfe, ob der Helfer für die Handbedienung an ist und ob das Rollo eine Position in Prozent unterstützt. Shelly-Rollos müssen dafür kalibriert sein.

**Wie bekomme ich eine neue Version?**
In der Blueprint-Liste beim Eintrag über das Drei-Punkte-Menü **Blueprint erneut importieren** wählen. Deine Einstellungen bleiben erhalten.

## Fragen oder Fehler gefunden?

Gern als [Issue auf GitHub](https://github.com/homelabnext/home-assistant/issues) melden.
