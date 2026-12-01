# PhoneBox Setup Guide: Windows 10/11 + Android Phone

This guide walks you through setting up PhoneBox from scratch on Windows with an Android phone. It covers both the official one-step installer and manual installation methods.

> **Recommended:** Use the one-step installer for the simplest setup:
> - Windows: `powershell -c "irm https://ersinkoc.github.io/phonebox/setup.ps1 | iex"`
> - Linux/macOS: `curl -s https://ersinkoc.github.io/phonebox/setup.sh | bash`

> **Windows Smart App Control:** If the manually built agent is blocked by Smart App Control, use the official release agent instead. Do not disable Smart App Control.

## One-Step Installer (Recommended)

The simplest way to install PhoneBox:

**Windows:**
```powershell
powershell -c "irm https://ersinkoc.github.io/phonebox/setup.ps1 | iex"
```

**Linux/macOS:**
```sh
curl -s https://ersinkoc.github.io/phonebox/setup.sh | bash
```

These installers handle everything: ADB installation, the agent, the phone app, and optional autostart configuration.

---

## Manual Setup (Alternative)

Use these steps if you prefer manual installation or need more control.

### 1. What PhoneBox Is

PhoneBox has two parts:
1. **Android app** — full-screen dashboard displayed on your phone
2. **Windows Agent** — runs on your PC and sends computer information to the phone

The phone can communicate with the PC over USB. After one successful USB pairing, it can use secure Wi-Fi or Tailscale instead (since 0.9.8, Wi-Fi pairing works with QR code, no USB required for the initial pairing).

### 2. Requirements

- Windows 10 or Windows 11 PC
- Android 9 or newer phone
- USB data cable (some cables only charge)
- Internet connection for downloading software
- Android Developer Options and USB debugging enabled
- Android Platform Tools (`adb`)

> **Note:** Since PhoneBox 0.9.7, the release agent is self-contained and does not require the .NET Desktop Runtime to be installed separately.

### 3. Install Android Platform Tools (ADB)

ADB lets the Windows Agent communicate with the Android phone over USB.

1. Open **Windows Terminal** or **PowerShell**.
2. Run:
   ```powershell
   winget install Google.PlatformTools
   ```
3. If Windows asks for confirmation, approve the installation.
4. Close and reopen PowerShell.
5. Check that ADB is installed:
   ```powershell
   adb version
   ```

You should see an Android Debug Bridge version.

If `winget` is unavailable, download Android SDK Platform Tools from Google:
<https://developer.android.com/tools/releases/platform-tools>

Extract the ZIP and run `adb.exe` from its extracted folder, or add that folder to your Windows PATH.

### 4. Download and Extract the Windows Agent

1. Open the official [PhoneBox releases page](https://github.com/ersinkoc/phonebox/releases).
2. Download the **Windows x64 Agent ZIP** from the latest stable release.
3. Extract it to a folder, e.g.:
   ```
   C:\Users\YOUR-WINDOWS-USER\Downloads\PhoneBoxAgent
   ```

The folder contains `PhoneBoxAgent.exe`, `PhoneBoxAgent.dll`, and other agent files.

If Windows marks the extracted files as blocked, you can unblock them in PowerShell:
```powershell
Get-ChildItem "$env:USERPROFILE\Downloads\PhoneBoxAgent" -File | Unblock-File
```

Only do this for files from the official PhoneBox release page.

### 5. Install the Android APK

**Method A — Install from the phone:**
1. Transfer the APK to the phone (USB file transfer, cloud storage, etc.)
2. Open the APK on the phone
3. Allow app installation from that source if prompted
4. Confirm **Install**
5. Open PhoneBox once installation finishes

**Method B — Install using ADB:**
```powershell
adb install -r "$env:USERPROFILE\Downloads\PhoneBox.apk"
```

Replace `PhoneBox.apk` with the exact filename you downloaded.

---

### 6. Prepare the Android Phone

#### Enable Developer Options
1. Open **Settings** on the phone
2. Open **About phone**
3. Find **Build number**
4. Tap **Build number** seven times
5. Enter the phone PIN/password if requested

#### Enable USB Debugging
1. Return to main Android **Settings** screen
2. Open **System → Developer options**
3. Turn on **USB debugging**
4. Confirm if you want to allow debugging with this PC

---

### 7. Connect Phone and Authorize PC

1. Unlock the phone
2. Connect it to the PC using a USB data cable
3. If Android shows a USB-use notification, choose a data-transfer option
4. If Android displays **Allow USB debugging?**, check the computer fingerprint and tap **Allow**
5. In PowerShell, run:
   ```powershell
   adb devices
   ```

Success looks like:
```
List of devices attached
XXXXXXXX    device
```

If the status says `unauthorized`, unlock the phone and accept the USB debugging prompt.

---

### 8. Start the Windows Agent

1. Open **Windows Terminal** or **PowerShell**.
2. Run:
   ```powershell
   & "$env:USERPROFILE\Downloads\PhoneBoxAgent\PhoneBoxAgent.exe"
   ```
3. Keep this PowerShell window open (closing it stops the agent)
4. Open `http://127.0.0.1:8765` in your browser

You should see the PhoneBox settings dashboard.

---

### 9. Enable Wi-Fi Connection

**Note:** Since 0.9.8, you can pair over Wi-Fi with a QR code without USB. Use these steps only for manual setup.

1. Open `http://127.0.0.1:8765` in your browser
2. Go to **Settings → General → Wi-Fi & Tailscale**
3. Turn Wi-Fi/LAN access **On**
4. Leave the port at its default value: `8766`
5. Save settings (click Save button if shown)
6. Restart the Agent if requested

The phone will receive the PC's address and a pairing key.

---

### 10. Pair Over USB (Initial Wi-Fi Pairing)

For Wi-Fi pairing (or if using USB):
1. Keep the phone connected by USB
2. Keep the phone unlocked
3. Make sure PhoneBox is open on the phone
4. Make sure Wi-Fi/LAN access is enabled in the PC dashboard
5. Restart the Agent if you haven't already
6. Follow the pairing prompt in PhoneBox

During pairing, PhoneBox gives the phone the PC's connection info and a secret pairing key.

---

## Troubleshooting

### Smart App Control Blocks the Agent

On some Windows PCs, Smart App Control may block a locally built agent. Use the official release agent instead — it runs successfully even with Smart App Control enabled. Do not disable Smart App Control.

### Windows Firewall Prompt

When enabling Wi-Fi, Windows Firewall may ask to allow PhoneBox:

- **Allow on Private networks** if you're using trusted home Wi-Fi
- **Do not enable Public network access** unless specifically needed
- If using Tailscale, allow the relevant network profile

### Developer Options Not Visible

If Developer Options doesn't appear:
1. Go to **About phone** in Settings
2. Tap **Build number** seven times (even if you already did this)
3. You should see "Developer options enabled"

### USB Debugging Denied or Unauthorized

1. Unlock the phone
2. Look for **Allow USB debugging?** dialog
3. Check the computer fingerprint and tap **Allow**
4. Run `adb devices` again

### `adb devices` Shows No Device

- Try a different USB cable (charge-only cables can't transfer data)
- Try another USB port (preferably directly on the PC)
- Unlock the phone
- Select a USB data mode if Android requests one

### Phone Works on USB but Not Wi-Fi

Check in order:
1. Main Wi-Fi/LAN switch is **On**
2. Port is `8766`
3. Phone and PC are on the same Wi-Fi network
4. Agent was restarted after enabling Wi-Fi
5. Initial USB pairing completed
6. Windows Firewall allowed PhoneBox on Private network
7. PC's current Wi-Fi IPv4 address matches the one offered to the phone

Don't use the dashboard URL/port (`http://127.0.0.1:8765`) as the phone's Wi-Fi endpoint.

### The Agent Window Was Closed

Closing the PowerShell window stops the Agent. Restart it:
```powershell
& "$env:USERPROFILE\Downloads\PhoneBoxAgent\PhoneBoxAgent.exe"
```

### Windows Blocks the Executable

If Windows marks downloaded files as blocked:
```powershell
Get-ChildItem "$env:USERPROFILE\Downloads\PhoneBoxAgent" -File | Unblock-File
```

Only unblock files from the official PhoneBox releases page. Do not disable Windows security protections.

### Phone Loses Its Pairing

**Settings → New key (unpair phones)** rotates the pairing key. Do not use it as a troubleshooting toggle:
- Only use it when you intentionally want to unpair devices
- After generating a new key, pair the phone again over USB

---

## Final Installation Checklist

- [ ] Windows 10/11 PC ready
- [ ] ADB / Android Platform Tools installed
- [ ] Latest PhoneBox release downloaded
- [ ] Windows Agent extracted
- [ ] Android APK installed
- [ ] Developer Options enabled
- [ ] USB debugging enabled
- [ ] Phone authorized this PC
- [ ] Agent starts in PowerShell
- [ ] Dashboard opens at `http://127.0.0.1:8765`
- [ ] Phone connects over USB
- [ ] Wi-Fi/LAN access enabled
- [ ] LAN port is `8766`
- [ ] Correct PC Wi-Fi address is offered
- [ ] Agent restarted after enabling Wi-Fi
- [ ] Initial USB pairing completed (or Wi-Fi QR code pairing)
- [ ] Windows Firewall allowed Private network access if prompted
- [ ] Phone stays connected after USB is unplugged

---

## Additional Resources

- [PhoneBox Releases](https://github.com/ersinkoc/phonebox/releases) — Official releases
- [PhoneBox Documentation](https://ersinkoc.github.io/phonebox/) — Full documentation
- [CONTRIBUTING.md](CONTRIBUTING.md) — Development and contribution guide