[README (1).md](https://github.com/user-attachments/files/35620463/README.1.md)
# Desk Display

**A little screen. A space that's yours.**
A pocket-size touch display for your desk (ESP32, 320 × 240) and **Desk Display Studio**, the Windows app that controls it: a clock, your GIF animations, one-touch shortcuts to apps and websites, and a now-playing music screen.

> 🇹🇭 สรุปภาษาไทยอยู่ท้ายหน้านี้ / Thai summary at the bottom.

<table>
  <tr>
    <td align="center"><img src="docs/screenshots/clock.jpg" width="380"><br><sub>Clock</sub></td>
    <td align="center"><img src="docs/screenshots/animations.jpg" width="380"><br><sub>Animations</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/screenshots/shortcuts.jpg" width="380"><br><sub>Shortcuts</sub></td>
    <td align="center"><img src="docs/screenshots/music.jpg" width="380"><br><sub>Music</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/screenshots/studio-my-display.png" width="860" alt="Desk Display Studio - My Display"><br>
  <sub>Desk Display Studio (Windows): live preview of the display, brightness, and switches for every page</sub>
</p>

---

## What it does

**On the display**

- 🕒 **Clock** – big time and date from the internet, 12/24-hour, time zone you choose, optional seconds bar
- 🌦️ **Weather on the clock** – temperature and chance of rain under the time (pick your city in Settings; fetched by the PC app from the free Open-Meteo service)
- 🎞️ **Animations** – play your own GIFs, swipe up/down to change picture
- ⌨️ **Shortcuts** – touch a button to open an app, a website or a Steam game on your PC (icon + name, up to 12 buttons)
- 🎵 **Music** – cover art, title, artist and progress of what is playing on your PC
- Swipe left/right between pages. Turn any page **on or off**, and **change the order** you swipe through them
- **Dim at night** – automatically lower the backlight between times you choose
- Brightness is remembered, even after a restart

**In Desk Display Studio (Windows)**

- **My Display** – live preview of the screen, brightness, storage, page switches and order
- **Animations** – add GIFs, they are converted for the board; one-click *Optimize* for smooth playback
- **Shortcuts** – edit buttons; icons can come from an `.exe`, from a website, from a Steam game or from your own image
- **Music & PC Link** – connects the display to your PC
- **Performance** – memory, CPU and GIF frame rate of the board
- **Updates** – updates the app and the display firmware from GitHub Releases (checksums are verified)
- Lives in the system tray, can start with Windows

---

## Get started

### What you need

- A **Desk Display board**: ESP32 "CYD"-style module with a 320 × 240 TFT and XPT2046 touch
- A **Windows 10/11** PC on the **same Wi-Fi network** as the display
- A good USB cable and a **5 V / 2 A** power source (see *Troubleshooting*)

### 1. Install the app

1. Open the [**latest release**](../../releases/latest).
2. Download **`DeskDisplayStudio-Setup-<version>.exe`** and run it.
   Windows may show *"Windows protected your PC"* because the installer is not code-signed: click **More info → Run anyway**.

### 2. Put the firmware on the display

1. Download **`firmware.bin`** from the same release.
2. Open Desk Display Studio → **Updates → Install from file...** → choose `firmware.bin`.
   (First time on a brand-new board? Flash it once over USB with PlatformIO, see *Build from source*.)
3. Check the bottom-left corner of the app: it shows both versions, e.g. `Studio v1.2.6` and `Display v3.3.6`.

### 3. Connect

Open **Settings**, type the display's address (for example `deskdisplay.local` or its IP), press **Connect**. The status in the top-right turns to *Device connected*.

From then on the app tells you when a new version is available (**Updates**).

---

## Using it

| Page | Do this |
|---|---|
| **My Display** | Click a mode card to preview it. Use the switch on a card to show/hide that page on the display, and the arrows to change the swipe order. |
| **Animations** | *Add GIF*, pick one, *Play on device*. Use *Optimize* if it stutters. |
| **Shortcuts** | Add a button, set **Target** (a program path, `https://...` or `steam://rungameid/...`), press **Auto icon**, then **Save to device**. |
| **Settings** | Time zone, 24-hour clock, start page, show date / seconds bar, dim at night. |

---

## Troubleshooting

- **The screen dims or flickers, or the board seems to restart** – almost always weak USB power. Use a short, thick cable and a phone charger (5 V / 2 A) or a USB port on the back of the PC. Thin or long cables drop the voltage when Wi-Fi transmits.
- **Some Settings are greyed out** – the display firmware is older than the app. Update it from **Updates** (look at the `Display v…` line, bottom-left).
- **No weather under the clock** – the PC app fetches it, so Desk Display Studio must be running (tray icon) and the PC online. Check that you picked a city in **Settings → Weather location**, and that the display firmware is v3.3.7 or newer.
- **No time on the clock ("Waiting for time...")** – the display needs Wi-Fi and internet once to get the time.
- **An update says the file is damaged (checksum)** – the files in the release do not match `latest.json`. Re-create the release with `make_release.bat` and upload all three files again.

---

## Build from source

Needs: **Python 3.11+**, **Inno Setup 6** (installer), **PlatformIO** (firmware).

```text
ddstudio/        the Windows app (Python + PySide6)
firmware/        the display firmware (PlatformIO, Arduino framework)
installer/       Inno Setup script
tools/           release helpers
build.bat        builds the app and its installer  -> dist\
make_release.bat builds app + firmware and creates the release files -> release\
run_dev.bat      run the app from source
```

Run the app from source: `run_dev.bat`
Flash the firmware over USB: open `firmware/` in VS Code with PlatformIO and press **Upload**.

### Publishing a release

1. Change `APP_VERSION` in `ddstudio/version.py` and `FW_VERSION` in `firmware/src/main.cpp`.
2. Run `make_release.bat`. It builds both, checks the firmware really contains that version, and writes `release\` with:
   `DeskDisplayStudio-Setup-<version>.exe`, `firmware.bin`, `latest.json` (with SHA-256 checksums).
3. Upload **all three files to the same GitHub Release** (or answer `y` if the script offers to do it with the GitHub CLI).
   Do not rebuild afterwards – the checksums would no longer match.

The app reads `https://github.com/WexZ-eZ/deskdisplay/releases/latest/download/latest.json`.

---

## ภาษาไทย (สรุป)

**Desk Display** คือจอเล็กๆ บนโต๊ะ (ESP32 ขนาด 320 × 240 แบบสัมผัส) พร้อมโปรแกรม **Desk Display Studio** บน Windows สำหรับควบคุม

- หน้าจอมี 4 หน้า: **นาฬิกา**, **GIF**, **ปุ่มลัด** (เปิดโปรแกรม/เว็บ/เกม Steam บนคอม), **เพลง** – ปัดซ้ายขวาเปลี่ยนหน้า เปิด/ปิดแต่ละหน้าและสลับลำดับได้
- หรี่จอกลางคืนอัตโนมัติ, จำค่าความสว่าง, เลือกเขตเวลา, นาฬิกา 12/24 ชั่วโมง
- โปรแกรมอัปเดตตัวเองและอัปเดตเฟิร์มแวร์ของจอผ่าน GitHub Releases

**เริ่มใช้งาน**
1. ไปที่หน้า [Releases](../../releases/latest) โหลด `DeskDisplayStudio-Setup-<เวอร์ชัน>.exe` มาติดตั้ง (ถ้า Windows เตือน ให้กด *More info → Run anyway*)
2. โหลด `firmware.bin` แล้วเปิดแอป → **Updates → Install from file...** เลือกไฟล์นั้น
3. ไปที่ **Settings** ใส่ที่อยู่ของจอ กด **Connect**

**ปัญหาที่เจอบ่อย:** จอหรี่/วูบ/รีสตาร์ท ส่วนใหญ่เกิดจากไฟ USB ไม่พอ ให้ใช้สายสั้นและหนา กับอะแดปเตอร์ 5V 2A

---

## License

Add a `LICENSE` file to choose how others may use this project (for example MIT).
