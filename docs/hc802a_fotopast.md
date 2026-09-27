# Fotopast HC-802A — registrace zařízení T01

**Model:** HC-802A (MagiCam HC802A / HC801A series) | **SN:** 6029
**Datum registrace:** 2026-09-27 | **Autor:** outpost2026
**Role:** **První bezpečnostní prvek systému security perimeter** — nezávislý, samostatný provoz (PIR + IR kamera), zatím bez integrace do ESP32 kaskády.
**Stav:** dnes instalace a test (2026-09-27)

---

## 1. Specifikace (dle manuálu + prodejní listiny)

| Parametr | Hodnota | Zdroj/conf |
|---|---|---|
| Foto | 20 MP, JPG | manuál (1,0) |
| Video | 1920×1080/30 fps, AVI/H.264, 10–90 s | manuál (1,0) |
| Detekce | **3× PIR, úhel 120°, dosah 1–80 ft (nastavitelný)** | manuál (1,0) |
| Spouštěč | **0,3 s** | manuál (1,0) |
| Interval mezi detekcemi | instant–30 min | manuál (1,0) |
| Noční IR | 36 LED (manuál) / 42 LED (prodejní listiny) — **NEJISTÉ, ověřit na kusu** | 0,7 |
| Dosah IR blesku | < 90 ft (~27 m) | manuál (0,9) |
| Úložiště | microSD **≤ 32 GB** | manuál (1,0) |
| Napájení | **4–8× AA** (8× doporučeno pro IR) **/ externí 6 V DC 1000 mA (jack 1,5 mm)** / LiT801 pack | manuál (1,0) |
| Provoz | −20…+70 °C | manuál (1,0) |
| Rozměry | 135 × 90 × 76 mm | manuál (1,0) |
| Barevný režim | barevně ve dne, B/W v noci | manuál (1,0) |
| Multiprise | 1/3/6/9 fotek na detekci | manuál (1,0) |

**Pozn.:** Waterproof stupeň v manuálu neuveden konkrétně; prodejní listiny UVádějí IP65/IP66 — **NEJISTÉ**.

---

## 2. Ovládání (manuál — překlad, 2026-09-27)

**Zdroj manuálu:** PDF `camera_hc802a_manuel1.pdf` (28 str., FR; forum.futura-sciences.com) — uložen v TEMP session; alternativy: scribd `Camera HC-802A User Manual (20MP-1080P)`.

### Přepínač režimu
| Poloha | Funkce |
|---|---|
| **OFF** | vypnuto |
| **TEST** | zapnutí + LCD + konfigurace (8 tlačítek) |
| **ON** | provoz — **LCD i panel NEFUNGUJÍ**; zpět do náhledu nutno TEST |

Při přepnutí na ON: červená LED bliká **~5 s** (start), pak detekce PIR.

### Tlačítka
- **MENU** — vstup do parametrů
- **REPLAY** — přehrání záznamů
- **SHOT** — manuální foto/video dle zvoleného režimu
- Šipky OK/šípky — navigace v menu

### Menu (položky)
| Sekce | Položky |
|---|---|
| **Camera** | Rozlišení 20/16/12 MP · Séquence 1/3/6/9 · ISO auto/100/200/400 · **Délka 1/5/10/30 s/min (interval)** · Camera ID |
| **Video** | Rozlišení 1080P/720P/VGA · Délka 10/30/60/90 s · Audio on/off |
| **Configuration** | **Mode: Camera / Video / Camera&Video / Timelapse** · Language · Timelapse interval 5/30/60 min · TV mode NTSC/PAL · **Date/Čas** · Minuterie (časovač) · **Heslo 4 číslice (výchozí 1314)** · **Format SD (maže vše!)** · Default · Version |

### Citlivost PIR (z troubleshootingu manuálu)
- **Teplé počasí → Low**, **studené → High**
- Nenasměrovat na zdroj tepla (slunce, zahřátý kámen/kov), větve, klacky před objektivem
- **Ideální směr dle manuálu: na sever**, otevřený prostor bez zdrojů tepla
- Blízko vodních ploch → falešné záběry; nocí může PIR detekovat dál než dosah IR → zkrátit dosah citlivostí

---

## 3. Instalační checklist (2026-09-27)

- [ ] **Baterie 8× AA** (alkalické; pro IR lepší NiMH/Li 1,5 V) — 4× AA IR blesk neutáhne
- [ ] **microSD formátovat** v menu (poprvé / po výměně) — ≤ 32 GB, kontakty ven
- [ ] Zapnout **TEST** → nastavit **Date/Čas** (kritické pro koreaci s logy perimetru)
- [ ] Nastavit Mode (doporučeno **Camera&Video** nebo Camera), interval, citlivost PIR
- [ ] **Heslo** (výchozí 1314) — zvážit změnu
- [ ] Umístit: **výška 1–2 m**, popruh na strom/sloup, směr **na vchod/východní stěnu**, mimo zdroje tepla a větve
- [ ] Přepnout **ON** → červená LED ~5 s → **průchozí test**: projít detekční zónou, ověřit záběr na SD
- [ ] Zkontrolovat noční test (IR) — po západu slunce
- [ ] Zapsat výsledek: doba výdrže baterií, počet záběrů/den, falešné poplachy

---

## 4. Vazba na perimeter (doporučená integrace — zatím NEaktivní)

- **Rola:** samostatná **důkazní vrstva** — poskytuje ground-truth záznam k validaci pozdější ESP32 kaskády (L0–L3) a PoC váhy (>40 kg): korelace timestampů fotopasti vs. logů.
- **Napájení nyní:** AA (nezávislé na 24 V systému — čistě nezávislý prvek).
- **Budoucí:** externí 6 V DC z DC-DC (jack 1,5 mm) → integrace na off-grid; případně čtení SD při servisní návštěvě.
- BOM viz `firmware/security_perimeter/Security_Perimeter_Architecture.md` §7.

---

*Registrace: 2026-09-27. Manuál: FR PDF (28 str.) + prodejní listiny; rozpory LED/IP označeny jako NEJISTÉ.*