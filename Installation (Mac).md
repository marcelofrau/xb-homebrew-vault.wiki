# XBVault — Mac Installation Guide

## Before you start

- Your **Xbox** must be in [Developer Mode](https://wiki.sternserv.xyz/docs/xbox-setup/xbox-developer-mode-setup)
- Your **Mac** and **Xbox** must be on the **same Wi-Fi network**

---

## Step 1 — Create a folder for XBVault

1. Open **Finder** (the smiley face icon in your Dock)
2. Click **File** in the top menu → **New Folder**
3. Name the folder `XBVault`
4. Drag it somewhere easy to find, like your **Desktop**

---

## Step 2 — Download XBVault

1. Open **Safari** (or any browser)
2. Go to this link:
   **https://github.com/marcelofrau/xb-homebrew-vault/releases/latest**
3. Scroll down to the **Assets** section
4. Find and click the file that matches your Mac:
   - If you have **Apple M1/M2/M3/M4** chip → download `XBVault-v2.0.4-osx-arm64.zip`
   - If you have an **Intel** Mac (older, pre-2020) → download `XBVault-v2.0.4-osx-x64.zip`
5. The file will download to your **Downloads** folder

> **How to check which Mac you have:**
> Click the Apple logo  in the top-left corner → **About This Mac** →
> look for **Chip** (Apple Silicon) or **Processor** (Intel)

---

## Step 3 — Unzip and move the files

1. Open **Finder**
2. Go to **Downloads** (left sidebar)
3. Find the file `XBVault-v2.0.4-osx-arm64.zip` (or the x64 one)
4. **Double-click** it — it will unzip automatically
5. Open the new folder that appeared (`XBVault-v2.0.4-osx-arm64`)
6. Select **all files inside** — press `⌘ + A`
7. **Copy them** — press `⌘ + C`
8. Go back to the `XBVault` folder you created in Step 1
9. **Paste** the files — press `⌘ + V`

---

## Step 4 — Open Terminal

1. Press `⌘ + Space` (opens **Spotlight Search**)
2. Type `Terminal`
3. Press **Return** — a black window will open

---

## Step 5 — Allow the app to run

Mac may block apps from unknown developers. Paste this command and press **Return**:

```bash
xattr -cr ~/Desktop/XBVault/XBVault
```

> **Note:** If your `XBVault` folder is not on the Desktop, replace
> `~/Desktop/XBVault` with the actual path.
> **Shortcut:** drag the `XBVault` file from Finder onto the Terminal
> window — it will paste the full path for you.

---

## Step 6 — Reset data (fresh start)

Paste this command and press **Return**:

```bash
~/Desktop/XBVault/XBVault --reset-data
```

This clears any old settings so you start fresh.

---

## Step 7 — Run the health check

Paste this command and press **Return**:

```bash
~/Desktop/XBVault/XBVault --check
```

This verifies everything is working. You should see a list of checks with **OK** or **PASS** results.

---

## Step 8 — Launch XBVault

Paste this command and press **Return**:

```bash
~/Desktop/XBVault/XBVault
```

The XBVault window will open! Follow the first-time setup wizard to enter your Xbox IP address and credentials.

---

## Tips

- **Quick open Terminal:** `⌘ + Space` → type `Terminal` → `Return`
- **Paste in Terminal:** `⌘ + V`
- **Close Terminal:** type `exit` + `Return`, or `⌘ + Q`
- **Find your folder path:** open the XBVault folder in Finder, drag the `XBVault` file onto the Terminal window — it pastes the full path automatically

---

## Quick Reference (copy-paste ready)

```bash
# Fix security block
xattr -cr ~/Desktop/XBVault/XBVault

# Reset data (fresh start)
~/Desktop/XBVault/XBVault --reset-data

# Run health check
~/Desktop/XBVault/XBVault --check

# Launch XBVault
~/Desktop/XBVault/XBVault
```

---

# Troubleshooting

## "XBVault is damaged and can't be opened"

Mac is blocking the app because it's from an unidentified developer.

**Fix — run this in Terminal:**

```bash
xattr -cr ~/Desktop/XBVault
```

> **Important:** Run `xattr -cr` on the **folder**, not just the binary. This removes quarantine from all files including `libAvaloniaNative.dylib`.

Then try launching again. If it still doesn't work, also try:

```bash
sudo spctl --master-disable
```

This temporarily lowers Mac security. **After XBVault is working**, re-enable it:

```bash
sudo spctl --master-enable
```

---

## "Unable to load shared library 'libAvaloniaNative'" or "code signature not valid for use in process"

This is the same Gatekeeper issue. macOS blocks the Avalonia native library because it was downloaded from the internet and has a quarantine attribute.

**Fix — run this in Terminal:**

```bash
xattr -cr ~/Desktop/XBVault
```

This removes the quarantine flag from all files in the folder. You only need to do this once.

**Alternative — use the included helper script:**

```bash
cd ~/Desktop/XBVault
./xbv-fix-macos.sh
```

If it still doesn't work, try the full security bypass:

```bash
sudo spctl --master-disable
```

Launch XBVault, then re-enable security:

```bash
sudo spctl --master-enable
```

---

## "Operation not permitted" or "Permission denied"

Terminal doesn't have full disk access.

**Fix:**

1. Open **System Settings** (click  top-left → **System Settings**)
2. Go to **Privacy & Security** → **Full Disk Access**
3. Click the **+** button
4. Find and add **Terminal** (it's in `Applications/Utilities/Terminal.app`)
5. Restart Terminal and try again

---

## "command not found" when running XBVault

The path to XBVault is wrong or you're not in the right folder.

**Fix — make sure you're in the right place:**

```bash
ls ~/Desktop/XBVault/
```

You should see `XBVault` in the list. If you don't see it, your folder might be somewhere else.

**Alternative — run from the folder directly:**

```bash
cd ~/Desktop/XBVault
./XBVault
```

---

## App opens but immediately closes / crashes

This usually means the wrong version was downloaded (Intel vs Apple Silicon).

**Check your Mac type:**

1. Click  top-left → **About This Mac**
2. Look at **Chip** or **Processor**:
   - **Apple M1, M2, M3, M4** → you need `osx-arm64`
   - **Intel** → you need `osx-x64`

Download the correct version from the [releases page](https://github.com/marcelofrau/xb-homebrew-vault/releases/latest) and re-install.

---

## "Connection refused" or can't connect to Xbox

XBVault can't reach your Xbox over the network.

**Check these:**

1. **Same Wi-Fi?** — Both Mac and Xbox must be on the exact same network
2. **Xbox IP address is correct?** — Open XBVault → **Settings** → verify the IP
3. **Xbox is in Developer Mode?** — You should see the Dev Home screen on your Xbox
4. **Firewall?** — Temporarily disable Mac firewall:
   - **System Settings** → **Network** → **Firewall** → turn it **Off**
   - Try again. If it works, add an exception for XBVault instead of leaving it off

**Find your Xbox IP address on the Xbox itself:**

1. On your Xbox, open **Dev Home**
2. The IP address is shown on the main screen
3. Enter that IP in XBVault Settings

---

## "SSH connection failed" or file explorer doesn't work

XBVault uses SSH to manage files on your Xbox. If it fails:

1. Make sure your Xbox credentials are correct in **Settings** (username/password)
2. Default Dev Mode credentials are usually:
   - Username: `XboxUser`
   - Password: ` password` (yes, with a space before "password")
3. Try the **Test Connection** button in Settings — it will tell you if SSH is reachable

---

## App runs but looks tiny / blurry

The app might be using the wrong display scaling.

**Fix:** In XBVault, go to **Settings** → find **UI Scale** → increase it (try 125% or 150%).

---

## How to get logs for support

If nothing above fixes your problem, collect logs to share:

```bash
# Run in console mode (shows all output)
cd ~/Desktop/XBVault
./XBVault --console
```

Copy everything that appears and share it when asking for help.

You can also check the log file:

```bash
cat ~/.local/share/xbvault/logs/*.log
```

If that path doesn't exist, try:

```bash
find ~ -name "xbvault*.log" 2>/dev/null
```

---

## Still stuck?

1. Run the health check and share the output:
   ```bash
   cd ~/Desktop/XBVault
   ./XBVault --check
   ```
2. Open an issue at: **https://github.com/marcelofrau/xb-homebrew-vault/issues**
3. Paste the `--check` output and describe what happened
