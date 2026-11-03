# Specifications
| Category | Parameter | Specification |
|---|---|---|
| Print | Printing Method | Thermal Line |
| | Printing Speed | Max: 90 mm/s |
| | Resolution | 203 dpi (8 dots/mm) |
| | Effective Printing Width | 48 mm |
| Character | Character Set | ASCII Code, GBK, BIG5... |
| | Print Font | ANK: (9×17, 12×24); Chinese: (24×24) |
| Paper Spec. | Paper Type | Thermal Paper |
|  | Paper Width | 57.5 ± 0.5 mm |
|  | Paper Roll Diameter | Max: 30 mm |
|  | Paper Thickness | 60–85 μm |
| Reliability | MCBF | 5 million lines |
| Heating Head | Temperature Detection | Thermistor |
| No Paper Detection | — | Photoelectric Detection |
| Interfaces | — | Serial/RS232/TTL/USB |
| Abrasion Resistance | — | >100 km or 1 million pulses |
| Power (Adapter) | — | DC 5–9V ≥2A; DC 12V ≥2A |
| Physical | Outline Dimensions (W×L×H) | 82×58×45 mm |
| | Installation Port Size | 77×53 mm |
| | Color | Black/Beige |
| Environment | Operating Temperature | 0°C–50°C |
| | Operating Humidity | 20%–85% RH |
| | Storage Temperature | −20°C–60°C |
| | Storage Humidity | 5%–90% |

# Raspberry Pi Zero 2 W + QR204-N32-2012 Thermal Printer

A step-by-step guide to connecting and using the QR204-N32-2012 thermal printer with a Raspberry Pi Zero 2 W over UART, using Python and the `python-escpos` library.

This guide documents the configuration that was successfully tested for the Queer Coded Fortune Teller project.

## 1. Hardware and requirements

### Hardware

- Raspberry Pi Zero 2 W
- QR204-N32-2012 thermal printer
- Printer power supply (suitable for the printer's voltage and current requirements)
- UART connection between the Raspberry Pi and printer
- Jumper wires
- MicroSD card with Raspberry Pi OS

### Software

- Raspberry Pi OS
- Python 3
- `python-escpos`
- `pyserial`
- Pillow

## 2. Connect the printer to the Raspberry Pi

The printer communicates through a TTL serial interface.

For one-way printing, the essential connections are:

| Printer signal | Raspberry Pi GPIO | Description |
|---|---|---|
| RX | GPIO14 (Pin 8) | Receives data from Pi TX |
| TX | GPIO15 (Pin 10) | Sends data to Pi RX |
| GND | GND (e.g. Pin 6) | Common ground |

The TX and RX connections must be crossed:

- Raspberry Pi TX → Printer RX
- Raspberry Pi RX → Printer TX
- Raspberry Pi GND → Printer GND

The printer must have its own suitable power supply. **Do not power the thermal printer directly from the Raspberry Pi GPIO pins.**

> **Electrical warning:** Raspberry Pi GPIO UART uses 3.3 V logic. Verify that your printer's serial interface is TTL-compatible and that its signal voltage is safe for the Raspberry Pi before connecting it. Do not connect an RS-232 interface directly to GPIO pins.

The DTR signal was not required for the tested one-way printing setup.

## 3. Enable the Raspberry Pi UART

First, open the Raspberry Pi configuration utility:

```bash
sudo raspi-config
```

Navigate to:

`Interface Options → Serial Port`

Configure the following:

- Login shell over serial: **No**
- Serial port hardware enabled: **Yes**

Reboot if prompted.

```bash
sudo reboot
```

## 4. Configure the UART and disable Bluetooth

In the tested configuration, disabling the Bluetooth UART service allowed the printer to use the primary hardware UART.

Open the boot configuration file:

```bash
sudo nano /boot/firmware/config.txt
```

Add the following lines:

```ini
enable_uart=1
dtoverlay=disable-bt
```

Save and exit.

Next, disable the Bluetooth UART service:

```bash
sudo systemctl disable --now hciuart.service
```

Reboot:

```bash
sudo reboot
```

> **Important:** Disabling Bluetooth is a tested configuration choice for this setup, not a universal requirement for UART printing. It also means that Bluetooth functionality is unavailable in this configuration.

## 5. Verify the serial interface

After rebooting, check the available serial devices:

```bash
ls -l /dev/serial*
```

The tested configuration produced:

```text
/dev/serial0 -> ttyAMA0
```

Check the actual device:

```bash
readlink -f /dev/serial0
```

Expected output:

```text
/dev/ttyAMA0
```

Check the UART-related kernel messages:

```bash
dmesg | egrep "ttyAMA|ttyS|serial0|serial1"
```

Finally, verify the GPIO pin assignments:

```bash
pinctrl get 14
pinctrl get 15
```

The expected assignments are:

- GPIO14: TXD0
- GPIO15: RXD0

The important point is that `/dev/serial0` must resolve to the UART connected to the GPIO14/GPIO15 pins.

**Note:** `/dev/serial1` is not required for this project. The printer works through `/dev/serial0`.

## 6. Configure the serial connection

The printer's self-test confirmed a baud rate of 9600.

Configure the serial interface:

```bash
stty -F /dev/serial0 9600 raw -crtscts -ixon -ixoff clocal
```

The serial configuration is:

| Parameter | Value |
|---|---|
| Device | `/dev/serial0` |
| Baud rate | 9600 |
| Data bits | 8 |
| Parity | None |
| Stop bits | 1 |
| Flow control | Disabled |

This corresponds to **9600 8N1**.

## 7. Test raw serial printing

Before introducing Python libraries, test the connection directly from the terminal.

Run:

```bash
echo -ne "\x1b\x40TEST\n\n\n" > /dev/serial0
```

This sends:

- `ESC @` — printer initialization command
- `TEST` — text to print
- `LF` — line feed commands to advance the paper

If the connection is working, the printer should print `TEST` and feed the paper.

The printer's self-test can also be triggered using its FEED button. This is useful for checking that the printer itself is powered and operational independently of the Raspberry Pi.

## 8. Set up the Python environment

Recent Raspberry Pi OS versions protect the system Python environment. Installing packages globally with `pip` may result in a `externally-managed-environment` error.

The recommended approach is to use a virtual environment.

Install the required system packages:

```bash
sudo apt update
sudo apt install -y python3-full python3-venv
```

Create a virtual environment:

```bash
python3 -m venv ~/venvs/fortune-teller
```

Activate it:

```bash
source ~/venvs/fortune-teller/bin/activate
```

Install the Python libraries:

```bash
pip install python-escpos pyserial Pillow
```

The libraries serve different purposes:

| Library | Purpose |
|---|---|
| `python-escpos` | Sends ESC/POS printing commands |
| `pyserial` | Provides serial communication underneath the printer library |
| `Pillow` | Loads and processes images before printing |

Although `python-escpos` handles the printing commands, `pyserial` is needed for its serial transport.

## 9. Print an image using Python

Create a Python file:

```bash
nano print_image.py
```

Use the following code:

```python
from escpos.printer import Serial
from PIL import Image

# Serial settings
PORT = "/dev/serial0"
BAUD = 9600

p = Serial(
    devfile=PORT,
    baudrate=BAUD,
    bytesize=8,
    parity="N",
    stopbits=1,
    timeout=1,
    rtscts=False,
    dsrdtr=False,
    xonxoff=False,
)

# Load image
img = Image.open("the_fool.png").convert("L")

# Resize image to printer width
TARGET_W = 384
w, h = img.size

if w != TARGET_W:
    img = img.resize((TARGET_W, int(h * TARGET_W / w)))

# Print image
p.image(img)
p.text("\n\n\n")
p.close()
```

Make sure the image file `the_fool.png` is in the same directory as the Python script.

Run the script from the activated virtual environment:

```bash
python print_image.py
```

The image is converted to grayscale and resized to 384 pixels wide before being sent to the printer.

This was the tested configuration for printing the tarot card image in the Queer Coded Fortune Teller project.

## 10. Limitations and considerations

### 10.1 Printing speed

The printer was configured at 9600 baud.

At 9600 baud, the theoretical serial throughput is approximately 960 bytes per second, assuming 8N1 framing. Large images can therefore take several seconds to transfer.

This is a limitation of the configured serial speed, not necessarily the maximum speed supported by the printer.

### 10.2 Image resolution and width

The tested image width was 384 pixels.

This is a working target width for the project, not necessarily proof of the printer's absolute maximum printable resolution.

Experiment with image dimensions and scaling to find the best balance between image quality and printing time.

### 10.3 Monochrome printing

The printer produces monochrome output.

The following conversion is used:

```python
img = Image.open("the_fool.png").convert("L")
```

This converts the image to grayscale before printing.

However, grayscale conversion alone does not guarantee good thermal print quality. Images with subtle gradients, low contrast, or fine details may not reproduce well.

For better results, experiment with:

- Contrast adjustment
- Brightness adjustment
- Thresholding
- Dithering algorithms
- Image resizing

### 10.4 Bluetooth availability

The tested UART configuration disables Bluetooth through:

```ini
dtoverlay=disable-bt
```

and:

```bash
sudo systemctl disable --now hciuart.service
```

This resolved the UART configuration issue encountered during development.

However, Bluetooth functionality is consequently unavailable in this configuration. If Bluetooth is needed later, the UART allocation will need to be reconfigured.

### 10.5 One-way communication

The tested application sends printing commands to the printer.

Although the printer has a TX signal, the project does not currently implement bidirectional communication or printer-status monitoring.

This means the application does not reliably detect:

- Whether the printer is out of paper
- Whether the printer has overheated
- Whether a printing operation has completed
- Whether an error occurred during printing

Such functionality would require implementing and validating the printer's status communication protocol.

### 10.6 External power supply

The printer requires a separate power supply capable of handling its operating and peak current requirements.

Do not assume that the Raspberry Pi can supply sufficient current for the printer.

Ensure that the printer and Raspberry Pi share a common ground when using TTL serial communication.

### 10.7 Python virtual environment

The installed Python libraries are available inside the virtual environment.

Whenever you want to run the printing script manually, activate the environment first:

```bash
source ~/venvs/fortune-teller/bin/activate
```

Alternatively, invoke the virtual environment's Python executable directly:

```bash
/home/erencan/venvs/fortune-teller/bin/python /home/erencan/fortune_teller/print_image.py
```

## 11. Troubleshooting

| Problem | Possible cause | Suggested solution |
|---|---|---|
| `/dev/serial0` does not point to `ttyAMA0` | UART allocation or Bluetooth configuration | Check `config.txt`, disable `hciuart.service`, and reboot |
| Printer does not print anything | TX/RX wiring, baud rate, or serial configuration | Verify crossed TX/RX connections, shared GND, and 9600 baud |
| Printer self-test works but Raspberry Pi cannot print | Printer is functional, but serial communication is not configured correctly | Verify UART mapping and test raw serial output |
| `externally-managed-environment` error | Attempting to install packages into system Python | Create and activate a virtual environment |
| `No module named serial` | `pyserial` is missing from the active environment | Run `pip install pyserial` inside the virtual environment |
| `Serial object has no attribute initialize` | Installed library version does not expose that method | Remove the `.initialize()` call |
| Image is distorted or too dark | Image processing and thermal printing characteristics | Experiment with contrast, thresholding, dithering, and scaling |
| Printer does not feed enough paper | Insufficient line-feed commands | Increase the number of `\n` characters after printing |

## 12. Final tested configuration

| Component | Configuration |
|---|---|
| Raspberry Pi | Zero 2 W |
| Printer | QR204-N32-2012 |
| Printer controller | GZEP03 |
| Communication | TTL UART |
| UART device | `/dev/serial0` |
| Resolved device | `/dev/ttyAMA0` |
| GPIO TX | GPIO14 |
| GPIO RX | GPIO15 |
| Baud rate | 9600 |
| Serial format | 8N1 |
| Flow control | Disabled |
| Printing library | `python-escpos` |
| Serial dependency | `pyserial` |
| Image processing | Pillow |
| Tested image width | 384 pixels |

## Conclusion

The QR204-N32-2012 thermal printer was successfully integrated with the Raspberry Pi Zero 2 W using UART communication and the Python `python-escpos` library.

The final setup supports both text and image printing, making it suitable for the Queer Coded Fortune Teller project.

The most important troubleshooting step was getting the Raspberry Pi's hardware UART correctly mapped to GPIO14 and GPIO15. Once the serial interface was configured correctly, the printer worked through both raw terminal commands and Python.

This configuration is a tested implementation for this particular hardware setup. Different printer revisions, Raspberry Pi OS versions, and electrical interfaces may require additional configuration.