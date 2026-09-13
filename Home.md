# Infinite Color Maker Documentation & Wiki 📖

Welcome to the official wiki! Here is how to run this application and navigate its features.

---

## ⚡ How to Run

No terminal setup required! Simply **double-click** the `color maker.py` file directly from your file explorer to launch the application instantly.

*(Note: If you want to use the optional Image Extraction tab, having the `Pillow` library installed helps, but it isn't required to double-click and run the main app.)*

---

## 🧪 Generator Modes Explained

### 1. Infinite True RGB
Standard 24-bit sRGB space. Safe, reliable, and won't melt your eyes.

### 2. Wide Gamut (P3 / Rec.2020)
Generates floating-point RGB coordinates outside the standard $0.0 - 1.0$ clamping range (from $-0.65$ to $1.85$). It clamps down to display on your screen, but the math under the hood knows it’s special.

### 3. HDR Luminous
Applies a peak intensity multiplier up to $12.0\times$ to the RGB floating-point vectors to simulate self-luminous high dynamic range values.

### 4. Theoretical / Impossible Spectrum
Generates colors inspired by retinal fatigue and opponent-process decay (like *Chimerical Retinal* or *Stygian Pitch*—colors darker than physical black that somehow still have a hue).

---

## 🖌️ Studio & Canvas Controls

* **Canvas Brush Size:** Adjust the scale from 1 to 40 pixels.
* **Export Swatch:** Saves your currently generated color, RGB floats, and gamut info as either a `.json` file or a `.css` custom variable file.
* **Symmetry Modes:** Toggle through Horizontal, Vertical, and Quad symmetry in the Advanced tab to turn your brushstrokes into mandalas.

---

## 👁️ Vision Simulator Tab

Tests how your active color selection appears across different human visual profiles:
* **Trichromatic:** Standard visual spectrum.
* **Protanopia:** Red-cone deficiency response matrix.
* **Deuteranopia:** Green-cone deficiency response matrix.

---

## 🛠️ Frequently Asked Questions (FAQ) (these arent actual real questions asked)

**Q: How do I open the app?**
**A:** Just double-click `color maker.py`. 

**Q: Why does the app say my color is "Stygian Pitch"?**
**A:** Because standard black was too boring, so the theoretical color algorithm picked a hue that exists purely as an optical illusion.