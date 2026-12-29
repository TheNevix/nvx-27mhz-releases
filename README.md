# NVX 27MHz Digimode

**Version alpha · by Nevix**

NVX 27MHz Digimode is designed with its own operating philosophy, focusing on simplicity, automation, and flexibility for the 11-meter community.

# Download

Click the link for your computer: the download starts right away.

## 🪟 Windows → [Download for Windows](https://github.com/TheNevix/nvx-27mhz-releases/releases/download/alpha-4.0/NVX-27MHz-Setup-alpha-4.0.exe)

Version alpha-4.0 · about 12 MB · Windows 10 or 11 (64-bit) · [how to install](#install-on-windows)

## 🐧 Linux → [Download for Linux](https://github.com/TheNevix/nvx-27mhz-releases/releases/download/alpha-4.0/NVX-27MHz-Linux-alpha-4.0.zip)

Version alpha-4.0 · about 17 MB · Ubuntu 22.04 or newer (64-bit) · [how to install](#install-on-linux)

Older versions: see [Releases](../../releases).

Testing reception with an SDR? There is a separate [SDR test version for Windows and Linux](https://github.com/TheNevix/nvx-27mhz-releases/releases/tag/alpha-4.0-sdr-test-6), only for testers.

---

## Install on Windows

1. [Download the Windows version](https://github.com/TheNevix/nvx-27mhz-releases/releases/download/alpha-4.0/NVX-27MHz-Setup-alpha-4.0.exe).
2. Open the downloaded file `NVX-27MHz-Setup-alpha-4.0.exe`.
3. Follow the steps of the installer.

> **Note (Windows notification):** Since this program comes from an independent developer, Windows SmartScreen may display a blue notification (*"Windows protected your PC"*).
> In that case, click on **More info** and then select **Run anyway**.

## Install on Linux

1. [Download the Linux version](https://github.com/TheNevix/nvx-27mhz-releases/releases/download/alpha-4.0/NVX-27MHz-Linux-alpha-4.0.zip) and extract the zip.
2. Open the extracted folder, right-click an empty spot and choose **Open in Terminal**.
3. Type this and press Enter (without `sudo`):

   ```bash
   bash install-linux.sh
   ```

   The script may ask for your password: to install the sound library or Hamlib (radio control), and to give you access to the USB port of your radio.
4. If the script tells you to, **log out and back in once**. Otherwise the program cannot reach your radio.
5. Start **NVX 27MHz** from the application menu.

> **Radio not in the list?** On Linux the program uses the Hamlib that is on your PC. The one in Ubuntu 22.04 is too old for some newer radios, such as the Yaesu FT-710. If WSJT-X or WSJT-CB is installed, NVX 27MHz uses the newer Hamlib that comes with it.

## Update

Close the program and install the new version over the old one. Your settings and logbook are kept.

## System Requirements

- **Windows:** Windows 10 or Windows 11 (64-bit)
- **Linux:** Ubuntu 22.04 or newer, or another Debian-based Linux of the same age, on a 64-bit Intel/AMD PC

## Help & Contact

Do you have a question, or is something not working? Please send an email to `nvx27mhz@gmail.com`.

You can also use **🐞 Report a problem** at the top of the program: it prepares an e-mail with the information needed to look into the problem.
