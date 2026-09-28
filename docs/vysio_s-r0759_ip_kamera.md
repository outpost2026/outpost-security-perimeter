# Vysio S-R0759/29-23 DIGICAM — IP kamera, stručný český manuál

| Meta | Hodnota |
|------|---------|
| Model (prodej) | Vysio S-R0759/29-23 (DIGICAM), white-label venkovní Wi-Fi PTZ kamera |
| Zdroj manuálu | `docs/digicam_c-02_navod_cz.pdf` (20 str., CZ, oficiální návod DIGICAM C-02, staženo 2026-09-28 z Google Drive prodejce Alum.cz — shodný produkt, EAN 8052202113967) |
| Mobilní aplikace | **YCC365** (App Store / Google Play), alternativně web `https://www.eyeplusiot.com` |
| Role v perimetru | **L-verify doplněk** (živý obraz + oboustranný zvuk + notifikace) — nenahrazuje kaskádu L0–L3 ani fotopast HC-802A |
| Jistota | **conf 0,8** — specifikace ověřeny na 3 shodných listinách (njuskalo 45382839, Aukro DIGICAM P05, erli/arena PL); manuál je pro DIGICAM C-02/Vysio shodný hardware. conf 0,5 = přesná shoda firmwaru Vysio vs. DIGICAM (ověřit prvním zapnutím) |

---

## 1. Specifikace (dle listin, conf 0,8)

| Parametr | Hodnota |
|----------|---------|
| Rozlišení | 1080p Full HD (2 MPx CMOS, objektiv 3,6 mm) |
| PTZ | 320° horizontálně / 110° vertikálně (jiné listiny 350°/120° — brát rezervou) |
| Zoom | 4× digitální |
| Noční vidění | 3× IR LED (černobílé) + 4× bílá LED (barevný noční režim) |
| Audio | vstupní mikrofon + reproduktor = obousměrný zvuk |
| Detekce | detekce pohybu + zvuku, push notifikace do telefonu |
| Úložiště | microSD **8–128 GB**, C10, formát FAT32/exFAT (karta není v balení) |
| Wi-Fi | 2,4 GHz (802.11 b/g/n), **bez 5 GHz** |
| Napájení | **DC 12 V / 2 A** (adaptér součástí balení), odběr ~8 W (P05) |
| Krytí | IP66, ABS plast, barva bílá |
| Rozměry | 16 × 10 × 11 cm, 0,72 kg |
| Cloud | služba YCC365/eyeplusiot (Amazon AWS), 30 dní zdarma, poté placené předplatné přes PayPal |
| Výroba | 2021 (DIGICAM P05) |

## 2. Obsah balení

Kamera, napájecí adaptér 12 V, montážní sada (šrouby + hmoždinky), šroubovák pro kryt SD karty, manuál.

## 3. Montáž

1. Vyberte místo: venku, mimo dosah přímého deště stékajícího po objektivu, v dosahu Wi-Fi 2,4 GHz a zásuvky 12 V.
2. Kameru lze montovat **na stěnu i na strop** (při montáži pod střechu zapněte v aplikaci „Otočit kamerou o 180°").
3. Výška 2–3 m, objektiv směrem na kontrolní zónu (vstup/energetický uzel dle spatial plánu Outpostu).
4. Napájecí kabel táhněte s ohybem dolů (kapkový efekt), spoje v rozvaděči/krabce mimo dosah tryskové vody.

## 4. Instalace aplikace a přidání kamery (YCC365)

1. Stáhněte **YCC365** z App Store / Google Play.
2. Android: při prvním spuštění povolte **polohu (location service)** — jinak kamera neuvidí Wi-Fi. Odmítnutí = odinstalovat a nainstalovat znovu.
3. Registrace e-mailem (`Sign Up`), heslo 6–30 znaků (písmena + číslice), obnova přes `Forgot password`.
4. Přidejte kameru — tři metody:
   - **QR (doporučeno):** `Add device` → `Scan QR code to add` → reset kamery, potvrďte `Pressed the SET button` → zadejte SSID a heslo Wi-Fi → namiřte QR kód z telefonu na objektiv ze vzdálenosti **10–20 cm** (telefonem nemiřte) → po pípnutí `Heard the buzzing`.
   - **Chytrá konfigurace Wi-Fi:** kamera hlásí „Please use mobile phone for Wi-Fi configuration" → `Pressed the SET button` → čekejte na hlášku „Internet connected. Welcome to use cloud camera".
   - **Kabelová:** pouze modely s LAN portem — RJ45 k routeru → `Choose a wired network` → naskenujte QR na zařízení.
5. Hlasové kroky kamery při připojování: (1) „Please use mobile phone for Wi-Fi configuration" → (2) „Please wait for Wi-Fi connecting" → (3) „Please wait for internet connecting" → (4) „Internet connected. Welcome to use cloud camera".

## 5. SD karta (lokální záznam)

1. Vypnout kameru (ne vkládat za běhu).
2. Povolit šroub krytu SD prostoru šroubovákem z balení → vložit kartu → kryt zašroubovat (těsnění!).
3. Požadavky: 8–128 GB, C10, FAT32 nebo exFAT; doporučeno Kingston / SanDisk / Samsung.
4. Stav karty: `SD Card State` / `Check TF` v aplikaci. Po vložení se záznam ukládá průběžně (smyčka).

## 6. Denní provoz

- **Živý obraz:** pan/tilt gestem, 4× zoom, celá obrazovka, momentka, obousměrný zvuk.
- **Notifikace:** `Nastavení oznámení` → zapnout zprávu při pohybu / zvuku, rozvrh oznámení, notifikace telefonu. Při sledování živého videa notifikace nepřicházejí (záměrně).
- **Plán monitorování:** nabídka parametrů → `Device is On` (zapnout/vypnout kameru) + časový plán.
- **Noční vidění:** Vypnout / Zapnout / Auto.
- **Časová osa přehrávání (SD):** oranžová = alarm pohyb, modrá = alarm zvuku, šedá = běžný záznam, bílá = bez záznamu.
- **Cloud:** 30 dní zdarma, poté 3 tarify (měsíční/ročně) přes PayPal — pro Outpost **volitelné, nedoporučeno** (viz §8).

## 7. Přístup z PC

`https://www.eyeplusiot.com` — přihlášení stejným e-mailem a heslem jako v aplikaci. Funkce: 4× zoom, pan/tilt, obousměrný zvuk, zapínání kamery, kvalita obrazu, cloud časová osa.

## 8. Rizika a poznámky pro Outpost (conf 0,9)

| Riziko | Opatření |
|--------|----------|
| Cloudová závislost (YCC365 / eyeplusiot / AWS) | Primárně **lokální SD karta**; cloud jen jako doplněk. Po vypršení trial cloud video mizí, SD záznam zůstává. |
| Jeden kamera = jeden účet | Před přidáním na jiný účet odebrat kameru z původního (`Odebrat zařízení`). |
| Wi-Fi pouze 2,4 GHz | Router v dual režimu 2,4/5 GHz, skryté SSID zakázat, heslo bez speciálních znaků, minimum klientů. |
| Napájení 12 V / 2 A vs. 24 V rozvod Outpost | Samostatný zdroj 12 V (nebo DC-DC 24→12 V ≥ 25 W); odběr ~8 W kontinuálně. |
| Bez LAN portu u většiny kusů | Wi-Fi; pro kritické umístění ověřit, zda kus má RJ45. |
| Prach/horko/vlhko | Neinstalovat v uzavřeném nevětraném prostoru; čištění jen vlhkým hadříkem (bez lihu/rozpouštědel). |
| Vztah ke kaskádě | Kamera = L-verify vizuální vrstva; důkazní záznam zůstává u **HC-802A** (nezávislá důkazní vrstva). |

## 9. Časté poruchy (z originálu, str. 15–18)

- **Nelze přidat zařízení:** reset (tlačítko Reset po tón), jen 2,4 GHz, Android GPS zapnuto, kamera nesmí být vázaná na jiný účet.
- **Nelze přejít k dalšímu kroku:** router blízko, ne skrytá SSID, snížit počet Wi-Fi klientů, odstranit speciální znaky z hesla.
- **Karta nejde identifikovat:** neodpovídá požadavkům (C10, formát) nebo slabý Wi-Fi signál.
- **Kamera vypadává:** zkontrolovat napájení a internet, restart; jinak odebrat a znovu přidat.
- **Reset sítě při stěhování:** `Nastavení parametrů` → `Síť Wi-Fi` → vybrat novou; nebo `Device disconnected` → `TROUBLESHOOT`.

## 10. Údržba

- Žádné vnitřní opravy svépomocí — servis prodejce.
- Čistit měkkým hadříkem (vlhký/vlhký), objektiv suchým měkkým hadříkem.
- Likvidace: sběrný dvůr (WEEE značka přeškrtnutého koše), ne do domácího odpadu.

---

*Vytvořeno 2026-09-28. Zdroj: `docs/digicam_c-02_navod_cz.pdf` (CZ originál, 20 str.), spec z listin njuskalo/Aukro/erli (conf 0,8). Související: `docs/hc802a_fotopast.md`.*
