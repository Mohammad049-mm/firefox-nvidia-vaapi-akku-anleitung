# Firefox Hardware-Videobeschleunigung (NVIDIA & Akku-Optimierung unter Fedora/Linux)

Diese Anleitung fasst das komplette Setup zusammen, um in Firefox unter Linux (speziell Fedora mit Hybrid-Grafik: Intel iGPU + NVIDIA GPU) die Hardware-Videobeschleunigung im Netzbetrieb zu aktivieren und im Akkubetrieb automatisch Strom zu sparen.

---

## 1. Voraussetzungen & Treiber-Installation (Fedora)

Damit Firefox die NVIDIA-Grafikkarte (z. B. RTX 5050) für die Videodekodierung ansprechen kann, werden die RPM Fusion Repositories sowie der VA-API-Übersetzungstreiber benötigt.

### RPM Fusion aktivieren (falls noch nicht vorhanden)
```bash
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-$(rpm -E %fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-$(rpm -E %fedora).noarch.rpm
```

### NVIDIA VA-API-Treiber installieren
Unter aktuellen Fedora-Versionen heißt das Paket `libva-nvidia-driver`:
```bash
sudo dnf install libva-nvidia-driver
```

---

## 2. Automatisches Umschalten (Netzbetrieb = NVIDIA / Akku = Intel)

Wenn die NVIDIA-GPU dauerhaft für Firefox erzwungen wird, bleibt sie im Akkubetrieb aktiv (kein D3cold/P8-Tiefschlaf) und verbraucht unnötig Energie. Über ein Wrapper-Skript in `~/.local/bin/firefox` prüft das System beim Start von Firefox automatisch, ob ein Ladekabel angeschlossen ist.

### Wrapper-Skript anlegen
```bash
mkdir -p ~/.local/bin
nano ~/.local/bin/firefox
```

Folgenden Inhalt einfügen:
```bash
#!/bin/bash

# Prüft, ob ein Netzteil angeschlossen ist (1 = Netzteil, 0 = Akku)
if grep -q 1 /sys/class/power_supply/AC*/online 2>/dev/null; then
    export LIBVA_DRIVER_NAME=nvidia
    export NVD_BACKEND=direct
    export MOZ_DISABLE_RDD_SANDBOX=1
    export __EGL_VENDOR_LIBRARY_FILENAMES=/usr/share/glvnd/egl_vendor.d/10_nvidia.json
fi

exec /usr/bin/firefox "$@"
```

### Ausführbar machen
```bash
chmod +x ~/.local/bin/firefox
```

> **Wichtiger Hinweis:** Der Status wird nur beim **Start** von Firefox geprüft. Wird das Ladekabel während einer laufenden Sitzung ein- oder ausgesteckt, muss Firefox einmal komplett beendet (`killall firefox`) und neu gestartet werden.

---

## 3. Firefox-Konfiguration (`about:config`)

Öffne in Firefox einen neuen Tab, rufe **`about:config`** auf und setze folgende Parameter (falls nicht vorhanden, als *Boolean* neu anlegen):

### Basis- & VA-API-Einstellungen
* `media.ffmpeg.vaapi.enabled` = **`true`**
* `media.hardware-video-decoding.force-enabled` = **`true`** *(umgeht Treiber-Sperrlisten)*
* `gfx.webrender.all` = **`true`**
* `widget.dmabuf.force-enabled` = **`true`**

### Natives Vulkan Video & Sandbox (für neuere NVIDIA-GPUs / Firefox 153+)
* `media.hardware-video-decoding-vulkan.enabled` = **`true`**
* `media.hardware-video-decoding-vulkan.direct-export.enabled` = **`true`**
* `media.rdd.sandbox.enabled` = **`false`** *(Wichtig: Nur setzen, falls Hardware-Dekodierung trotz aktivem Treiber blockiert bleibt. Auf `true` lassen, solange alles funktioniert, um die Medien-Sandbox nicht zu deaktivieren.)*

---

## 4. Funktion testen & überprüfen

1. **Firefox komplett neu starten:**
   ```bash
   killall firefox && firefox &
   ```
2. **In Firefox prüfen (`about:support`):**
   * Rufe `about:support` auf und scrolle zum Abschnitt **Medien** -> **Support-Informationen zum Codec**.
   * Unter **Hardware-Dekodierung** müssen die Video-Codecs (**H264, VP9, VP8, AV1, HEVC**) grün als **„Unterstützt“** markiert sein. *(Audio-Codecs wie AAC, MP3, Opus bleiben rot – das ist normal.)*
3. **Im Terminal prüfen (Netzteil-Erkennung & GPU-Last):**
   * Pfad & Netzteil-Status prüfen (`1` = Netzteil, `0` = Akku):
     ```bash
     which firefox && grep . /sys/class/power_supply/AC*/online
     ```
   * Decoder-Auslastung während eines laufenden 4K/1080p-Videos prüfen:
     ```bash
     nvidia-smi dmon -s u
     ```
     *(Die Spalte `dec` zeigt bei aktiver Hardware-Dekodierung Werte > 0 % an. Im Akkubetrieb bleibt die GPU im `P8`-Stromsparmodus.)*
