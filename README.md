# Firefox Hardware-Videobeschleunigung (NVIDIA & Akku-Optimierung unter Fedora/Linux)

Diese Anleitung fasst das komplette Setup zusammen, um in Firefox unter Linux (speziell Fedora mit Hybrid-Grafik: Intel iGPU + NVIDIA GPU) die Hardware-Videobeschleunigung im Netzbetrieb über NVIDIA und im Akkubetrieb stromsparend über die Intel-iGPU zu nutzen.

---

## 1. Voraussetzungen & Treiber-Installation (Fedora)

Damit sowohl die NVIDIA-GPU (Netzbetrieb) als auch die Intel-iGPU (Akkubetrieb) Hardware-Videobeschleunigung per VA-API unterstützen, werden die RPM Fusion Repositories und beide VA-API-Treiber benötigt.

### RPM Fusion aktivieren (falls noch nicht vorhanden)
```bash
sudo dnf install https://mirrors.rpmfusion.org/free/fedora/rpmfusion-free-release-\((rpm -E \%fedora).noarch.rpm https://mirrors.rpmfusion.org/nonfree/fedora/rpmfusion-nonfree-release-\)(rpm -E %fedora).noarch.rpm
```

### VA-API-Treiber für NVIDIA und Intel installieren
```bash
sudo dnf install libva-nvidia-driver intel-media-driver
```

---

## 2. Automatisches Umschalten (Netzbetrieb = NVIDIA / Akku = Intel)

Wenn die NVIDIA-GPU dauerhaft für Firefox erzwungen wird, bleibt sie im Akkubetrieb aktiv (`active` statt `suspended`) und verbraucht unnötig Energie. Über ein Wrapper-Skript in `~/.local/bin/firefox` prüft das System beim Start von Firefox automatisch, ob ein Ladekabel angeschlossen ist.

### Wrapper-Skript direkt per Terminal anlegen
```bash
mkdir -p ~/.local/bin

cat << 'EOF' > ~/.local/bin/firefox
#!/bin/bash

if grep -q 1 /sys/class/power_supply/AC*/online 2>/dev/null; then
    export LIBVA_DRIVER_NAME=nvidia
    export NVD_BACKEND=direct
    export MOZ_DISABLE_RDD_SANDBOX=1
else
    export LIBVA_DRIVER_NAME=iHD
fi

exec /usr/bin/firefox "\$@"
EOF

chmod +x ~/.local/bin/firefox
```

> **Wichtiger Hinweis:** Der Status wird nur beim **Start** von Firefox geprüft. Wird das Ladekabel während einer laufenden Sitzung ein- oder ausgesteckt, muss Firefox einmal komplett beendet (`killall firefox`) und neu gestartet werden.

---

## 3. Firefox-Konfiguration (`about:config`)

Öffne in Firefox einen neuen Tab, rufe **`about:config`** auf und setze folgende Parameter (falls nicht vorhanden, als *Boolean* neu anlegen):

* `media.ffmpeg.vaapi.enabled` → **`true`**
* `media.hardware-video-decoding.force-enabled` → **`true`**
* `widget.dmabuf.force-enabled` → **`true`**
* `media.rdd.sandbox.enabled` → **`false`** *(erforderlich für `libva-nvidia-driver`)*
* `media.hardware-video-decoding-vulkan.enabled` → **`false`** *(wichtig, damit Vulkan im Akkubetrieb nicht die NVIDIA-GPU aufweckt)*

---

## 4. Funktion testen & überprüfen

1. **Firefox komplett neu starten:**
   ```bash
   killall firefox && firefox &
   ```
2. **In Firefox prüfen (`about:support`):**
   * Rufe `about:support` auf und scrolle zum Abschnitt **Medien** → **Support-Informationen zum Codec**.
   * Unter **Hardware-Dekodierung** müssen die Video-Codecs (**H264, VP9, VP8, AV1, HEVC**) grün als **„Unterstützt“** markiert sein. *(Audio-Codecs wie AAC, MP3, Opus bleiben rot – das ist normal.)*
3. **Im Terminal prüfen (Netzteil-Erkennung & GPU-Status):**
   * Pfad & Netzteil-Status prüfen (`1` = Netzteil, `0` = Akku):
     ```bash
     which firefox && grep . /sys/class/power_supply/AC*/online
     ```
   * **Im Akkubetrieb** prüfen, ob die NVIDIA-GPU trotz laufendem Video im Tiefschlaf bleibt:
     ```bash
     cat /sys/bus/pci/devices/0000:01:00.0/power/runtime_status
     ```
     *(Erwartet: **`suspended`**)*
   * **Im Netzbetrieb** Decoder-Auslastung während eines laufenden 4K/1080p-Videos prüfen:
     ```bash
     nvidia-smi dmon -s u
     ```
     *(Die Spalte `dec` zeigt bei aktiver Hardware-Dekodierung Werte > 0 % an.)*
