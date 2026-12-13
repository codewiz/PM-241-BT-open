# Development notes: Phomemo PM-241-BT on Linux

What has been learned about this printer and about the Linux printing
stack around it, and where the upstream work stands. Last updated
2026-12-14. Driver internals (raster header offsets, TSPL options, CI
and release steps) are in CLAUDE.md.

## The printer

- USB 2e3c:5750, TSPL command language, 203 dpi. It is not an IPP
  printer, so driverless printing does not apply on any transport.
- IEEE 1284 device ID over USB:
  `MFG: ;CMD:XPP,XL;MDL:PM-241-BT;CLS:PRINTER;DES:PM-241-BT;`
  The blank MFG matters to every matcher (CUPS PPD lookup, cupshelpers,
  lprint). The PPD's `*1284DeviceID` must keep it verbatim.
- Over Bluetooth the device ID is different:
  `MFG:;CMD:PT-CBP;MDL:PM-241-BT;CLS:PRINTER;CID:MobilePrinter`
  (no space in the blank MFG, different CMD). Whether the PPD
  auto-matches this ID is untested.
- The Bluetooth name is `PM-241Z-BT-xxxx`, where xxxx is the last four
  hex digits of the address. Note the Z: it differs from the USB model.
- Bluetooth Classic, two print transports advertised over SDP: HCRP
  (L2CAP control and data PSMs) and SPP (RFCOMM channel 1). The TSPL
  stream is the same as over USB.
- Stock TSPL with bare LF line ends and BITMAP mode 1 prints fine; CRLF
  and mode 0 are not required.
- udev rule for unprivileged USB access:
  `SUBSYSTEM=="usb", ATTR{idVendor}=="2e3c", ATTR{idProduct}=="5750", TAG+="uaccess"`

## Upstream status

| What | Where | State |
|---|---|---|
| Add PM-241-BT to the TSPL driver list | michaelrsweet/lprint PR 213 | merged 2026-08-18, in no release yet; Fedora backport requested |
| cupshelpers: PPDs with a blank MFG can never match | OpenPrinting/system-config-printer issue 445, PR 448 | merged 2026-09-18 |
| CUPS backend discovery still uses the BlueZ 4 D-Bus API | bluez/bluez issue 2287 | fixed by commits 36bb222d5 and 94510d9f6 (2026-11-17), not in a release yet |
| ghostscript drops halfwidth glyphs in Japanese PDFs | Red Hat bug 2498396 | filed 2026-07-09 |
| pdftopdf turns custom page sizes into A4 | libcupsfilters commit fd1cb02e4, Red Hat bug 2573573 | fixed upstream after 2.2.1; Fedora test build of a git snapshot works |
| Bluetooth devices in PAPPL | michaelrsweet/pappl issue 421, PR 427 | open, stalled since 2026-09 |

## How other users get this printer working

None of the fixes above delivers a driver to a new user by itself.

- lprint is the supported path for USB. The PM-241-BT entry is merged
  into master but is in no release yet: 1.4.0 (June 2026, in Fedora
  since November) predates it. The lprint service also has to be
  enabled by hand.
- lprint and PAPPL have no Bluetooth support in any release. Bluetooth
  needs a classic CUPS queue with this PPD and filter, plus the bluez
  backend fix for discovery.
- The desktop add-printer dialogs look for an installed PPD matching the
  device ID. No distribution ships one for this printer, nor a TSPL
  raster filter, so the user ends up at the manual driver selection.
- A PPD in foomatic-db would not be enough: it would reference
  `rastertotspl`, which no distribution packages.
- cups-filters is unlikely to take a new raster filter. A C filter for
  ESC/POS (OpenPrinting/cups-filters PR 595) has been open since 2024;
  the maintainers' answer was that CUPS 3 drops PPDs and driver filters
  and that new drivers should be Printer Applications such as lprint.

Realistic routes: package this repository in distributions as a
stopgap, and get Bluetooth support into PAPPL for the long term.

## lprint

- The merged entry in lprint-tspl.h:
  `{ "tspl_phomemo-pm-241-bt_203dpi", "Phomemo PM-241-BT", "MFG:;MDL:PM-241-BT;CMD:XPP,XL;", NULL },`
  papplDeviceParseID keeps empty values on both sides, so `MFG:;` scores
  for this printer and not for another make with the same model. A
  first revision without MFG was rejected as too loose.
- Setup that works: one `lprint server`, then a driverless CUPS queue
  pointing at it:
  `lpadmin -p PM241-lprint -E -v 'ipp://localhost:8000/ipp/print/...' -m everywhere`
- Never run two lprint servers. Any bare CLI call (devices, add,
  options) without a running server spawns a lingering private server
  that polls printer status over USB and wedges transfers mid-job: the
  label stalls mid-feed with the error LED on, and the printer accepts
  nothing until power-cycled. Check with `pgrep -af 'lprint server'`.
- lprint requires an Assisted-by disclosure tag for AI-assisted
  contributions (see its CONTRIBUTING.md).

## Bluetooth

- Queue: pair and trust the printer with bluetoothctl, then
  `lpadmin -p PM241-bt -E -v bluetooth://<ADDRESS-WITHOUT-COLONS> -m PM-241-BT-open.ppd`.
  Needs the `bluez-cups` package for the bluetooth:// backend.
- With a plain bluetooth://ADDRESS URI the backend tries HCRP first, so
  jobs go over HCRP. Appending /spp forces SPP; untested through CUPS.
- Discovery in the backend of bluez 5.88 and earlier returns nothing,
  so add-printer dialogs need a hand-typed URI. Upstream commits
  36bb222d5 and 94510d9f6 (after 5.88) port discovery to the
  ObjectManager API and read the IEEE 1284 device ID from the HCRP
  record over SDP, without blocking: a printer that does not answer
  within the 10-second scan is listed without its ID. Tested with this
  printer bonded: `lpinfo -v` lists it with its device ID and jobs
  print. Not tested: a printer that is not yet paired.
- bluez accepts AI-assisted patches (AGENTS.md in its tree): Assisted-by
  tag, no Signed-off-by, checkpatch clean, sent by the human submitter.
- `sdptool` is deprecated; `bluetoothctl info <ADDRESS>` lists the
  service UUIDs.
- PAPPL PR 427 (SPP only) was tried against this printer on 2026-11-14:
  it finds the printer, opens it on RFCOMM channel 1 and a small TSPL
  job goes through. Two gaps: it lists every known Bluetooth device, not
  only printers, and it builds a synthetic device ID from the Bluetooth
  name and address, so a driver that matches on MDL is not selected.
  HCRP would give it the real device ID.

## system-config-printer

- KDE fetches the full PPD list via CUPS-Get-PPDs and matches
  client-side through the org.fedoraproject.Config.Printing D-Bus
  service, so `lpinfo` tests do not reproduce KDE behavior. CLAUDE.md
  has the gdbus command to query it.
- On Fedora's foomatic-db 4.0 (20260511), 1649 PPDs have an empty MFG;
  1645 of them also have an empty MDL and were already excluded. Only
  three Oki-Super_6e PPDs and this one end up indexed under the empty
  make.
- Not yet submitted: with an empty MFG the suggested queue name comes
  out as "-PM-241-BT" and the description as " PM-241-BT".

## Page sizes and Chrome

- The sizes Chrome offers come from the PPD's `*PageSize` entries.
- Chrome's print preview sent a standard size by name (`PageSize=4x6`)
  but a non-standard one as a custom size rounded to whole millimetres
  (`PageSize=Custom.286.30x402.52` for a 4.00x5.60" entry).
- libcupsfilters 2.2.1's pdftopdf ignores `PageSize=Custom.WxH` and
  outputs A4, so the label is scaled up and only its left part prints.
  Fixed upstream by commit fd1cb02e4. Until that reaches your
  distribution, request the size by name:
  `lp -d <queue> -o PageSize=w288h360 label.pdf`

## Japanese PDFs and ghostscript

- Fedora's ghostscript symlinks Resource/CIDFSubst/DroidSansFallback.ttf
  to DroidSansFallbackFull.ttf, which has no Latin glyphs. PDFs that
  reference non-embedded MS-Gothic/MS-Mincho (Japan Post Clickpost
  labels, for example) lose all digits and romaji on every CUPS queue
  that rasterizes via gs. Kanji print fine, and PDF viewers show nothing
  wrong.
- Workaround: a `cidfmap` in /usr/share/cups/fonts mapping the MS font
  families to ipa-gothic-fonts/ipa-mincho-fonts. cups-filters passes
  -I/usr/share/cups/fonts to gs. GS_LIB and cupsd SetEnv do not work,
  because the filter scrubs gs's environment.
- Report text and a minimal repro: fedora-ghostscript-issue.md and
  msgothic-repro.pdf in this repository.
- Clickpost PDFs are A4 with the roughly 4x6 inch label in the top-left
  quadrant. Crop by rewriting MediaBox/CropBox (pypdf works) and print
  with print-scaling=none. Do not crop with gs pdfwrite: it re-embeds
  the broken substitute font and the digits come out garbled.
