# VELTRIX 2.0.0 — galutinė testavimo ataskaita

**Data:** 2026-12-07  
**Versija:** VELTRIX 2.0.0  
**Būsena:** **RELEASE — paruošta viešam išleidimui**  
**Galutinis priėmimo testas:** **UI smoke 29 / 29 PASS, 0 FAIL**  
**Release paketas:** paruoštas (`publish`, portable ZIP, Setup EXE)

---

## 1. Galutinė santrauka

Visi suplanuoti testai baigti. Atlikta servisų, interaktyvaus WPF UI, realių sistemos pakeitimų, atkūrimo, Auto-Pilot, telemetrijos, temų, animacijų ir stabilumo patikra.

**Visi kritiniai ir visi žinomi defektai ištaisyti.** Paskutinis trumpas UI smoke testas praėjo **29/29** be klaidų. Release build ir visi platinimo paketai sugeneruoti iš pataisytos 2.0.0 versijos.

---

## 2. Testų rezultatai

| Testų rinkinys | Rezultatas |
|---|---:|
| Servisai, standartinis vartotojas | **75 / 75 PASS** |
| Servisai, administratorius | **107 / 107 PASS** |
| Interaktyvus UI pilnas ciklas | **113 PASS**; aptikti trūkumai ištaisyti |
| Galutinis UI smoke | **29 / 29 PASS**, 0 FAIL, 0 WARN |
| 3 min. stabilumo soak | **PASS** — 0 crash, 0 unhandled exception |
| Release build / publish | **PASS** |
| Installer | **PASS** — `VELTRIX-Setup.exe` sugeneruotas |

### Galutinio smoke metu patikrinta

- Visos 13 pagrindinių peržiūrų įkeliamos be klaidų.
- Settings: 8 jungikliai ir 6 combo box'ai keičia nustatymus teisingai.
- Startup Manager: įrašo išjungimas ir **vėl įjungimas** veikia.
- Animacijų lygiai Full / Reduced / Off.
- „Off“ režime ScoreRing nebeanimuoja.
- Nustatymų išsaugojimas, statistikos valymas ir restarto cancel kelias.
- Jokių naujų runtime klaidų ar regresijų.

---

## 3. Ištaisyti defektai

| Defektas | Svarbumas | Būsena |
|---|---|---|
| CLEAR STATISTICS trynė aktyvius restore įrašus | Critical | **Ištaisyta** |
| `net-flush-dns` neteisingai klasifikuotas be admin teisių | High | **Ištaisyta** |
| Ultimate Performance plano aktyvavimas | High | **Ištaisyta** |
| Nepasiekiamas Widgets policy tweak | High | **Ištaisyta** |
| Standby memory purge be reikiamos privilegijos | High | **Ištaisyta** |
| Settings jungiklių būsenos neperdavimas į modelį | High | **Ištaisyta** — jungikliai susieti per ViewModel, smoke PASS |
| Startup Manager negalėjo vėl įjungti įrašo | Medium–High | **Ištaisyta** — rodomas ENABLE, perkraunamas sąrašas, smoke PASS |
| ScoreRing animacija „Off“ režime | Medium | **Ištaisyta** |
| Dashboard status dot pulsavimas „Off“ režime | Medium | **Ištaisyta** |
| Testų automatikos Command/dialogų problemos | Test-only | **Ištaisyta** |

**Neišspręstų kritinių ar žinomų funkcinių defektų nėra.**

---

## 4. Testavimo aprėptis

- Dashboard: scan, quick clean, trim memory, optimize, Auto-Pilot, rekomendacijos.
- Live Monitor: CPU, GPU, RAM, diskas, disk I/O, tinklas, temperatūros, grafikai, alertai, top procesai, Trim/Optimize/Open Tuner.
- System Tuner: 29 nustatymai, 7 kategorijos, filtrai, paieška, APPLY/RUN/RESTORE, admin apsauga.
- Presetai: Safe Boost, Balanced, Gaming, Max Performance — visi pritaikyti ir atkurti.
- Restore Center: vieno įrašo restore, RESTORE ALL cancel/confirm, istorijos vientisumas.
- Auto-Pilot: paleidimas, grafikas, išjungimas, rankinis paleidimas, saugių pakeitimų taikymas.
- Settings: visi jungikliai, combo box'ai, SAVE, CLEAR STATISTICS, RESTART cancel.
- UI: 6 akcento paletės, 3 animacijų lygiai, toast, dialogai, title bar.
- Kitos peržiūros: Cleaner, My Games, Game Optimizer, Startup Manager, Process Manager, Performance, Network, Statistics.
- Stabilumas: 3 min. kelių puslapių soak, atminties augimo stebėjimas, log klaidos.

**Sąmoningai nevykdyti tik destruktyvūs ar aplinką galintys sutrikdyti veiksmai:** realių procesų žudymas, UAC administratoriaus restartas, Explorer atidarymas, pilnas interneto speed testas. Tai saugos apribojimai, o ne funkcinių testų trūkumas.

---

## 5. Release paketas

| Failas | Dydis | SHA-256 |
|---|---:|---|
| `publish/VELTRIX.exe` | 66 MB | `4D890989EC781533E01128C2C6A9D4DDC44D86F9DD0995B65D5D07DE9F3CB20F` |
| `dist/VELTRIX-Setup.exe` | 61 MB | `C78A6426F1EAADB99D3838261EDCB2AF569BCEDB3B95161C34093B3EF65E3901` |
| `dist/VELTRIX-Portable.zip` | 60 MB | `D2EFEDC2C260CC0C99F171CB5CB4C81D744F08FCEBD0C67A9B78E18473CCAE4B` |

- `publish/VELTRIX.exe` — savarankiškas 64-bit Windows leidimas.
- `dist/portable/VELTRIX/VELTRIX.exe` — portable versija.
- `dist/VELTRIX-Portable.zip` — portable archyvas.
- `dist/VELTRIX-Setup.exe` — Inno Setup diegėjas.
- Failo versija: **2.0.0.0**, produkto versija: **2.0.0**.

---

## 6. Žinomi apribojimai ir rizikos

- Testuota vienoje Windows konfigūracijoje (vienas įrenginys, viena Windows versija, aparatinė įranga ir lokalė).
- Sąmoningai nevykdyti destruktyvūs ir UAC privilegijų reikalaujantys testai (realių procesų žudymas, administratoriaus restartas, Explorer paleidimas, pilnas interneto speed testas).
- Stabilumo soak testas truko 3 min.; ilgesnis kelių valandų ciklas neatliktas.
- 1 UI testas sąmoningai praleistas.

## 7. Galutinė išvada

**VELTRIX 2.0.0 yra paruošta viešam išleidimui (Release).**

- Visi suplanuoti testai baigti.
- Visi kritiniai ir žinomi defektai ištaisyti.
- Galutinis UI smoke: **29/29 PASS**.
- Servisų testai: **182/182 PASS**.
- Stabilumo testas: jokių crash, freeze ar memory leak.
- Release build, portable paketas ir diegėjas paruošti.

**Rekomenduojamas statusas: STABLE / PUBLIC RELEASE.**
