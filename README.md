# Print Fast Grow · Windows pilot

**[Download Windows installer (EXE)](https://github.com/BhushanVidhate-27/Grow-pilot/releases/download/v0.1.0/Print-Fast-Counter-Setup-0.1.0.exe)** · [SHA-256](https://github.com/BhushanVidhate-27/Grow-pilot/releases/download/v0.1.0/SHA256SUMS.txt)

[Windows pilot releases](https://github.com/BhushanVidhate-27/Grow-pilot/releases)

Print Fast Counter connects a shop’s Windows x64 computer to its print queue. The pilot installer is unsigned. Physical printer testing is still in progress. Use a test shop and synthetic PDFs only.

## Set up your printer

1. Print a Windows test page and check for any waiting orders. Paid orders can print as soon as you connect.
2. Download the installer from Releases. Check the SHA-256 against the release notes before running it. Keep Windows security protections enabled.
3. In your shopkeeper dashboard, open **Printer Settings** and generate a pairing code.
4. Enter the code in Print Fast Counter, choose your printer and select **Connect printer**.
5. Submit a one-page sample and check the paper. If you are unsure whether it printed, check the printer and Windows queue before retrying.

The app runs in the Windows tray. Right-click its icon to reopen the dashboard, control startup at sign-in or quit. Keep pairing codes private.

## Included PDF renderer

The installer bundles the separate, unmodified SumatraPDF 3.6.1 x64 portable program by Krzysztof Kowalczyk and contributors. [Download the corresponding source](https://github.com/sumatrapdfreader/sumatrapdf/archive/refs/tags/3.6.1rel.zip) or read the [GPLv3 license](https://github.com/sumatrapdfreader/sumatrapdf/blob/3.6.1rel/COPYING) and [credits](https://github.com/sumatrapdfreader/sumatrapdf/blob/3.6.1rel/AUTHORS).
