# Specifications

<img width="500" height="500" alt="MPI3501-001" src="https://github.com/user-attachments/assets/a8ec8ef6-8c4d-4710-a81a-838380be1a36" />

Touch screen TFT da 3,5", 480 x 320 Pixel

| SKU | MPI3501 |
| --- | --- |
| LCD Type | TFT |
| LCD Interface | SPI(Fmax:32MHz) |
| Touch Screen Type | Resistive |
| Touch Screen Controller | XPT2046 |
| Colors | 65536 |
| Driver IC | ILI9486 |
| Backlight | LED |
| Resolution | 320*480 (Pixel) |
| Luminance(TYP) | 360Cd/m2 |
| Backlight Current | 120ma |
| Power Dissipation | 0.13A*5V |
| Operating Temp. (℃) | -20~60 |
| Active Area | 48.96x73.44(mm) |
| Product Size | 85.42*55.60(mm) |
| Package Size | 118*72*34 (mm) |
| Rough Weight(Package containing) | 75 (g) |

User Manual: 
[MPI3501-3.5inch-RPi-Display-User-Manual-V1.0.pdf](https://github.com/user-attachments/files/34323474/MPI3501-3.5inch-RPi-Display-User-Manual-V1.0.pdf)

Screen Dimensions: 
[Dimensions 3.5inch-MPI3501.pdf](https://github.com/user-attachments/files/34323482/Dimensions.3.5inch-MPI3501.pdf)

Pictures and documents obtained from the [LCD Wiki page](https://www.lcdwiki.com/3.5inch_RPi_Display).

---


# 🖥️ SPI Screen Setup (ILI9486 – Raspberry Pi OS)

This guide describes the exact steps used to configure a **3.5" SPI display (ILI9486)** with touchscreen support on a **Raspberry Pi Zero 2 W**, starting from a fresh Raspberry Pi OS installation.

Although the [LCD Wiki page](https://www.lcdwiki.com/3.5inch_RPi_Display) is detailed, unfortunately it didn't work for what I was working with. So I decided to document what worked for me specifically for this project. Moreover, although I developed the app using the Raspberry Pi Connect, it was not possible to both have a local and a remote display.

The setup uses:

- **DRM/KMS display driver (modern, stable)**
- **evdev for touch input**
- **no X11 / Wayland dependency**

---

## 1. Fresh OS Setup

Flash **Raspberry Pi OS (Lite or Desktop)** and enable:

- SSH
- Wi-Fi
- Custom hostname (optional)

Then connect via SSH:

```bash
ssh erencan@erencan-test.local
```

---

## 2. Update System

```bash
sudo apt update
sudo apt upgrade-y
```

---

## 3. Enable SPI Interface

```bash
sudo raspi-config
```

Navigate to:

- **Interface Options**
- **SPI → Enable**

Reboot:

```bash
sudo reboot
```

---

## 4. Verify SPI is Active

```bash
ls /dev/spidev*
```

Expected output:

```bash
/dev/spidev0.0
/dev/spidev0.1
```

---

## 5. Configure Display Overlay

Edit the boot configuration:

```bash
sudo nano /boot/firmware/config.txt
```

Add the following line:

```bash
dtoverlay=piscreen,drm,speed=18000000,rotate=180,invy
```

### Explanation

- `piscreen` → driver for ILI9486-based SPI display
- `drm` → enables modern DRM/KMS display pipeline
- `speed=18000000` → stable SPI clock
- `rotate=180` → correct screen orientation, for this project a portrait orientation is used
- `invy` → fixes vertical touch inversion, necessary for the portrait orientation

---

## 6. Reboot

```bash
sudo reboot
```

After reboot, the SPI display should show the system output (framebuffer / console / desktop if installed).

---

## 7. Verify Display is Working

Check framebuffer:

```bash
fbset
```

Expected:

```bash
mode "320x480"
    geometry 320 480 320 480 32
```

Check driver:

```bash
cat /sys/class/graphics/fb0/name
```

Expected:

```bash
ili9486drmfb
```

---

## 8. Verify Touchscreen Input

Install testing tool:

```bash
sudo apt install evtest-y
```

Run:

```bash
sudo evtest
```

Select the touchscreen device (e.g. `ADS7846 Touchscreen` or similar).

Touch the screen → you should see coordinate events.

---

## 9. Touch Calibration Notes

Touch calibration is handled at the **kernel/overlay level**, not via X11.

This setup uses:

```bash
invy
```

to correct axis direction.

Minor offset may still exist (e.g. needing to press slightly off-center), but this is acceptable for most applications.

---

## Final Working Configuration

`/boot/firmware/config.txt`:

```bash
dtparam=spi=on
dtoverlay=piscreen,drm,speed=18000000,rotate=180,invy
# For portrait
dtoverlay=piscreen,drm,speed=18000000,rotate=180,invy
```

---

## Key Takeaways

- Do **not** use legacy `fbtft` drivers
- Do **not** rely on X11 calibration tools (`xinput`)
- Use:
    - **DRM for display**
    - **evdev for touch**
- Validate touch with `evtest`, not GUI tools

---

## Known Limitations

- No system-wide fine calibration (only overlay-level adjustments)
- Minor touch offset may remain
- Framebuffer tools like `fbi` may not behave as expected under DRM