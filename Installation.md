# Installation – FHW_CarSim

Diese Seite richtet Ihre Umgebung von „0 auf lauffähig“ ein. Sie ist für Einsteiger*innen gedacht – ohne Vorwissen.

---

## Systemvoraussetzungen

- **Betriebssystem:** Windows 10/11, macOS oder Linux (primär unter Windows getestet)
- **Python:** 3.12 oder 3.13 (64-bit)
- **Visual Studio Community**
- **Visual Studio Code (VS Code)**
- **GitHub Desktop:** aktuelle Version

---

## Schritt 1 – Software installieren

### 1.1 Python 3.12/3.13 (64-bit)

1. Laden Sie unter https://www.python.org/downloads/ **Python** herunter und starten Sie den Installer.  
   *(Optionales Erklärvideo: https://www.youtube.com/watch?v=ddGTXBhaGWA)*
2. **Wichtig (Windows):** Haken bei **„Add Python to PATH“** setzen.
3. Nach der Installation prüfen:
   ```powershell
   python --version
   ```

---

### 1.2 Visual Studio Community (IDE) – Installation

👉 **Download:** https://visualstudio.microsoft.com/de/vs/community/

#### A) Workloads (Reiter **Workloads**)

**Anhaken:**
- ✅ **Desktopentwicklung mit C++**
- ✅ **Spieleentwicklung mit C++**

#### B) Einzelne Komponenten (Reiter **Einzelne Komponenten**)

**Ankreuzen (falls nicht schon durch die Workloads gesetzt):**
- ✅ **MSVC v14x – VS 2022 C++ x64/x86-Buildtools**  
  *Pfad:* **Einzelne Komponenten** → Kategorie **Compiler, Buildtools und Laufzeiten** (Suchfeld: „MSVC“)
- ✅ **Windows 11 SDK** *oder* **Windows 10 SDK**  
  *Pfad:* **Einzelne Komponenten** → Kategorie **SDKs, Bibliotheken und Frameworks** (Suchfeld: „Windows SDK“)
- ✅ **C++ CMake tools for Windows**  
  *Pfad:* **Einzelne Komponenten** → **Compiler, Buildtools und Laufzeiten** (Suchfeld: „CMake“)
- ✅ **C++-CMake-Integration in Visual Studio** *(falls separat gelistet)*  
  *Pfad:* **Einzelne Komponenten** (Suchfeld: „CMake“)
- (optional) **C++-Clang-Compiler für Windows**  
  *Finden:* Im **Suchfeld** oben „Clang“ eingeben (liegt meist ebenfalls unter **Compiler, Buildtools und Laufzeiten**)

#### C) Installation starten

- **Installieren** klicken.

---

### 1.3 Visual Studio Code (Editor) – Installation

👉 **Download:** https://code.visualstudio.com/download

#### A) Installation
- Installer ausführen (Standardoptionen ok) und VS Code starten.

#### B) Notwendige Erweiterungen (Extensions)
1) **Strg + Shift + X** → Erweiterungen öffnen  
2) Installieren (Herausgeber jeweils **Microsoft**):
   - **Python** – macht VS Code Python-fähig (Run/Debug, Interpreterwahl, Tests)
   - **Pylance** – schnelle IntelliSense & Typprüfung (auf Pyright-Basis)
3) VS Code ggf. **neu laden** (Reload).

---

### 1.4 GitHub Desktop – Installation & erster Start

👉 **Download:** https://desktop.github.com/

#### A) Installation
- Installer ausführen und **GitHub Desktop** starten.
- Beim ersten Start: **Sign in to GitHub.com** → mit Ihrem GitHub-Account anmelden.

#### B) Grundeinstellungen (empfohlen)
- **Default editor:** **Visual Studio Code** auswählen  
  *(Menu: File → Options → Integrations → External editor = Visual Studio Code)*
- **Shell:** **PowerShell** (Windows) bzw. **Default shell** (macOS/Linux)  
  *(File → Options → Integrations → Shell)*

#### C) Repository klonen (für dieses Projekt)
1) **File → Clone repository…**  
2) Reiter **URL** wählen und **HTTPS-URL** einfügen (z. B.):  
   `https://github.com/FHW-Appel/CrazyCar-Simulation.git`  
3) **Local path** wählen (z. B. `C:\Users\<Sie>\Documents\GitHub\<Repo>`).  
4) **Clone** klicken.  
5) Optional: **Open in Visual Studio Code**.
