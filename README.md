# 📱 Intercept IMSI-catcher

## 🎯 Descriere

Aplicație Android modernă pentru detectarea și monitorizarea **IMSI-catcher**-elor (stații de bază false) și interceptări de comunicații mobile. Aplicația funcționează în fundal 24/7, analizând continuu semnalele celulare și detectând **transmiterea IMSI în clar** - indicatorul principal al unui atac IMSI-catcher.

---

## 🚀 Funcționalități Cheie

### 🎯 **Dashboard Simplificat**
Interfață intuitivă cu un singur buton pentru control complet:
- **▶ Pornește Monitorizarea** - Activează toate serviciile de detectare
- **⏹ Oprește Monitorizarea** - Dezactivează monitorizarea
- **Status în timp real**:
  - ✅ Ultimele 5 minute
  - ✅ Ultima oră
- **Indicator vizual**:
  - 🟢 Verde: "Nu s-a transmis IMSI în clar"
  - 🔴 Roșu: "IMSI transmis în clar - RISC RIDICAT!"

### 🔔 **Notificări Inteligente**
- Alertă instantanee la detectarea transmiterii IMSI în clar
- Click pe notificare → deschide automat "Activități Suspecte"
- Back button funcțional → revine la Dashboard (nu închide app)
- Notificări persistente cu prioritate înaltă

### 📊 **Monitorizare Activități Suspecte**
- Listă filtrată automat - afișează doar evenimente cu suspiciune
- Acces rapid din Dashboard sau din notificări
- Export CSV, vizualizare hartă, detalii complete

### 🗺️ **Hartă Interactivă**
- Clustering geografic automat (<20 metri)
- Sistem de culori: 🟢 Normal | 🟠 Mixt | 🔴 Suspect
- Traiectorie detaliată pentru fiecare celulă

---

## 🏗️ Arhitectură

### **Servicii de Fundal**
```
CellMonitorService (Foreground)
├── Detectare GET_IMSI (transmitere IMSI în clar)
├── Monitorizare celule (PCI, ARFCN, TAC, etc.)
├── GPS tracking (coordonate precise)
└── Notificări push (alerte instant)

RadioLogService (Foreground)
└── Captură pachete radio (tcpdump)
```

### **Detectare Amenințări**
Aplicația se concentrează pe **GET_IMSI** - singurul indicator cert al unui IMSI-catcher:
- Parsare mesaje NAS din capturi radio
- Detectare transmitere IMSI neprotejat
- Salvare instantanee în istoric
- Notificare push imediată

---

## 📱 Utilizare

### **Pornire Rapidă**
1. Deschide aplicația → **Dashboard**
2. Apasă "**Pornește Monitorizarea**"
3. Status card devine vizibil cu actualizări la 10 secunde
4. Primești notificare la detectarea amenințărilor

### **Navigare**
```
Dashboard (Ecran principal)
├── Pornește/Oprește Monitorizarea
├── Activități Suspecte → HistoryActivity (filtrat)
└── Informații Avansate → AdvancedActivity
    ├── Celula curentă
    ├── Diag Tools
    ├── Monitor TAU/Attach
    ├── Mesaje NAS
    ├── Istoric celule (complet)
    ├── Hartă evenimente
    ├── Acronime
    └── Decoder EPS Identity
```

### **La Detectare Amenințare**
1. Primești notificare: "⚠️ GET_IMSI Detectat!"
2. Click pe notificare → vezi detalii în "Activități Suspecte"
3. Back → revii la Dashboard
4. Verifici status: "🚨 IMSI transmis în clar - RISC RIDICAT!"

---

## 🔧 Dezvoltare

### **Requirements**
- Android Studio (recommended)
- Real Android device (API 28+)
- Developer Mode + USB Debugging enabled

### **Build & Run**
```bash
# Open in Android Studio
File → Open → Select project folder

# Sync Gradle
Click "Sync Now" when prompted

# Build and install
./gradlew assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk

# SAU din Android Studio
Run → Run 'app'
```

### **Permissions**
Runtime permissions required:
- ✅ `ACCESS_FINE_LOCATION` - GPS coordinates
- ✅ `READ_PHONE_STATE` - Cell information
- ✅ `POST_NOTIFICATIONS` - Push alerts (Android 13+)

---

## 🧪 Testing

### **Unit Tests**
```pwsh
./gradlew testDebugUnitTest --no-daemon --console=plain
```

### **Attack Simulator**
```pwsh
cd scripts

# Run all 4 scenarios
.\test_all_scenarios.ps1

# Individual scenarios
.\simulate_attack.ps1 -scenario RogueBTS
.\simulate_attack.ps1 -scenario MobileCell
.\simulate_attack.ps1 -scenario PCIConflict
.\simulate_attack.ps1 -scenario WeakEncryption
```

### **Logs Monitoring**
```pwsh
# Live logcat
adb logcat -s Dashboard:D CellMonitor:D

# Export history
adb pull /sdcard/Android/data/ro.intercept.imsi/files/logs/cell_history.txt
```

---

## 📚 Module Integration

### **CellProbe Module**
External module for anomaly detection:
- Use `scripts/import_and_rename_module.ps1` to integrate
- Ensure `cellprobe` is `com.android.library`
- Add `implementation project(':cellprobe')` in `app/build.gradle`

---

## 🎭 Test Scenarios

Detailed test scenarios available in `scripts/README_SIMULATOR.md`:
1. **Rogue BTS** - Fake base station (PCI 999, score 85/100)
2. **Mobile Cell** - Cell on vehicle (>1km movement, score 70/100)
3. **PCI Conflict** - Invalid PCI 0x0 (fake equipment, score 95/100)
4. **Weak Encryption** - No/weak encryption (downgrade attack, score 60/100)

---

## 📖 Documentation

- **PREZENTARE.md** - Comprehensive technical documentation (Romanian)
- **scripts/README_SIMULATOR.md** - Attack simulator guide
- Full API reference in source code comments

---

## 🛡️ Security & Privacy

- ✅ **Local data only** - No cloud transmission
- ✅ **No telemetry** - Zero user tracking
- ✅ **Open source** - Fully transparent code
- ✅ **Minimal permissions** - Only what's needed

⚠️ **Legal Notice**: This app is for **educational and research purposes only**. Using real IMSI-catchers or intercepting traffic is **illegal** in most countries. This is a **passive detector** that does not intercept communications.

---

## 👨‍💻 Credits

Academic project for **"Network Traffic Engineering"** course  
Master's Degree, Year 2  
📅 November 2025

---

**🎯 Production-ready IMSI-Catcher Detection App!** 🚀

