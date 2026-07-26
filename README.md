# Offline Switch — Native Component (Optional)

## Do I need this?

**No** — if you only use the **"Browser Only"** mode.  
The extension works immediately after installing it from the Chrome Web Store, with no additional download required.

**Yes** — if you want to use the **"Everything (Ethernet + Wi-Fi)"** mode, which cuts the Internet connection for your entire PC.  
Chrome cannot do this by itself for security reasons, so this small component is required.

---

## Installation (Windows)

1. Download `offline-switch-native-host.zip` from the **Assets** section below.
2. Extract the contents to any folder.
3. Right-click `install.bat` → **"Run as administrator"**.
4. A window will appear confirming: **"Installation completed successfully"**. Press Enter to close it.
5. Open the Offline Switch extension in Chrome → Settings ⚙️ → select **"Everything (Ethernet + Wi-Fi)"**.  
The options should disappear and become enabled.

---

## Uninstall

Right-click `uninstall.bat` → **"Run as administrator"**. That's it.

---

## Is it safe?

- It only enables/disables your network adapters when you press the button.
- No data is sent anywhere.
- All communication stays local on your PC (`127.0.0.1`) — no Internet traffic is used.

---

## Were the options not enabled after installation?

1. Verify that you ran `install.bat` with administrator privileges.
2. Completely close Chrome and open it again.
3. If it still does not work, open an issue in this repository.
