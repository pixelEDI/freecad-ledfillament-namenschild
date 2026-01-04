# LED-Filament Namensschild mit FreeCAD

Anleitung zum Erstellen eines individuellen 3D-gedruckten Namensschilds mit LED-Filament-Beleuchtung.

## 🛒 Materialliste

🔌 **LM2596S DC-DC Step-Down** → https://amzn.to/4sobqz3  
💡 **10x LED Filamente (2200K, DC3V, 130mm)** → https://amzn.to/4prjjkl

---

Welche Version gefällt dir am besten? 😊

## 📺 Video-Tutorial
<https://www.youtube.com/watch?v=ucAh4Ir42tA>

## 📋 Materialien
- 3D-Drucker
- LED-Filament
- Konverter/Vorwiderstand
- SVG-Datei mit deinem Schriftzug

---

## 🛠️ Anleitung

### 1. SVG-Datei importieren
1. SVG-Datei in FreeCAD importieren
2. Wechsel zur **Draft Workbench**
3. Im **Draft-Menü** (obere Menüleiste) die Objekte **hochstufen**
4. Jetzt sollten **Outlines/Wires** sichtbar sein

### 2. 2D-Offset erstellen
1. Wechsel zur **Part Workbench**
2. Im Menü **"2D Offset"** auswählen
3. Offset-Wert eingeben (z.B. **5 mm**) und bestätigen

### 3. Grundkörper aufpolstern
1. Wechsel zu **Part Design**
2. Outlines mit **Aufpolstern** in 3D-Form bringen

---

### 4. Aussparung erstellen
1. In **Part Design** bleiben
2. Alle Outlines mit **Strg** markieren
3. **Teilformbinder** auswählen
4. Mit **Vertiefung** die Aussparung erstellen

---

### 5. Zweiten Körper für LED-Bereich
1. **Neuen Körper** anlegen
2. Mit **Rechtsklick → Aktivieren** den Körper aktivieren
3. Innere Fläche auswählen und **Teilformbinder** anklicken
4. Das Innere wird als Form in den neuen Körper kopiert
5. Mit **Aufpolstern** die endgültige Form erstellen

---

### 6. Elektronik
1. LED-Filament einsetzen
2. Konverter/Vorwiderstand anlöten
3. Zusammenbau abschließen

---


