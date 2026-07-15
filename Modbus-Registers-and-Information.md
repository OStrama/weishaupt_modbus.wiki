This is copied from [here](https://github.com/OStrama/weishaupt_modbus/discussions/179#discussion-10415137) and credits go to [@Varitas](https://github.com/Varitras)
-----
# Weishaupt Wärmepumpe – Modbus-TCP Registerreferenz

Konsolidiert aus der offiziellen Datenpunktliste **83807301** (1/2025-11), der Hersteller-xlsx (2022) und der [`weishaupt_modbus`](https://github.com/OStrama/weishaupt_modbus)-Home-Assistant-Integration — **live verifiziert** an einer WBB (Juli 2026).

> **Hinweis — Community-Referenz, ohne Gewähr.**
> Mit ⚠️ markierte Zeilen stehen **nicht** in der offiziellen Doku (aus Integration oder Register-Scan; live geprüft, aber inoffiziell).
> Schreiben auf Register kann den Betrieb der Wärmepumpe verändern, und das EEPROM des Reglers hat eine begrenzte Zahl Schreibzyklen — Nutzung auf eigene Gefahr.

---

## Verbindung & Konventionen

| Parameter | Wert |
|---|---|
| TCP-Port / Slave-ID | `502` / `1` (alle Geräte gleiche ID; Unterscheidung per IP) |
| Adressierung | **literal**: Doku-Adresse 30001 = Protokoll-Adresse 30001 (kein ±1-Offset). Je nach Modbus-Software ggf. ±1 nötig. |
| Function Codes | `3xxxx` → **FC4** (Input, lesen) · `4xxxx` → **FC3** (Holding, lesen) / **FC6** (schreiben) |
| Block-Lesen | max. **5 Register** am Stück, nur fortlaufend belegte |
| ⚠️ EEPROM | Schreibgrenze **100.000 Zugriffe** über Lebensdauer → Sollwerte selten schreiben! |
| ⚠️ Betriebsstatus | Interne Betriebszustände können Modbus-Vorgaben überstimmen → Status (30006 / 33101) regelmäßig mitlesen. |

---

## Datenformate & Spezialwerte

| Format | Typ | Wertebereich / Kodierung |
|---|---|---|
| Temperatur | signed short | **−500…5000 = −50,0…500,0 °C (÷10)** |
| Prozent / Feuchte | unsigned short | 0…100 % · `0xFFFF` (65535) = kein Wert |
| Sollwert | signed short | −32768 = keine Anforderung · 0 = aus · ±1…1500 = ±0,1…150,0 °C |
| Heizkennlinie | unsigned short | 0 = AUS · 5…150 = 0,05…1,50 (÷100) |
| Volumenstrom | unsigned short | ÷100 → m³/h |
| Energie | unsigned short | 0…65535 kWh (16 bit, läuft über!) |
| Digital | unsigned short | 0 = AUS · 1 = EIN · 2…65535 = undefiniert |
| Betriebsstunden / Zähler | unsigned short | 0…65535 h |

### Sensor-Spezialwerte (Format Temperatur / Sensor)

Pro Abfrage neu bewerten — **nicht** permanent.

| signed | unsigned / hex | Bedeutung |
|---|---|---|
| −32768 | 32768 · `0x8000` | kein Sensor installiert |
| −32767 | 32769 · `0x8001` | Fühler Unterbrechung (defekt) |
| −32766 | 32770 · `0x8002` | Fühler Kurzschluss |
| −32758 | 32778 · `0x800A` | Sensor-Digitalstatus AUS |
| −32757 | 32779 · `0x800B` | Sensor-Digitalstatus EIN |

---

## System

| Adresse | Name | FC | Zugriff | Format | Wertebereich / Kodierung |
|---|---|---|---|---|---|
| `30001` | Außentemperatur 1 | 4 | R | Temperatur | −50,0…500,0 °C (÷10) |
| `30002` | Außentemperatur 2 (Luftansaug) | 4 | R | Temperatur | −50,0…500,0 °C |
| `30003` | Fehler | 4 | R | Fehlercode | N = Fehlercode · 65535 = kein Fehler |
| `30004` | Warnung | 4 | R | Fehlercode | N = Warncode · 65535 = keine Warnung |
| `30005` | Fehlerfrei | 4 | R | Status | 0 = Fehler aktiv · 1 = störungsfreier Betrieb |
| `30006` | Betriebsstatusanzeige | 4 | R | Status | 0…43 → [Code-Tabelle unten](#betriebsstatusanzeige--codes-043) |
| `40001` | Systembetriebsart | 3 | R/W | Auswahl | 0=AUTOMATIK · 1=HEIZEN · 2=KÜHLEN · 3=SOMMER · 4=STANDBY · 5=2.WEZ |
| `40002` | Sollwert PV ⚠️ | 3 | R/W | Sollwert | PV-Eigenstrom-Leistungsvorgabe (s. Doku Kap. 4.3) |

---

## Heizkreis 1

HK2–5: gleiche Register mit Offset **+100 / +200 / +300 / +400** (z. B. HK2-Raumtemp = `31202`).

| Adresse | Name | FC | Zugriff | Format | Wertebereich / Kodierung |
|---|---|---|---|---|---|
| `31101` | Raumsolltemperatur | 4 | R | Temperatur | 16…28 °C |
| `31102` | Raumtemperatur | 4 | R | Temperatur | −50…500 °C · `0x8000` = kein Raumfühler |
| `31103` | Raumfeuchte | 4 | R | Prozent | 0…100 % · `0xFFFF` = kein Wert |
| `31104` | Vorlaufsolltemperatur | 4 | R | Temperatur | −50…500 °C |
| `31105` | Vorlauftemperatur (HZ) | 4 | R | Temperatur | −50…500 °C |
| `31106` | unbekannt ⚠️ | 4 | R | ? | undokumentiert; antwortet (live 0) |
| `41101` | HZ-Konfiguration | 3 | R | Status | 0=AUS · 1=PUMPENKREIS · 2=MISCHKREIS · 3=SOLLWERT (Pumpe M1) |
| `41102` | Anforderung Typ | 3 | R/W | Auswahl | 0=AUS · 1=witterungsgeführt · 2=konstant |
| `41103` | Betriebsart | 3 | R/W | Auswahl | 0=AUTOMATIK · 1=KOMFORT · 2=NORMAL · 3=ABSENK · 4=STANDBY |
| `41104` | Pause / Party | 3 | R/W | Auswahl | 1…24 = Pause 12,0…0,5 h · 25 = aus · 26…49 = Party 0,5…12,0 h |
| `41105` | Raumsolltemp. Komfort | 3 | R/W | Temperatur | 16…28 °C (Schritt 0,5) |
| `41106` | Raumsolltemp. Normal | 3 | R/W | Temperatur | 16…28 °C |
| `41107` | Raumsolltemp. Absenk | 3 | R/W | Temperatur | 16…28 °C |
| `41108` | Heizkennlinie | 3 | R/W | Kennlinie | 0 = AUS (Sollwertabschaltung) · 5…150 = 0,05…1,50 |
| `41109` | Sommer/Winter-Umschaltung | 3 | R/W | Temperatur | 3,0…30,0 °C · 32768 = ohne Sommerabschaltung |
| `41110` | Heizen Konstanttemperatur | 3 | R/W | Temperatur | 16…28 °C (Schritt 0,5, lt. Integration; Doku 20,0…45,0) |
| `41111` | Heizen Konstanttemp. Absenk | 3 | R/W | Temperatur | 16…28 °C (Schritt 0,5, lt. Integration; Doku 20,0…30,0; 32768 = ohne) |
| `41112` | Kühlen Konstanttemperatur | 3 | R/W | Temperatur | 16…28 °C (Schritt 0,5, lt. Integration) |

---

## Warmwasser

| Adresse | Name | FC | Zugriff | Format | Wertebereich / Kodierung |
|---|---|---|---|---|---|
| `32101` | WW-Solltemperatur | 4 | R | Temperatur | 5,5…60 °C |
| `32102` | WW-Temperatur | 4 | R | Temperatur | −50…500 °C |
| `42101` | WW-Konfiguration | 3 | R | Status | 0 = AUS · 1 = Umlenkventil · 8 = Pumpe |
| `42102` | Warmwasser-Push | 3 | R/W | Auswahl | 0 = AUS · 5…240 min |
| `42103` | Warmwasser Normal | 3 | R/W | Temperatur | 5,5…60 °C |
| `42104` | Warmwasser Absenk | 3 | R/W | Temperatur | 5,5…60 °C |
| `42105` | SG-Ready Anhebung | 3 | R/W | Temperatur | 0…30 °C · `0x8000` wenn nicht verfügbar |

---

## Wärmepumpe

| Adresse | Name | FC | Zugriff | Format | Wertebereich / Kodierung |
|---|---|---|---|---|---|
| `33101` | Betrieb | 4 | R | Status | 0…43 → [Code-Tabelle unten](#betriebsstatusanzeige--codes-043) |
| `33102` | Störmeldung | 4 | R | Status | 0 = Störung · 1 = störungsfrei |
| `33103` | Leistungsanforderung | 4 | R | Prozent | 0…100 % |
| `33104` | Vorlauftemperatur | 4 | R | Temperatur | −50…500 °C |
| `33105` | Rücklauftemperatur | 4 | R | Temperatur | −50…500 °C |
| `33106` | Verdampfungstemperatur ⚠️ | 4 | R | Temperatur | undokumentiert; live plausibel |
| `33107` | Verdichtersauggastemp. ⚠️ | 4 | R | Temperatur | undokumentiert; live plausibel |
| `33108` | Weiche | 4 | R | Temperatur | −50…500 °C (2025 offiziell) |
| `33109` | Regenerativ (Anforderung Vorlauf) | 4 | R | Temperatur | −50…500 °C (2025 offiziell) |
| `33110` | Puffer | 4 | R | Temperatur | −50…500 °C (2025 offiziell) |
| `33111` | Summenvorlauf (B7) | 4 | R | Temperatur | −50…500 °C (2025 offiziell) |
| `33126` | unbekannt ⚠️ | 4 | R | ? | Scan-Fund; antwortet (live 0); nirgends dokumentiert |
| `43101` | Konfiguration | 3 | R | Status | Konfig-Code (live 4) |
| `43102` | Ruhemodus | 3 | R | Auswahl | Code (live 0) |
| `43103` | Pumpe Einschaltart | 3 | R | Auswahl | Code (live 1) |
| `43104` | Pumpe Leistung Heizen | 3 | R | Prozent | 0…100 % |
| `43105` | Pumpe Leistung Kühlen | 3 | R | Prozent | 0…100 % |
| `43106` | Pumpe Leistung Warmwasser | 3 | R | Prozent | 0…100 % |
| `43107` | Pumpe Leistung Abtaubetrieb | 3 | R | Prozent | 0…100 % |
| `43108` | Volumenstrom Heizen | 3 | R | Volumenstrom | ÷100 → m³/h (live 1,68) |
| `43109` | Volumenstrom Kühlen | 3 | R | Volumenstrom | ÷100 → m³/h |
| `43110` | Volumenstrom Warmwasser | 3 | R | Volumenstrom | ÷100 → m³/h |

> ⚠️ Die Hersteller-Doku (2022) listet **43101 doppelt** (Konfiguration *und* Ruhemodus) — Tippfehler. Reale Belegung wie oben (live verifiziert: 43104–43107 = Pumpenleistung %, 43108–43110 = Volumenstrom).
>
> ℹ️ 43102–43110 sind Holding-Register, werden von der Integration aber **read-only** ausgegeben (`NUMBER_RO`).

---

## 2. Wärmeerzeuger

| Adresse | Name | FC | Zugriff | Format | Wertebereich / Kodierung |
|---|---|---|---|---|---|
| `34101` | Status 2. WEZ | 4 | R | Digital | 0 = AUS · 1 = EIN |
| `34102` | Betriebsstunden 2. WEZ | 4 | R | Zähler | 0…65535 h |
| `34103` | Schaltspiele 2. WEZ | 4 | R | Zähler | 0…65535 (alte Doku; in 2025-Liste nicht mehr geführt) |
| `34104` | Status E-Heizung 1 | 4 | R | Digital | 0 = AUS · 1 = EIN |
| `34105` | Status E-Heizung 2 | 4 | R | Digital | 0 = AUS · 1 = EIN |
| `34106` | Betriebsstunden E-Heizung 1 | 4 | R | Zähler | 0…65535 h |
| `34107` | Betriebsstunden E-Heizung 2 | 4 | R | Zähler | 0…65535 h |
| `44101` | W2-Konfiguration | 3 | R | Status | Konfig-Code · 255 = nicht vorhanden (live) |
| `44102` | Konfiguration EP1 ⚠️ | 3 | R | Status | Konfig-Code (live 5); in Doku nicht gelistet |
| `44103` | Konfiguration EP2 ⚠️ | 3 | R | Status | Konfig-Code (live 6); in Doku nicht gelistet |
| `44104` | Grenztemperatur | 3 | R/W | Temperatur | −20…40 °C · `0x8000` wenn inaktiv |
| `44105` | Bivalenztemperatur | 3 | R/W | Temperatur | −20…40 °C (live −20,0) |
| `44106` | Bivalenztemperatur WW | 3 | R/W | Temperatur | −20…40 °C (live −20,0) |

> ⚠️ Die Hersteller-Doku (2022) listet Grenz-/Bivalenztemperatur auf 44102–44104 — real liegen sie auf **44104–44106** (EP1/EP2-Konfig dazwischen; live verifiziert). Repo-Namen für 34102/34103/34106 weichen von der 2025-Doku ab.

---

## Eingänge

| Adresse | Name | FC | Zugriff | Format | Wertebereich / Kodierung |
|---|---|---|---|---|---|
| `35101` | SG-Ready 1 | 4 | R | Digital | 0 = AUS · 1 = EIN |
| `35102` | SG-Ready 2 | 4 | R | Digital | 0 = AUS · 1 = EIN |
| `35103` | Eingang H1.2 | 4 | R | Sensor | Temp −50…500 °C oder Digital-Spezialwerte (live `0x800A` = Digital AUS) |
| `35104` | Eingang H1.3 | 4 | R | Sensor | wie H1.2 |
| `35105` | Eingang H1.4 | 4 | R | Sensor | wie H1.2 |
| `35106` | Eingang H1.5 | 4 | R | Sensor | wie H1.2 |
| `35107` | Eingang DE1 | 4 | R | Digital | 0 = AUS · 1 = EIN |
| `35108` | Eingang DE2 | 4 | R | Digital | 0 = AUS · 1 = EIN |
| `45101`–`45108` | Konfiguration SGR1 · SGR2 · H1.2 · H1.3 · H1.4 · H1.5 · DE1 · DE2 | 3 | R | Status | Konfig-Codes (live 1/2/3/4/3/4/0xFFFF/0xFFFF) |

> ℹ️ Die `weishaupt_modbus`-Integration bezeichnet H1.2–H1.5 (35103–35106) als *Ausgang* (Output); es sind Multifunktions-Klemmen.

---

## Statistik

Alle FC4, R, unsigned 0…65535 kWh. Suffix: `x1` = heute · `x2` = gestern · `x3` = Monat · `x4` = Jahr.

| Basis | Gruppe | Notiz |
|---|---|---|
| `36101`–`36104` | Gesamt-Energie | kWh |
| `36201`–`36204` | Heizen-Energie | kWh |
| `36301`–`36304` | Warmwasser-Energie | kWh |
| `36401`–`36404` | Kühlen-Energie | kWh |
| `36501`–`36504` | Abtauen-Energie ⚠️ | kWh · undokumentiert, antwortet live |
| `36601`–`36604` | Gesamt-Energie II ⚠️ | kWh · undokumentiert, antwortet live |
| `36701`–`36704` | Elektrische Energie ⚠️ | kWh · undokumentiert — nützlich für COP / Arbeitszahl |
| `36801` | unbekannt ⚠️ | antwortet (live 0); Bedeutung unklar |

---

## Betriebsstatusanzeige — Codes 0…43

Für Register `30006` & `33101` (Stand 2025-Doku).

| Code | Bedeutung | Code | Bedeutung |
|---|---|---|---|
| 0 | undefiniert | 22 | Umschaltung HZ/KÜ |
| 1 | Relaistest | 23 | Kühlbetrieb |
| 2 | Notaus | 24 | passive Kühlung |
| 3 | Diagnose | 25 | Sommerbetrieb |
| 4 | Handbetrieb | 26 | Schwimmbad |
| 5 | Handbetrieb Heizen | 27 | Urlaub |
| 6 | Handbetrieb Kühlen | 28 | Estrich |
| 7 | manueller Abtaubetrieb | 29 | gesperrt |
| 8 | Abtauen | 30 | Sperre AT |
| 9 | 2. WEZ | 31 | Sperre Sommer |
| 10 | EVU-Sperre | 32 | Sperre Winter |
| 11 | SG Tarif | 33 | Einsatzgrenze |
| 12 | SG Maximal | 34 | HK-Sperre |
| 13 | Tarifladung | **35** | **Bereitschaft** ¹ |
| 14 | erhöhter Betrieb | **36** | **Regenerativ** ² |
| 15 | Standzeit | **37** | **SGR3 Heizen** ² |
| 16 | Standbybetrieb | **38** | **SGR3 Kühlen** ² |
| 17 | Spülbetrieb | **39** | **SGR3 Warmwasser** ² |
| 18 | Frostschutz | **40** | **SGR4 Heizen** ² |
| 19 | Heizbetrieb | **41** | **SGR4 Kühlen** ² |
| 20 | Warmwasserbetrieb | **42** | **SGR4 Warmwasser** ² |
| 21 | Legionellenschutz | **43** | **Ölrückführung** ² |
| | | 44…65535 | undefiniert |

¹ Ältere Doku / die Integration nennen Code 35 *„Absenk"* — die 2025-Doku sagt *„BEREITSCHAFT"*.
² Neu in Datenpunktliste 1/2025-11.

---

### Legende & Quellen

**Legende:** R = nur lesen · R/W = lesen/schreiben (FC6) · ⚠️ = nicht in offizieller Doku (Integration / Scan; live geprüft, inoffiziell). Temperaturen als signed short ÷10.

**Quellen:**
- Weishaupt Datenpunktliste Modbus TCP (WWP), Dok.-Nr. **83807301**, 1/2025-11 (gilt für WAB / WBB / WSB / WGB)
- Hersteller-xlsx (2022)
- [`OStrama/weishaupt_modbus`](https://github.com/OStrama/weishaupt_modbus)-Integration
- Eigene Live-Verifikation an einer WBB (Juli 2026)



EN
-----

# Weishaupt Heat Pump – Modbus TCP Register Reference

Consolidated from the official data-point list **83807301** (1/2025-11), the manufacturer xlsx (2022), and the [`weishaupt_modbus`](https://github.com/OStrama/weishaupt_modbus) Home Assistant integration — **live-verified** on a WBB unit (July 2026).

> **Disclaimer — community reference, no guarantee.**
> Rows marked ⚠️ are **not** in the official documentation (found via the integration or register scans; live-checked but unofficial).
> Writing to registers can change how the heat pump operates and the controller EEPROM has a limited number of write cycles — use at your own risk.

---

## Connection & Conventions

| Parameter | Value |
|---|---|
| TCP port / Slave ID | `502` / `1` (all devices use the same ID; distinguished by IP) |
| Addressing | **literal**: doc address 30001 = protocol address 30001 (no ±1 offset). Depending on your Modbus software, ±1 may be required. |
| Function codes | `3xxxx` → **FC4** (input, read) · `4xxxx` → **FC3** (holding, read) / **FC6** (write) |
| Block read | max. **5 registers** at once, only contiguously used ones |
| ⚠️ EEPROM | Write limit **100,000 accesses** over lifetime → write setpoints rarely! |
| ⚠️ Operating status | Internal operating states can override Modbus commands → read status (30006 / 33101) regularly. |

---

## Data Formats & Special Values

| Format | Type | Value range / encoding |
|---|---|---|
| Temperature | signed short | **−500…5000 = −50.0…500.0 °C (÷10)** |
| Percent / humidity | unsigned short | 0…100 % · `0xFFFF` (65535) = no value |
| Setpoint | signed short | −32768 = no demand · 0 = off · ±1…1500 = ±0.1…150.0 °C |
| Heating curve | unsigned short | 0 = OFF · 5…150 = 0.05…1.50 (÷100) |
| Flow rate | unsigned short | ÷100 → m³/h |
| Energy | unsigned short | 0…65535 kWh (16-bit, overflows!) |
| Digital | unsigned short | 0 = OFF · 1 = ON · 2…65535 = undefined |
| Operating hours / counter | unsigned short | 0…65535 h |

### Sensor special values (temperature / sensor format)

Re-evaluate on **each** poll — these are not permanent states.

| signed | unsigned / hex | Meaning |
|---|---|---|
| −32768 | 32768 · `0x8000` | no sensor installed |
| −32767 | 32769 · `0x8001` | sensor open circuit (faulty) |
| −32766 | 32770 · `0x8002` | sensor short circuit |
| −32758 | 32778 · `0x800A` | sensor digital status OFF |
| −32757 | 32779 · `0x800B` | sensor digital status ON |

---

## System

| Address | Name | FC | Access | Format | Value range / encoding |
|---|---|---|---|---|---|
| `30001` | Outdoor temperature 1 | 4 | R | Temperature | −50.0…500.0 °C (÷10) |
| `30002` | Outdoor temperature 2 (air intake) | 4 | R | Temperature | −50.0…500.0 °C |
| `30003` | Error | 4 | R | Error code | N = error code · 65535 = no error |
| `30004` | Warning | 4 | R | Error code | N = warning code · 65535 = no warning |
| `30005` | Error-free | 4 | R | Status | 0 = error active · 1 = fault-free operation |
| `30006` | Operating status display | 4 | R | Status | 0…43 → [code table below](#operating-status-display--codes-043) |
| `40001` | System operating mode | 3 | R/W | Selection | 0=AUTO · 1=HEATING · 2=COOLING · 3=SUMMER · 4=STANDBY · 5=2nd heat gen. |
| `40002` | PV setpoint ⚠️ | 3 | R/W | Setpoint | PV self-consumption power setpoint (see docs ch. 4.3) |

---

## Heating Circuit 1

HC2–5: same registers with offset **+100 / +200 / +300 / +400** (e.g. HC2 room temp = `31202`).

| Address | Name | FC | Access | Format | Value range / encoding |
|---|---|---|---|---|---|
| `31101` | Room setpoint temperature | 4 | R | Temperature | 16…28 °C |
| `31102` | Room temperature | 4 | R | Temperature | −50…500 °C · `0x8000` = no room sensor |
| `31103` | Room humidity | 4 | R | Percent | 0…100 % · `0xFFFF` = no value |
| `31104` | Flow setpoint temperature | 4 | R | Temperature | −50…500 °C |
| `31105` | Flow temperature (heating) | 4 | R | Temperature | −50…500 °C |
| `31106` | unknown ⚠️ | 4 | R | ? | undocumented; responds (live 0) |
| `41101` | Heating configuration | 3 | R | Status | 0=OFF · 1=PUMP CIRCUIT · 2=MIXED CIRCUIT · 3=SETPOINT (pump M1) |
| `41102` | Demand type | 3 | R/W | Selection | 0=OFF · 1=weather-compensated · 2=constant |
| `41103` | Operating mode | 3 | R/W | Selection | 0=AUTO · 1=COMFORT · 2=NORMAL · 3=SETBACK · 4=STANDBY |
| `41104` | Pause / Party | 3 | R/W | Selection | 1…24 = pause 12.0…0.5 h · 25 = off · 26…49 = party 0.5…12.0 h |
| `41105` | Room setpoint Comfort | 3 | R/W | Temperature | 16…28 °C (step 0.5) |
| `41106` | Room setpoint Normal | 3 | R/W | Temperature | 16…28 °C |
| `41107` | Room setpoint Setback | 3 | R/W | Temperature | 16…28 °C |
| `41108` | Heating curve | 3 | R/W | Curve | 0 = OFF (setpoint shutdown) · 5…150 = 0.05…1.50 |
| `41109` | Summer/winter switchover | 3 | R/W | Temperature | 3.0…30.0 °C · 32768 = no summer shutdown |
| `41110` | Heating constant temperature | 3 | R/W | Temperature | 16…28 °C (step 0.5, per integration; docs 20.0…45.0) |
| `41111` | Heating constant temp. setback | 3 | R/W | Temperature | 16…28 °C (step 0.5, per integration; docs 20.0…30.0; 32768 = none) |
| `41112` | Cooling constant temperature | 3 | R/W | Temperature | 16…28 °C (step 0.5, per integration) |

---

## Domestic Hot Water (DHW)

| Address | Name | FC | Access | Format | Value range / encoding |
|---|---|---|---|---|---|
| `32101` | DHW setpoint temperature | 4 | R | Temperature | 5.5…60 °C |
| `32102` | DHW temperature | 4 | R | Temperature | −50…500 °C |
| `42101` | DHW configuration | 3 | R | Status | 0 = OFF · 1 = diverter valve · 8 = pump |
| `42102` | DHW push | 3 | R/W | Selection | 0 = OFF · 5…240 min |
| `42103` | DHW Normal | 3 | R/W | Temperature | 5.5…60 °C |
| `42104` | DHW Setback | 3 | R/W | Temperature | 5.5…60 °C |
| `42105` | SG-Ready boost | 3 | R/W | Temperature | 0…30 °C · `0x8000` if not available |

---

## Heat Pump

| Address | Name | FC | Access | Format | Value range / encoding |
|---|---|---|---|---|---|
| `33101` | Operation | 4 | R | Status | 0…43 → [code table below](#operating-status-display--codes-043) |
| `33102` | Fault message | 4 | R | Status | 0 = fault · 1 = fault-free |
| `33103` | Power demand | 4 | R | Percent | 0…100 % |
| `33104` | Flow temperature | 4 | R | Temperature | −50…500 °C |
| `33105` | Return temperature | 4 | R | Temperature | −50…500 °C |
| `33106` | Evaporation temperature ⚠️ | 4 | R | Temperature | undocumented; plausible live |
| `33107` | Compressor suction gas temp. ⚠️ | 4 | R | Temperature | undocumented; plausible live |
| `33108` | Hydraulic separator | 4 | R | Temperature | −50…500 °C (2025 official) |
| `33109` | Regenerative (flow demand) | 4 | R | Temperature | −50…500 °C (2025 official) |
| `33110` | Buffer | 4 | R | Temperature | −50…500 °C (2025 official) |
| `33111` | Common flow (B7) | 4 | R | Temperature | −50…500 °C (2025 official) |
| `33126` | unknown ⚠️ | 4 | R | ? | scan find; responds (live 0); documented nowhere |
| `43101` | Configuration | 3 | R | Status | config code (live 4) |
| `43102` | Quiet mode | 3 | R | Selection | code (live 0) |
| `43103` | Pump start mode | 3 | R | Selection | code (live 1) |
| `43104` | Pump power heating | 3 | R | Percent | 0…100 % |
| `43105` | Pump power cooling | 3 | R | Percent | 0…100 % |
| `43106` | Pump power DHW | 3 | R | Percent | 0…100 % |
| `43107` | Pump power defrost | 3 | R | Percent | 0…100 % |
| `43108` | Flow rate heating | 3 | R | Flow rate | ÷100 → m³/h (live 1.68) |
| `43109` | Flow rate cooling | 3 | R | Flow rate | ÷100 → m³/h |
| `43110` | Flow rate DHW | 3 | R | Flow rate | ÷100 → m³/h |

> ⚠️ The manufacturer docs (2022) list **43101 twice** (Configuration *and* Quiet mode) — a typo. Real assignment as above (live-verified: 43104–43107 = pump power %, 43108–43110 = flow rate).
>
> ℹ️ 43102–43110 are holding registers, but the `weishaupt_modbus` integration exposes them **read-only** (`NUMBER_RO`).

---

## 2nd Heat Generator

| Address | Name | FC | Access | Format | Value range / encoding |
|---|---|---|---|---|---|
| `34101` | Status 2nd heat gen. | 4 | R | Digital | 0 = OFF · 1 = ON |
| `34102` | Operating hours 2nd heat gen. | 4 | R | Counter | 0…65535 h |
| `34103` | Switching cycles 2nd heat gen. | 4 | R | Counter | 0…65535 (old docs; no longer listed in the 2025 list) |
| `34104` | Status electric heater 1 | 4 | R | Digital | 0 = OFF · 1 = ON |
| `34105` | Status electric heater 2 | 4 | R | Digital | 0 = OFF · 1 = ON |
| `34106` | Operating hours electric heater 1 | 4 | R | Counter | 0…65535 h |
| `34107` | Operating hours electric heater 2 | 4 | R | Counter | 0…65535 h |
| `44101` | W2 configuration | 3 | R | Status | config code · 255 = not present (live) |
| `44102` | Configuration EP1 ⚠️ | 3 | R | Status | config code (live 5); not listed in docs |
| `44103` | Configuration EP2 ⚠️ | 3 | R | Status | config code (live 6); not listed in docs |
| `44104` | Limit temperature | 3 | R/W | Temperature | −20…40 °C · `0x8000` if inactive |
| `44105` | Bivalence temperature | 3 | R/W | Temperature | −20…40 °C (live −20.0) |
| `44106` | Bivalence temperature DHW | 3 | R/W | Temperature | −20…40 °C (live −20.0) |

> ⚠️ The manufacturer docs (2022) list limit/bivalence temperature at 44102–44104 — they are actually at **44104–44106** (EP1/EP2 config in between; live-verified). Repo names for 34102/34103/34106 differ from the 2025 docs.

---

## Inputs

| Address | Name | FC | Access | Format | Value range / encoding |
|---|---|---|---|---|---|
| `35101` | SG-Ready 1 | 4 | R | Digital | 0 = OFF · 1 = ON |
| `35102` | SG-Ready 2 | 4 | R | Digital | 0 = OFF · 1 = ON |
| `35103` | Input H1.2 | 4 | R | Sensor | temp −50…500 °C or digital special values (live `0x800A` = digital OFF) |
| `35104` | Input H1.3 | 4 | R | Sensor | like H1.2 |
| `35105` | Input H1.4 | 4 | R | Sensor | like H1.2 |
| `35106` | Input H1.5 | 4 | R | Sensor | like H1.2 |
| `35107` | Input DE1 | 4 | R | Digital | 0 = OFF · 1 = ON |
| `35108` | Input DE2 | 4 | R | Digital | 0 = OFF · 1 = ON |
| `45101`–`45108` | Configuration SGR1 · SGR2 · H1.2 · H1.3 · H1.4 · H1.5 · DE1 · DE2 | 3 | R | Status | config codes (live 1/2/3/4/3/4/0xFFFF/0xFFFF) |

> ℹ️ The `weishaupt_modbus` integration labels H1.2–H1.5 (35103–35106) as *Ausgang* (output); on Weishaupt controllers these are multifunction terminals.

---

## Statistics

All FC4, R, unsigned 0…65535 kWh. Suffix: `x1` = today · `x2` = yesterday · `x3` = month · `x4` = year.

| Base | Group | Notes |
|---|---|---|
| `36101`–`36104` | Total energy | kWh |
| `36201`–`36204` | Heating energy | kWh |
| `36301`–`36304` | DHW energy | kWh |
| `36401`–`36404` | Cooling energy | kWh |
| `36501`–`36504` | Defrost energy ⚠️ | kWh · undocumented, responds live |
| `36601`–`36604` | Total energy II ⚠️ | kWh · undocumented, responds live |
| `36701`–`36704` | Electrical energy ⚠️ | kWh · undocumented — useful for COP/SPF |
| `36801` | unknown ⚠️ | responds (live 0); meaning unclear |

---

## Operating Status Display — Codes 0…43

For registers `30006` & `33101` (per 2025 docs).

| Code | Meaning | Code | Meaning |
|---|---|---|---|
| 0 | undefined | 22 | switchover heat/cool |
| 1 | relay test | 23 | cooling operation |
| 2 | emergency stop | 24 | passive cooling |
| 3 | diagnostics | 25 | summer operation |
| 4 | manual operation | 26 | swimming pool |
| 5 | manual operation heating | 27 | holiday |
| 6 | manual operation cooling | 28 | screed drying |
| 7 | manual defrost | 29 | locked |
| 8 | defrost | 30 | lockout (outdoor temp) |
| 9 | 2nd heat gen. | 31 | lockout (summer) |
| 10 | utility lockout | 32 | lockout (winter) |
| 11 | SG tariff | 33 | operating limit |
| 12 | SG maximum | 34 | heating-circuit lockout |
| 13 | tariff charging | **35** | **standby / ready** ¹ |
| 14 | boosted operation | **36** | **regenerative** ² |
| 15 | idle time | **37** | **SGR3 heating** ² |
| 16 | standby operation | **38** | **SGR3 cooling** ² |
| 17 | flushing operation | **39** | **SGR3 DHW** ² |
| 18 | frost protection | **40** | **SGR4 heating** ² |
| 19 | heating operation | **41** | **SGR4 cooling** ² |
| 20 | DHW operation | **42** | **SGR4 DHW** ² |
| 21 | anti-legionella | **43** | **oil return** ² |
| | | 44…65535 | undefined |

¹ Older docs / the integration call code 35 *"Setback"* — the 2025 docs say *"STANDBY / READY"*.
² New in data-point list 1/2025-11.

---

### Legend & Sources

**Legend:** R = read only · R/W = read/write (FC6) · ⚠️ = not in official docs (integration / scan; live-checked, unofficial). Temperatures are signed short ÷10.

**Sources:**
- Weishaupt data-point list Modbus TCP (WWP), doc. no. **83807301**, 1/2025-11 (applies to WAB / WBB / WSB / WGB)
- Manufacturer xlsx (2022)
- [`OStrama/weishaupt_modbus`](https://github.com/OStrama/weishaupt_modbus) integration
- Own live verification on a WBB unit (July 2026)