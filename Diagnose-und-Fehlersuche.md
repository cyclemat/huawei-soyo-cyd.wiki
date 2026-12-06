# Diagnose und Fehlersuche

Der USB-Seriell des CYD gehört dem Soyo-Bus, deshalb gibt es keine seriellen Ausgaben. Die Fehlersuche läuft über das Netz.

## Diagnoseseite

Weboberfläche → **Gerät → Diagnose** (Adresse `http://<IP>/diag`).

| Bereich | Inhalt |
| --- | --- |
| **Huawei-CAN** | Zustand des Treibers, je Huawei Adresse und „antwortet / keine Daten“, im Klartext der Grund, wenn etwas fehlt |
| **Zähler** | empfangene Frames, Frames mit fremder ID samt letzter ID, abgelehnte Sendungen, Bus-Off-Neustarts, Fehlerzähler TEC / REC, verlorene Frames |
| **Ereignisse** | alles seit dem Start: Modus, Messausfall, WLAN, CAN weg mit Grund. Liegt im RAM, auch ohne SD-Karte |
| **CAN-Mitschnitt** | auf Knopfdruck die nächsten 64 Frames, gesendet (TX) und empfangen (RX), höchstens 10 s |
| **Bericht herunterladen** | alles zusammen als Textdatei `huawei-soyo-diagnose.txt`, ohne Passwörter |

Bei Fragen oder Fehlermeldungen bitte den Bericht mit Mitschnitt anhängen.

### Zähler lesen

| Anzeige | Bedeutung |
| --- | --- |
| „hat noch nie geantwortet“, Frames bleiben 0 | Verkabelung: CTX und CRX tauschen, CANH/CANL prüfen, Huawei am Netz? |
| Bus-Off-Neustarts zählen hoch, TEC über 96 | niemand bestätigt die Sendungen: Abschlusswiderstand, Masse, Transceiver |
| „fremde ID“ zählt hoch, Huawei antwortet trotzdem | harmlos. Der Huawei sendet eigene Statusmeldungen |
| „fremde ID“ wie 0x1082407F und ein Huawei fehlt | dieser Huawei sitzt auf Adresse 2: Anzahl bzw. Adressen prüfen |
| „Arbitrierung verloren“ zählt hoch, Fehlerzähler bleiben 0 | normal, wenn zwei Teilnehmer senden |

## Log auf microSD-Karte

Steckt eine Karte (FAT32), schreibt das CYD alle 10 s eine Zeile und alle Ereignisse nach `/logs/log-NNNNN.csv`. Die Dateien lassen sich in der Weboberfläche unter *Log-Dateien* herunterladen. Der Log übersteht Neustarts und ist für Fehler, die nur gelegentlich auftreten, die bessere Quelle.

- **Ein- und ausschalten:** Weboberfläche → *Display und Log* → *Log auf SD-Karte* (ab Werk an). Eine später eingesteckte Karte wird innerhalb von 30 s erkannt, ein Neustart ist nicht nötig.
- **Dateien:** je höchstens 1 MB, dann beginnt die nächste. Bei jedem Start beginnt ebenfalls eine neue Datei. Sind weniger als 8 MB frei, werden die ältesten gelöscht. Die Karte wird nur alle 10 s beschrieben; was in den letzten Sekunden vor dem Stromziehen geschah, fehlt deshalb.
- **Format:** Semikolon-getrennt, öffnet sich direkt in Excel oder LibreOffice. Die Uhrzeit kommt per Internet (NTP); bis sie da ist, steht in der Spalte *Zeit* ein „-“ und nur die Laufzeit in Sekunden.

| Spalte | Inhalt |
| --- | --- |
| Zeit, Laufzeit_s | Datum und Uhrzeit, Sekunden seit dem Start |
| Art | `STATUS` (alle 10 s) oder `EREIGNIS` |
| Modus | Nulleinspeisung, Nur Laden, Aus |
| Netz_W | Netzmessung, + = Bezug, − = Einspeisung, leer = kein gültiger Wert |
| Soyo_Soll_W, Soyo_Ist_W | Sollwert an den Soyo, gemessene Einspeisung (Summe der Shellys vor den Soyos, nur wenn eingetragen) |
| Huawei_Soll_W, Huawei_DC_W, Huawei_AC_W | Sollwert an den Huawei, Ausgangs- und Eingangsleistung laut CAN |
| Restbezug_W | eingestellter Restbezug |
| Text | bei Ereignissen der Text, z. B. „Start v0.3.6 – Einschalten“, „Netzmessung fehlt: Shelly antwortet nicht“ |

**Startgrund:** Die erste Zeile jeder Datei nennt, warum das Gerät gestartet ist: *Einschalten* (auch Stromziehen und Flashen per USB), *Reset-Taste*, *Neustart durch Firmware*, *Absturz*, *Unterspannung*, *Watchdog*.

## Gerät hängt (Display reagiert nicht)

Seit 0.3.5 wacht ein **Hänger-Wächter** über die Hauptschleife (Regelung, Display, Weboberfläche). Er läuft auf dem zweiten CPU-Kern. Kommt die Hauptschleife länger als 30 s nicht weiter, startet er das Gerät neu und merkt sich vorher, an welcher Stelle Hauptschleife und SD-Log standen. Nach dem Neustart steht im Log und unter *Ereignisse*:

```
Hänger-Neustart: Hauptschleife stand über 30 s bei LVGL (Touch, Zeichnen/draw) (nach 5123 s Laufzeit), SD-Task bei wartet/idle seit 2 s
```

Auch ohne Hänger zeigt der Diagnosebericht in der dritten Zeile, wo beide gerade stehen und wie lange schon.

**Bei einem Hänger:**

1. **Nicht sofort den Strom ziehen.** Erst prüfen, ob die Weboberfläche noch antwortet. Wenn ja, den Diagnosebericht herunterladen.
2. **Mindestens 1 min warten.** Startet das Gerät von selbst neu, hat der Wächter die Stelle festgehalten. Stromziehen löscht sie.
3. Danach die neueste Log-Datei und den Bericht an ein Issue hängen.

Startet das Gerät auch nach 1 min nicht neu, hängt etwas, das der Wächter nicht erfasst. Auch das ist ein wichtiger Hinweis; bitte im Issue angeben.

Die Touch-Kalibrierung ist ausgenommen, weil sie beliebig lange auf das Antippen wartet. Eine belegte oder klemmende SD-Karte hält die Regelung nicht mehr auf: Kommt der Log nicht schnell genug an die Karte, verwirft er die Zeile, und im Log steht danach „… Logzeilen verworfen (Karte war belegt)“.

## Häufige Fehler

| Anzeige | Ursache und Abhilfe |
| --- | --- |
| „keine Messung“ / „Shelly antwortet nicht“ | IP prüfen, WLAN-Signal unter *Aktuell* ansehen (schlechter als etwa −75 dBm ist zu schwach) |
| „Shelly verlangt ein Passwort“ | Anmeldung am Shelly abschalten |
| „unbekanntes Shelly-Format“ | Modell wird nicht unterstützt, Messung per MQTT nutzen |
| „CAN“ rot | Diagnoseseite öffnen, siehe Tabelle oben |
| „CAN“ war grün und wird rot | Diagnose → Ereignisse: dort steht der Grund |
| Temperatur zeigt „-“ | Der Huawei meldet keinen lesbaren Wert. Laden läuft trotzdem, bitte Bericht mit Mitschnitt schicken |
| „Kein Huawei eingetragen“ / „Ladespannung oder Höchststrom fehlt“ | Weboberfläche → Huawei ausfüllen |
| Soyo speist nicht ein | A und B tauschen, Limiter-Modus prüfen, RX am P1 nicht angeschlossen? |
| Netzbezug wird negativ angezeigt | *Vorzeichen umkehren* einschalten |
| Flashen bricht ab | RS485-Wandler am P1 abziehen, BOOT halten und RESET drücken |

## Bekannte Eigenheiten

- **R4850G2:** Im Ruhezustand meldet der Ausgangssensor etwa −29 °C. Angezeigt wird deshalb der höhere Wert aus Ausgang und Eingang.
- Beim Einschalten laufen kurz Bootmeldungen über den Soyo-Bus. Die Soyos verwerfen sie.
