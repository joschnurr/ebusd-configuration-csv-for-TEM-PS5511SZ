# ebusd-Konfiguration für den Solarregler TEM PS 5511 SZ

Message-Definition (CSV) für [ebusd](https://github.com/john30/ebusd), mit der sich der Solar- und
Pufferregler **TEM PS 5511 SZ** über den eBUS auslesen lässt – getestet mit **Hydraulikvariante 35**
(Solar auf zwei Speicher plus Holzofen als Zusatzkessel mit eigener Pumpe).

<img width="429" height="595" alt="Hydraulikschema Variante 35 des TEM PS 5511 SZ" src="https://github.com/user-attachments/assets/53cdd658-1ff8-4d72-99b0-bcd63c0ceda3" />

ebusd meldet den Regler beim Scan als `TEM/PS551/SW3178/HW7878` (Slave `fc`). Die Datei heißt
deshalb `tem/fc.ps551.HW7878.SW3178.hv35.csv`.

## Wie der Regler auf dem Bus arbeitet

- Der Regler **sendet nichts von sich aus**. Jeder Wert muss aktiv abgefragt werden: Befehl `0900`
  mit einer 2-Byte-Registeradresse (Little Endian) und der Länge `02`. Die CSV legt dafür am Anfang
  eine Vorlage `*r,PS551,,,,FC,0900` an.
- Abgefragt werden nur Messages mit Priorität (`r5` = oft, `r9` = selten). ebusd fragt Messages
  ohne Priorität erst ab, wenn jemand sie anfordert, etwa ein MQTT-Abonnement. Deshalb haben hier
  alle Messages eine feste Priorität.
- Temperaturen kommen als `SIN` mit Teiler 10 (0,1 °C).

## Was die CSV liefert

### Temperaturen und Betrieb

| Name | Register | Bedeutung |
|---|---|---|
| `TPU_temperature` | F5A8 | Puffer unten |
| `TBU_temperature` | F540 | Puffer oben |
| `TFK_temperature` | F580 | Zusatzkessel (Holzofen) |
| `TKO_temperature` | F5A2 | Kollektor oben (Dach) |
| `TKR_temperature` | F616 | Kollektor-Rücklauf |
| `TKO_MAX_temperature` | F62C | höchste Kollektortemperatur |
| `Betriebsart` | F496 | 0 = aus, 1 = Hand, 2 = Automatik |
| `PS_Speed_power_factor` | F528 | Solarpumpe, aktuelle Drehzahl in % |
| `PS_m_Speed_power_factor` | F5E4 | Solarpumpe, mittlere Drehzahl in % |
| `PS_Stellwert` | F5E2 | Drehzahl-Stellwert der Solarpumpe, feiner aufgelöst als die Istdrehzahl |
| `Solar_Act_Power` | F5E8 | aktuelle Solarleistung in kW |
| `Solar_Tot_Yield` | F5EC | Solarertrag gesamt in kWh |
| `PS_gesamt_h_total_increasing` | F5EE | Betriebsstunden der Solarpumpe |
| `UBP_Ventil` | F690 | Umschaltventil Puffer (Klemme X1.3): 0 = unten laden, 1 = oben laden |
| `VIG_Impulszaehler` | F5EA | Impulszähler des Durchflussgebers (VIG), läuft modulo ~3600 |
| `Regler_Uhr_Minuten` | F5F0 | Minutenzähler der Regleruhr |

### Einsteller (ändern sich selten)

| Name | Register | Bedeutung |
|---|---|---|
| `D_KOL_ON` / `D_KOL_OFF` | F5DE / F5E0 | Überhöhung Kollektor zum Ladeziel, Ein / Aus (K) |
| `Puffer_Temp_Sollwert` | F5D4 | Puffer-Sollwert (Einsteller 18) |
| `Zusatzk_Diff_Aus` | F52E | Zusatzkessel Differenz Aus (Einsteller 30) |
| `Zusatzk_Temp_Minimum` | F69C | Zusatzkessel-Mindesttemperatur (Einsteller 27) |
| `TFK_Mittelwert` | F586 | Holzofen, gleitendes 10-Minuten-Mittel |
| `PS_Drehzahl_Minimum` | F57A | siehe „Offene Punkte“ |
| `Kollektor_Temp_Minimum` | F57E | siehe „Offene Punkte“ |

## Wie die Bedeutungen ermittelt wurden

Die meisten Register stammen aus einem vollständigen Lese-Scan des Bereichs F400–F6FF. Ihre Bedeutung
ergab sich aus dem Vergleich mit dem Display des Reglers und aus mehrtägigen Aufzeichnungen:

- **F5EA** steigt nur, solange die Solarpumpe läuft, proportional zur Drehzahl, und springt bei ~3600
  auf 0 zurück. Das ist ein Impulszähler des Durchflussgebers, kein Momentanwert in l/h.
- **F5E2** folgt der Istdrehzahl der Pumpe mit einer Korrelation von 0,997, aber in feineren Schritten.
- **F690** wechselt nur kurz vor geraden vollen Stunden. Zustand 1 fällt mit Laden des oberen,
  Zustand 0 mit Laden des unteren Pufferbereichs zusammen. Das passt zum Umschaltventil UBP.
- **F616** zeigt dieselbe Temperatur wie das Display für den Kollektor-Rücklauf (TKR). Die oft
  genannte Adresse F550 liefert bei dieser Hydraulikvariante konstant 0.

Die Daten wurden über 88 Stunden lückenlos aufgezeichnet, ohne Ausreißer.

## Einbinden

1. Die Datei in das Konfigurationsverzeichnis von ebusd legen, Unterordner `tem/`
   (z. B. `EBUSD_CONFIGPATH=/myconfig` im Docker-Container → `/myconfig/tem/…csv`).
2. ebusd mit `--scanconfig` starten bzw. neu starten. Der Regler wird beim Scan erkannt und die
   Datei automatisch geladen.
3. Prüfen: `ebusctl find -c PS551` listet alle Messages, `ebusctl read -c PS551 TBU_temperature`
   liest einen Wert.

Wer die Werte per MQTT nach Home Assistant gibt: Die automatische Discovery von ebusd legt nicht für
alle Messages Sensoren an. Fehlende lassen sich als MQTT-Sensoren auf `ebusd/PS551/<Name>` eintragen.

## Offene Punkte

- **F57A und F57E** liefern 30 % und 20 °C. Am Display stehen dagegen 35 % (PS-Mindestdrehzahl) und
  25 °C (Kollektor-Minimum). Vermutlich gehören diese Register zu Kollektor 2 bzw. Pumpe 2. Die Namen
  in der CSV sind daher wahrscheinlich falsch; die 35 % finden sich bei F6B4/F6B6.
- **F622** (`Kandidat_Leistung`) ist noch nicht gedeutet. Der Wert pendelt in 50er-Schritten zwischen
  etwa 300 und 8400 und bleibt nachts stehen.
- Das Register mit dem Volumenstrom in l/h (Menüpunkt 30 am Regler) ist noch nicht gefunden.
- Die Regleruhr geht 10–18 Minuten nach.

Hinweise und Ergänzungen, auch für andere Hydraulikvarianten, sind als Issue willkommen.

## Lizenz

MIT – siehe [LICENSE](LICENSE).
