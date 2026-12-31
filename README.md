# Receipt Numberer

**Numbered receipt books without a numbering machine — designed for computer centres.**

[![Version](https://img.shields.io/badge/version-1.2.1-blue)](https://github.com/Qaphael/receipt-numberer-releases/releases/latest)
[![Licence](https://img.shields.io/badge/licence-proprietary-lightgrey)](#licence)
[![Platform](https://img.shields.io/badge/platform-Windows-lightgrey)](#system-requirements)

---

## Download

| Method | Command / Link | Notes |
|--------|----------------|-------|
| **Microsoft Store** | [`Receipt Numberer`](https://apps.microsoft.com/detail/9NTST7D3F3VR) | Clean install, no warnings, auto-updates |
| **Windows Package Manager (winget)** | `winget install Qaphael.ReceiptNumberer` | Trusted source, no warnings (after PR merge) |
| **GitHub Releases** | [Latest release](https://github.com/Qaphael/receipt-numberer-releases/releases/latest) | See verification below |

### GitHub release files

| File | What it is |
|---|---|
| `ReceiptNumberer-Setup-1.2.1.exe` | **Installer (recommended).** Installs per-user — no admin password — and can update itself. |
| `ReceiptNumberer-1.2.1-portable.zip` | Portable copy. Unzip anywhere and run `ReceiptNumberer.exe`. No installation needed. |

Install the **Setup** file, then launch **Receipt Numberer** from the Start Menu (or your desktop, if you ticked that option).

### Verify a GitHub download

> **Windows may show "Windows protected your PC".** Click **More info → Run anyway**. This is normal for new open-source apps without an EV certificate.

Every release publishes `SHA256SUMS.txt`. To verify a downloaded installer:

```cmd
certutil -hashfile ReceiptNumberer-Setup-1.2.1.exe SHA256
```

Compare the result with the line for that file in `SHA256SUMS.txt` on the [releases page](https://github.com/Qaphael/receipt-numberer-releases/releases).

---

## What it does

1. **Design** — make your receipt layout in any tool (Word, Excel, Canva…) and export it as a one-page PDF.
2. **Place** — open the PDF in Receipt Numberer and click where each serial number belongs.
3. **Print** — enter the start number and book size; the app stamps the numbers onto every sheet and prints them at exact size.
4. **Bind** — cut the sheets and bind them into perforated receipt books.

The numbers are stamped directly onto the PDF, so what you see on screen is exactly what prints. Everything works offline on your own computer.

---

## How numbering works

The **Numbering mode** toggle in the Template tab has four choices. All of them advance the counter by exactly the numbers a run uses.

### Book stack (default — for perforated books)

Numbers flow down each book, then across. Slots sharing a *book number* form one book (a body and its tear-off stub, for example) and print the **same number** on a sheet. Disabled slots use no numbers.

```
4 slots (each its own book), Book size = 50, Start = 1201

Sheet 1:   1201   1251   1301   1351
…
Sheet 50:  1250   1300   1350   1400

Next start: 1401
```

### Consecutive

Numbers run across the slots of each sheet (1, 2, then 3, 4…). Use this when each sheet carries several separate receipts. Book number and tear direction are not used in this mode.

### Shuffle

Uses the same block of numbers as Book stack (the counter behaves the same), but deals them out in a mixed order, so the sheets do not come out sequential. Regenerating or reprinting a run always shows the same numbers.

### Random range

Draws each run's numbers at random from a range you type in (First number / Last number). A number that has already been printed on the same series is **never drawn again**; if the range runs out, the run is refused with a plain message.

---

## Using the app

### Step 1 · Design

- **Load** your receipt PDF with the drop zone or file picker.
- **Place slots** — click to add one number per click (Shift-click keeps placing; press **N** twice to lock Add on).
- **Move** slots by dragging; nudge with the arrow keys. Rulers, guides in millimetres and snapping help you line numbers up exactly.
- **Inspector** (right panel) sets position in mm or pt, rotation, alignment, direction, book number and font.
- Live warnings flag numbers that fall off the page or overlap before you print.

### Step 2 · Print run

- Step through sheets with the **sheet scrubber** and check every number before printing.
- Set the **start number** and **book size**; the summary shows the whole run ("8 books × 50 leaves = 400 numbers, next start 1601").
- **Test sheet** prints sheet 1 without using any numbers. **Generate PDF** saves the numbered sheets; **Reserve & print** does both.
- Numbers are reserved before anything prints, so an interrupted run can never hand the same number out twice.

### Step 3 · History

- Every run is listed with its number ranges and status, with filters, search and CSV export.
- A **Needs review** banner shows runs left waiting after a power cut or crash, so you can confirm or void them. Numbers are never reused.
- Several receipt designs can share one **number series**, keeping one continuous sequence.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+S` | Save template |
| `Ctrl+P` | Go to Print run |
| `Ctrl+0` / `Ctrl+1` | Fit page / zoom to 100% |
| `V` / `N` / `H` | Select / Add slot / Hand (pan) |
| `Space` (hold) | Pan |
| `+` / `−`, `F` | Zoom in/out, Fit page |
| `R` / `D` / `Delete` | Rotate / duplicate / delete selection |
| Arrow keys | Nudge selection (Shift = bigger steps) |

Shortcuts pause while a dialog is open.

---

## Updates

Receipt Numberer updates itself. It checks the downloads page over the internet **when it starts and periodically while it stays open**, downloads a newer version if there is one, checks it against the published SHA-256 checksum, and installs it — no administrator password needed for the installer build.

An update **never interrupts work**: it waits while a print run is printing or the editor holds unsaved changes, then installs as soon as that finishes (or at the next launch). You can also check by hand in **Settings → Updates**. To stay fully offline, simply do not connect the machine to the internet.

---

## Licence and sign-in

Receipt Numberer needs a licence to print numbered runs. Open **Settings → Licence** and choose **Sign in with Google** — your browser opens (sign-in never happens inside the app window), and this PC is licensed for a **free 14-day trial**. One licence covers **one PC**: to move it, open Receipt Numberer on the other PC, choose **Use on this PC** in Settings, and sign in there (you can move at most once every 30 days).

Between sign-ins the app works **fully offline** — your licence is checked locally and refreshed silently whenever the computer is online. Settings shows who is signed in and how many days are left, and warns you a few days before the licence runs out.

When a licence expires, new numbering runs are paused until you refresh it, but nothing is deleted: your templates, history, exports and reprints of earlier runs stay available.

---

## Your data and backups

Templates, counters, run history and uploaded PDFs live in `%APPDATA%\ReceiptNumberer\` on that computer and survive updates and reinstalls. Settings also has a **Download backup** button: one zip file with your database and every template PDF. Copy that zip somewhere safe (USB stick, another folder) — that is your backup.

## System requirements

- Windows 10 or later
- The installer includes the Microsoft Edge WebView2 runtime it needs. The portable copy needs WebView2 already present.
- No internet needed for normal use — only for the first sign-in, occasional licence refreshes, and automatic updates.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| App won't start | Open Settings later via the data folder's `logs\app.log`, or reinstall with the Setup file (your data is kept). Make sure WebView2 is installed. |
| Numbers look wrong | Use the sheet scrubber in Print run to check every sheet, and confirm the Numbering mode. |
| Printer missing / wrong size | The app prints exact-size via SumatraPDF when present; if it is missing it falls back to the Windows print dialog (scaling may not be exact). Check the printer choice in Print run. |
| "Already running" message | Only one copy runs at a time. Look for its window or check Task Manager. |
| PDF won't load | It must be a valid PDF up to 25 MB with at least one page. Only page 1 is used. |
| Update check fails | The app retries on its own. Check the internet connection, or use **Settings → Updates → Check now**. |
| "Licence expired" / runs are paused | Open **Settings → Licence**: check your internet connection and choose **Refresh**, sign in again with **Sign in with Google**, or use **Buy**. Your templates, history, exports and reprints stay available meanwhile. |

## Frequently asked questions

**Can I use my own fonts?** Yes — the Typography choices list the app's fonts and the fonts installed on your computer.

**How do I back up?** Use **Settings → Download backup**, or copy the whole `%APPDATA%\ReceiptNumberer\` folder.

**What if the power goes out mid-print?** The run stays in *Needs review* on the next launch; confirm it if it printed, or void it. Its numbers are never handed out again.

**Two receipts per page (top and bottom)?** Place two slots with the same book number, choose **Book stack**, and set the book size to the number of sheets per book — both positions print the same number.

---

## Privacy

No telemetry and no advertising. Your templates and history never leave your computer. The only internet traffic is the automatic update check and, when you sign in or refresh, a short licence check that sends your signed-in email address and this PC's licence credential — never your receipts or history.

## Licence

Receipt Numberer is proprietary software — © Receipt Numberer Team, all rights reserved. The licence terms are shown by the installer and ship with the app. Third-party components used by the app (including SumatraPDF, run as a separate program for exact-size printing) keep their own licences; their texts are inside the app under **About**.

Built for Ugandan computer centres to replace manual numbering machines.
