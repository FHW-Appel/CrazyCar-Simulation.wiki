# Schnellstart – FHW_CarSim

So bringst du die **CrazyCar-Simulation** in wenigen Minuten zum Laufen – inkl. Einbau deiner Linearisierung.

---

## 1) Repository klonen (GitHub Desktop)

1. **GitHub Desktop** öffnen → **File → Clone repository…**
2. Tab **URL** → Repo-URL einfügen:  
   `https://github.com/FHW-Appel/CrazyCar-Simulation.git`
3. **Local path** wählen → **Clone**.
4. Danach in GitHub Desktop: **Open in Visual Studio Code**.

> Vorteil: VS Code öffnet direkt im richtigen Projektordner.

---

## 2) Projekt in VS Code vorbereiten

1. Unten rechts in der **Statusleiste** den **Python-Interpreter** wählen  
   (z. B. `Python 3.13 ('.venv': venv)`). Falls keine venv existiert:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. **Terminal** öffnen: **Terminal → New Terminal** (im Projekt-Root).
3. Abhängigkeiten installieren:
   ```powershell
   pip install -r requirements.txt
   ```

---

## 3) Native C-Modul bauen (DLL)

Baue das native Modul einmal vor dem Start:

build_native.py


Erwartete Ausgabe am Ende:
```
Built: ...build\_cffi\crazycar\carsim_native.cp313-win_amd64.pyd
```

> Wenn später „No module named `crazycar.carsim_native`“ erscheint: diesen Schritt erneut ausführen.

---

## 4) Simulation starten

```powershell
python .\src\crazycar\main.py
```

- Ein Fenster (pygame) öffnet sich.
- In der Konsole **keine** Warnung wie „Kein natives Modul verfügbar…“ → die C-DLL wird genutzt.

---

## 5) Eigene Linearisierung einbauen (und optional Fahrlogik)

Du änderst **genau eine Datei**:

```
src/c/myFunktions.c
```

### (A) Pflicht: `linearisierungAD` anpassen

Hier fügst du **deine Sensor-Kalibrierung** (z. B. Hyperbel/Polynom) und die **Winkelkorrektur** ein.  
Die alten Funktionen `linearisierungVorne/Links/Rechts` rufen automatisch `linearisierungAD()`.

**Template (ersetzen/kalibrieren):**
```c
uint16_t linearisierungAD(uint16_t messwert, uint8_t cosAlpha){
    // 1) Messbereich einklemmen (deine Grenzwerte einsetzen)
    if (messwert < 163) messwert = 163;
    if (messwert > 770) messwert = 770;

    // 2) Deine Kalibrierfunktion (Beispiel: Hyperbel A/(x+B))
    uint32_t cm = 23962u / (uint32_t)(messwert + 20u);

    // 3) Winkelkorrektur: cosAlpha = cos(theta)*100 (0°=100, 45°≈70)
    if (cosAlpha == 0) cosAlpha = 1;
    cm = (cm * 100u) / (uint32_t)cosAlpha;

    return (uint16_t)cm;
}
```

> **Nur hier** anpassen. Nichts anderes.

### (B) Optional: `fahren1` – deine Fahrlogik

Verfügbare Daten/Kommandos:
- Abstände in cm: `abstandvorne`, `abstandlinks`, `abstandrechts`
- Stellgrößen: `void fahr(int prozent /*-100..+100*/);`, `void servo(int lenk /*-10..+10*/);`
- Aktuelle Leistung: `int8_t getFahr(void);`

**Mini-Beispiel:**
```c
void fahren1(void){
    if (abstandvorne < 50) {
        fahr(-20);  // rückwärts
        servo(0);   // gerade
    } else {
        fahr(25);   // vorwärts
        servo(0);
    }
}
```

> Hinweis zu Faktoren (z. B. 1.09 / 0.99): **nicht** in `uint16_t` speichern (würde zu 1/0).  
> Entweder in `float` rechnen **oder** als Festkomma (z. B. `109/100`, `99/100`).

---

## 6) Rebuild & Test

Nach Änderungen an `myFunktions.c`:

```powershell
python .uild_native.py
python .\src\crazycar\main.py
```

---

## 7) Do’s & Don’ts (Simulation)

- ✅ **Nur `src/c/myFunktions.c`** bearbeiten (Linearisierung + optional Fahrlogik).

---

## 8) Troubleshooting (Kurz)

- **DLL nicht gefunden**  
  → `python build_native.py` ausführen (baut nach `build\_cffi\crazycar\…`).  
- **`abstandvorne` undeclared**  
  → Nutze die bereitgestellte `myFunktions.c` (enthält die nötigen `extern`-Deklarationen).  
- **`cc-lib.h not found`**  
  → Header muss in `src/c/` liegen und genau so heißen (`cc-lib.h`).  
- **Caches löschen** (optional)  
  ```powershell
  Get-ChildItem -Recurse -Directory -Filter "__pycache__" | Remove-Item -Recurse -Force
  Remove-Item -Recurse -Force .uild\_cffi\*
  ```
