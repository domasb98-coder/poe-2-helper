# PoE 2 Helper — Second-Monitor Build Companion

Tamsaus **Path of Exile 2 (1.0)** stiliaus vieno ekrano web įrankis antram monitoriui (*Anime Princess – Spark Comet Stormweaver 1.0*).

## Funkcionalumas
- **Act 1–6 / Endgame** perjungimas (veikia ir klavišai `1`–`6`) su automatiniu `Spirit` (`X/100`) ir `Weapon Set Passives` (`X/24`) skaitikliu.
- **Kairėje:** aktų checklistas su varnelėmis (progresas saugomas `localStorage`).
- **Dešinėje (5 kortelės):**
  - **Gemai:** `ACTIVE` / `SPIRIT` kortelės su spalvotais `INT` / `DEX` / `STR` support badge'ais + kompaktiška **Bosų rotacija**.
  - **Skill Tree:** 2 stulpelių išdėstymas su `Ascendancy`, prioritetais, Mobalytics 1.0 nuoroda ir visų aktų medžių paveikslėliais (pelės ratuko priartinimas + click-to-zoom).
  - **Regex:** 1-paspaudimo Vendor Regex kopijavimo mygtukai ir pastabos.
  - **Maršrutas:** vizualinė zonų schema su `→`, šakų/prizų žymomis ir „Kur bėgt / Layout tell“ orientyrais.
  - **Šmotai:** ginklų prioritetai, runos/charms, Chiming Staff (Set 2), unikalūs daiktai, CoEA/CI perėjimo checklistas ir greitos **PoE 2 Trade** nuorodos.
- **Saugus `Client.txt` stebėjimas (File System Access API, 100% tik skaitymui):**
  - Automatinis zonos paryškinimas (`You have entered [Zone Name]`) ir akto perjungimas.
  - Mirksintis raudonas įspėjimas + Web Audio API garsas zonose su 1.0 crash bugu (`Ogham Manor`, `Traitor's Passage`).
  - Auksinis pranešimas + tylus garsas zonose su nepažymėtais `+Spirit` / `+Weapon Set Passives` prizais ir `Level Up` Flask/Staff priminimai (`is now level X`).

## Kaip naudoti
1. Tiesiog atsidaryk `poe2_companion.html` (arba `index.html`) tiesiogiai **Chrome / Edge / Opera / Brave** naršyklėje — visi duomenys ir medžių paveikslėliai integruoti į failą, todėl serverio nereikia.
2. Norėdamas redaguoti duomenis per `data.json`, paleisk vietinį serverį (pvz., `python3 -m http.server 8080`) arba įjunk **GitHub Pages** šiai repozitorijai (`Settings → Pages → Branch: main`).
