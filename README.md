# Printer Utility

Find and add network printers with a few clicks.

**[Download for macOS](https://github.com/micro23/printer-utility-releases/releases/latest/download/Printer-Utility.zip)** · [Mac release notes](https://github.com/micro23/printer-utility-releases/releases/latest)

**[Download the Windows installer](https://github.com/micro23/printer-utility-releases/releases/download/windows-preview-v4.4.21-1/Printer-Utility-Setup-x64.exe)** · [Windows release notes and checksums](https://github.com/micro23/printer-utility-releases/releases/tag/windows-preview-v4.4.21-1)

## Windows 4.4.21 preview 1

Select an installed printer and choose **Review setup…** to check its settings. **Make default** applies only to that setup and its retries. If the **On this PC** filter returns no matches, choose **Search all printers** to keep your search and include campus printers.

Automatic setup can replace Generic / Text Only on an existing idle queue when it finds a compatible installed driver and Windows allows the change.

You can refresh several printers in succession. Each printer gets checked, and the list stays usable while a building check runs. More older printers can report hardware status.

Automatic setup uses a compatible installed driver when the exact driver is unavailable. For some older network printers, it can verify and use a standard TCP/IP connection automatically.

Click a printer name or checkbox to add it to your selection. Click it again to remove just that printer.

Select a printer and choose **Refresh printer**, or right-click its row and choose **Refresh printer status**. With the selection cleared, **Refresh** reloads the list.

Add by address can identify a direct printer and select its installed driver. When a printer reports PostScript support and a model driver is unavailable, setup can use the installed Microsoft PS Class Driver for basic documents.

Printer status shows what the device reports when available, including idle, printing and paper jams. A check that reaches a print port without confirming device health shows **Reachable**. If this computer cannot reach a printer, **Campus online** identifies a successful campus monitor check within the past 15 minutes. Hover over the status to see the check time.

Select **On this PC** to find installed printers from every building. The list marks the default printer. Search by an exact printer URL to choose its specific queue. Broad searches show matching printers immediately. Choose **Check status** to refresh their connections.

Search by full IP address to find that exact printer, or combine the address with a room or building. Printer labels can be entered with or without spaces, hyphens and underscores. If the address is missing from the directory, choose **Add by address…** to check it. Setup can use compatible Canon Generic Plus drivers for additional imageRUNNER ADVANCE printers. If an installed queue uses Text Only, choose **Check and repair** to apply an available compatible document driver.

Run **Printer-Utility-Setup-x64.exe** on your Windows 11 x64 PC. Setup installs the app for your account. After setup, open **Printer Utility** from Start. If you were using a portable copy, close it before opening the installed app. Your printer queues and saved preferences carry over.

For future releases, choose **Check for updates… → Update and restart**. To update offline, close the app and run a newer setup file. To remove the installed app, use **Settings → Apps → Installed apps → Printer Utility → Uninstall**. The app uses the Microsoft Edge WebView2 Runtime and .NET Framework 4.8 or later. Python is included. A [portable ZIP](https://github.com/micro23/printer-utility-releases/releases/download/windows-preview-v4.4.21-1/Printer-Utility-Windows-x64.zip) is also available.

For a first test, open the application menu and choose **Check Windows setup…**. Confirm that it shows **4.4.21 preview 1**. It checks adapter and queue access, direct driverless setup and eligible installed drivers for older printers. It also shows when Windows protected print mode blocks those older drivers. Use **Copy results** to save the summary. To test before installation, select a supported printer and choose **Print test page**. Confirm once and check for the page at the device. The direct test supports compatible IPP printers and reviewed PostScript devices, including the supported Canon C350 configuration. After installation, **Print test page** sends a one-page document through the selected Windows queue and driver. For a matching physical printer on a standard RAW port, **Printer → Print test page directly…** also lets you retest the device directly.

The window opens centered in the usable area of the display. The Windows preview fits more printer rows on a laptop screen while keeping printer names at their usual text size. Search and **Refresh** share the header. Connect to your organization's network or VPN. On Wi-Fi, check the suggested buildings, select yours and choose **Show printers**. Use **Choose building…** in the sidebar to change the selection. On narrow windows, **Buildings** opens the directory and the Wi-Fi chooser stays visible. You can browse while the app reads installed queues. Once ready, select a printer and click **Add printer…**. You can also enter a printer address or a Windows print share. Installed printers have shortcuts to the Windows queue and printing preferences.

If there is no compatible installed driver and **Add printer…** finds a local driver package, review it and choose **Install driver**. After Windows confirms installation, review the printer name and choose **Add printer**. Driver installation follows the PC’s usual permissions. If a driver is missing, **Get driver help…** opens the Windows driver wizard, Windows Update or manufacturer support. Return to the app and choose **Check again**.

Start with **Automatic** for a network printer. If an older printer needs a specific Windows driver, choose **Connection options…** and use the connection type, queue name and driver supplied by your IT team. For a USB printer, **Find printers in Windows…** opens the Windows device setup. Refresh the app after Windows adds the printer.

The update archive has a publisher signature checked by the app. The preview installer and app do not have a Windows code-signing certificate. On a Windows 11 laptop over Wi-Fi, preview 2 printed one branded test sheet through an installed Canon Generic Plus PCL6 queue. The direct test and a regular Windows document also printed on that device. If your organization's policy requires signed software, contact your IT team.

## macOS

1. Download and expand the ZIP file.
2. Move the app to Applications.
3. Open the app while connected to your organization's network or VPN.
4. The app matches your local IP address to the building ranges in the printer directory and opens the matching building. Otherwise, choose your building when prompted, or browse all buildings. Search by printer, building, or address whenever needed.
5. Click a printer row or its checkbox to select it, then click **Add printer** and keep or change its name. Select several printers to add them together; clicking one again removes only that printer from your selection.

Click **Refresh** to load current printer names and inventory changes from the maintained directory. Routine directory edits do not require an app update.

If a search finds no match for a printer address, choose **Add by address…** to check the address you entered. **Clear search** returns to the previous list. For older printers, enter the exact make and model from the printer label to help match a driver.

Building matching uses the local IP address range even on a wider shared network. Unmapped or conflicting ranges require a building choice; remote VPN addresses are excluded. A building choice checks only that building’s printers; browsing all buildings does not scan the whole directory.

Check nearby shows printers discovered on your network, including printers listed under other buildings. Its heading identifies the nearby view, and Check status checks only those displayed printers. Turn it off to return to your building.

Search results automatically check their current connection status. Checks follow list order and progress stays visible while you select printers. A clear confirmation appears after a printer is added; printing a test page is always your choice. Modern is the default appearance. Choose Classic or Modern in Settings; saved choices are preserved across updates. Classic follows your Mac’s light/dark appearance; Modern adds a photographic workspace with a quieter printer list, clear selection accents, and distinct primary and disabled actions. Keyboard controls, Reduce Motion, Reduce Transparency and Increase Contrast are supported.

Setup keeps your selection intact. If you close the app while setup is running, you can keep it open or stop safely after the current step; completed additions are kept.

The current build requires an Apple Silicon Mac and macOS 12 or later. The latest release is signed with the organization's Apple Developer ID certificate, notarized by Apple, and includes a stapled notarization ticket. Gatekeeper acceptance is verified before publication. If managed-device policy blocks opening it, contact your IT support team for installation assistance.

The app checks for updates at launch and prompts when one is available. You can also choose **Check for Updates…** from the app menu. Updates are verified using the app's existing Sparkle signing key. No GitHub account or token is needed for downloads or update checks.

This repository distributes compiled app releases, checksums, and the update feed. The application's source code is maintained separately and is not published here. GitHub's automatic “Source code” archives contain only this repository's download documentation.

[Update feed](https://github.com/micro23/printer-utility-releases/releases/latest/download/appcast.xml)
