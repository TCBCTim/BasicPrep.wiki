# BasicPrep2025C.ps1 Script Documentation

Welcome to the documentation for the `BasicPrep2025C.ps1` PowerShell script. This wiki provides an overview of the script's purpose and a detailed breakdown of each function and major section. The script is designed to automate the initial setup and configuration of Windows 10 or 11 systems, focusing on administrative tasks, optimizations, and custom provisioning.

This documentation is structured as follows:
- **Overview**: High-level description of the script.
- **Prerequisites**: Initial checks and setup.
- **Main Sections and Functions**: Detailed explanations of each part of the script.
- **Notes and Usage**: General tips and considerations.

## Overview

### Synopsis
Configures a Windows system by performing administrative checks, updating tools, cleaning up the taskbar, syncing time, configuring power settings, removing bloatware, provisioning the computer with a unique name, installing optional applications, setting up a scans share, and cleaning up temporary files.

### Description
This script automates the setup of a Windows 10 or 11 system with the following tasks:

1. **Prerequisites**: Ensures script runs as Administrator, elevating if needed. Sets Execution Policy to Bypass for the current process. Checks and disables UCPD service and scheduled task ("UCPD velocity"); prompts for reboot if changes made.
2. **Update Winget**: Verifies Winget version (minimum 1.11.430). Updates Winget via PowerShell module (Method 1), AppxPackage (Method 2), or msixbundle download to C:\temp (Method 3). Re-checks version; prompts for manual update and exits if still outdated.
3. **Taskbar Cleanup (`Invoke-TaskbarCleanup`)**: Detects OS (Windows 10 or 11). For Windows 11: Disables Task View, Widgets, Copilot icon (via automation), and Widgets in Taskbar Settings. For Windows 10: Disables Meet Now, Cortana, sets Search box mode, disables Task View. Restarts Explorer to apply changes.
4. **Sync Time (`Invoke-TimeSync`)**: Sets time zone to Central Standard Time. Stops, configures (with time.windows.com), starts, and resyncs w32time service. Verifies time sync status.
5. **Power & Sleep (`Invoke-PowerConfig`)**: Detects device type (Mobile or Desktop). Mobile: Sets monitor timeouts (AC: 45 min, DC: 15 min), standby (AC: 0, DC: 30 min), disables hibernate. Desktop: Sets monitor timeout (AC: 45 min), standby (AC: 0), disables hibernate. Sets registry key for legacy sleep state (`HKLM:\...\Power\PlatformAoAcOverride = 0`).
6. **Remove Bloat (`Invoke-BloatRemoval`)**: Removes specified AppxPackages (e.g., 3DBuilder, Bing apps, Clipchamp, MicrosoftTeams). Removes corresponding AppxProvisionedPackages.
7. **Computer Provisioning GUI (`Invoke-ComputerProvisioningGUI`)**: Loads customer map and gathers system info (make, model, serial, type, date). Displays GUI for customer selection; supports custom names via "Other". Downloads computerlist.csv from GitHub, cleans BOM and headers. Generates unique computer name (e.g., TCBC25-02). Confirms name via GUI. Collects invoice number and tech name via GUI. Renames computer. Appends details to CSV and uploads to GitHub. Verifies upload and cleans up C:\temp files.
8. **Optional Apps (`Invoke-AppInstallerGUI`)**: Displays GUI with checkboxes for LibreOffice and Adobe Acrobat Reader DC (64-bit). Installs selected apps via winget; logs skips.
9. **Optional Scans Setup (`Invoke-OptionalScansSetupGUI`)**: Displays GUI with checkbox for scans setup. If selected, creates user "scans" with dynamic password, disables expiration, creates C:\scans folder, sets NTFS permissions, shares folder, enables SMB1 features, outputs credentials to ScansAccount.txt. Logs skips if not selected.
10. **End of Script Cleanup**: Deletes C:\temp folder and contents if present.
11. **Reboot Prompt GUI (`Invoke-RebootPromptGUI`)**: Displays GUI to reboot now or later. Reboots if "Reboot Now" selected; continues if "Reboot Later".

### Notes
- Run with administrative privileges.
- Verify each section’s output in the console for success/failure.
- Check GUI prompts, registry changes, file operations, and installations to confirm functionality.
- Ensure GitHub token is secure in production.
- Temporary files are stored in C:\temp and cleaned up at the end.

## Prerequisites

This section runs at the start of the script and ensures the environment is ready:

- **Admin Check**: Verifies the script is running as Administrator. If not, it elevates itself using `Start-Process` with `-Verb runAs`.
- **Execution Policy**: Sets the execution policy to `Bypass` for the current process using `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.
- **UCPD Disable (`Test-AndDisableUCPD`)**: Checks if the UCPD service is disabled (registry value `Start=4` in `HKLM:\SYSTEM\CurrentControlSet\Services\UCPD`) and if the scheduled task "UCPD velocity" is disabled. If not, disables them and prompts for a reboot via a MessageBox. Exits if reboot is canceled.

Additionally, it loads .NET assemblies (`PresentationFramework` and `System.Windows.Forms`) and gathers system info (OS edition, version, make, model, serial, type, date) into variables like `$osEditionFull`, `$compMake`, etc.

## Main Sections and Functions

### Update Winget
This section updates Winget to at least version 1.11.430.

- **`Test-WingetVersion`**: Checks the current Winget version using `winget -v`. Compares it to the minimum version (default: 1.11.430). Returns `$true` if up-to-date.
- **`Install-LatestWinget`**: Attempts to update Winget in three methods:
  1. PowerShell module: `Install-Module -Name Microsoft.WinGet.Client -Force -Scope CurrentUser`.
  2. Direct AppxPackage: `Add-AppxPackage` from GitHub URL.
  3. Download msixbundle to C:\temp and install.
- Terminates/restarts WindowsPackageManagerServer process as needed. If all fail, prompts manual update via Microsoft Store.

**Main flow**: Checks version; if outdated, runs update; re-checks and loops with manual prompt if needed.

### Invoke-TaskbarCleanup
Cleans up the taskbar based on OS detection.

- Prompts user via GUI to confirm OS (Windows 10: Skip; Windows 11: Continue).
- For Windows 11: Kills explorer, sets registry keys to disable Task View (`ShowTaskViewButton=0`) and Widgets (`TaskbarDa=0`). Uses SendKeys to automate Copilot icon removal.
- Skips for Windows 10 (though code has placeholders for Win10 tweaks).
- Restarts explorer to apply changes.

### Invoke-TimeSync
Syncs system time.

- Sets timezone to "Central Standard Time" using `Set-TimeZone`.
- Stops `w32time` service, configures with `time.windows.com` using `w32tm /config`, starts service, and resyncs with `w32tm /resync`.
- Verifies sync status via `w32tm /query /status`.

### Invoke-PowerConfig
Configures power settings based on device type (`$compType`: "Mobile" or "Desktop").

- Uses `powercfg` to set:
  - Mobile: Monitor timeouts (AC: 45 min, DC: 15 min), standby (AC: 0, DC: 30 min), hibernate off.
  - Desktop: Monitor timeout (AC: 45 min), standby (AC: 0), hibernate off.
- Sets registry key for legacy sleep state (`HKLM:\SYSTEM\CurrentControlSet\Control\Power\PlatformAoAcOverride = 0`).

### Invoke-DesktopConfig
Configures desktop-specific settings.

- Removes Edge shortcuts from user and public desktops.
- Downloads SplashtopSOS to desktop.
- Installs Google Chrome via winget (fallback to exe or MSI download).
- Verifies Chrome installation and desktop shortcut.
- Restores Edge shortcut.
- Unpins all taskbar items via file deletion (`$env:APPDATA\...\TaskBar`) and registry removal (`HKCU:\Software\...\Taskband`); restarts explorer.
- Automates setting Chrome as default browser and pinning Chrome/File Explorer using SendKeys.

### Invoke-BloatRemoval
Removes bloatware apps.

- Defines lists of:
  - AppxPackages (e.g., 3DBuilder, Clipchamp, MicrosoftTeams).
  - Winget names (e.g., Microsoft 365, MSN Weather).
  - Winget IDs (e.g., McAfee.wps).
- Removes AppxPackages and provisioned packages using `Remove-AppxPackage` and `Remove-AppxProvisionedPackage`.
- Uninstalls via `winget uninstall`.
- Cleans Start Menu shortcuts (e.g., Adobe offers, HP Documentation) from `C:\ProgramData\Microsoft\Windows\Start Menu\Programs`.

### Invoke-OtherConfigs
Applies miscellaneous configurations.

- Enables Single Label DNS (`HKLM:\SYSTEM\CurrentControlSet\Services\Netlogon\Parameters\AllowSingleLabelDnsDomain=1`).
- Enables Insecure Guest Auth (`HKLM:\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters\AllowInsecureGuestAuth=1`).
- Sets all network profiles to Private using `Set-NetConnectionProfile`.
- Enables Network Discovery and File/Printer Sharing firewall rules.
- Automates disabling Password Protected Sharing via SendKeys.
- Sets Function Discovery services (`fdPHost`, `FDResPub`) to Automatic and starts them.

### Invoke-CommonInstalls
Installs common drivers and features.

- Winget installs:
  - Microsoft Visual C++ 2015-2022 Redistributable (x64).
  - Microsoft .NET Runtime 6.
  - Oracle Java Runtime Environment.
- DISM: Enables XPS Viewer and Printing features.
- Enables SMB1 features (`SMB1Protocol`, `SMB1Protocol-Client`, `SMB1Protocol-Server`).
- Enables .NET Framework 3.5 if not present.
- Downloads and installs .NET Framework 4.8.1 silently using BITS transfer and silent installer.

### Invoke-ComputerProvisioningGUI
Provisions the computer with a unique name and exports to GitHub CSV.

- **Customer Map**: Maps customer names to codes (e.g., "Amy Rowland" = "AR").
- Gathers system info (make, model, serial, type, date).
- GUI for customer selection (dropdown with "Other" for custom names).
- Downloads `computerlist.csv` from GitHub, removes BOM, normalizes headers.
- Generates unique name (e.g., `AR25-01`) by checking existing names.
- Confirms name via GUI (allows custom names with validation: <=15 chars, alphanumeric/hyphen, unique).
- Collects invoice number and tech name (dropdown or custom) via GUI.
- Renames computer using `Rename-Computer`.
- Appends details to CSV and uploads to GitHub using API with retry logic.
- Verifies upload and cleans temp files (`C:\temp\computerlist.csv`, `updated_computerlist.csv`).

### Invoke-AppInstallerGUI
GUI for optional app installs.

- Displays checkboxes for LibreOffice and Adobe Acrobat Reader DC.
- Installs selected apps via `winget install` with silent flags.
- Shows MessageBox for success/failure; logs skips.

### Invoke-OptionalScansSetupGUI
GUI for optional scans setup.

- Checkbox for enabling scans setup.
- Calls **`Setup-ScansShare`** if selected:
  - Creates user "scans" with dynamic password (e.g., `Scanning2025!`).
  - Disables password expiration.
  - Creates `C:\scans` folder, sets NTFS permissions for "scans" user.
  - Shares folder as "scans" with full permissions.
  - Enables SMB1 features.
  - Outputs credentials to `C:\scans\ScansAccount.txt`.
- Logs skips if not selected.

### Invoke-RebootPromptGUI
Prompts for reboot.

- GUI with "Reboot Now" (calls `Restart-Computer -Force`) or "Reboot Later" (continues).
- Displays message about required reboot to apply changes.

## Notes and Usage
- **Dependencies**: Requires internet for downloads (Winget, Splashtop, .NET) and GitHub API calls.
- **GitHub Token**: Hardcoded token (`github_pat_...`) must be secured in production (e.g., use environment variables).
- **GUI and Automation**: Uses `System.Windows.Forms` for GUIs and `SendKeys` for automation—avoid mouse/keyboard input during automation steps.
- **Error Handling**: Console output uses color-coded messages (Green: success, Yellow: warning, Red: error).
- **Customization**:
  - Edit `$customerMap` for customer codes.
  - Modify bloatware lists (`$appXmasterList`, `$wingetNameList`, `$wingetIdList`) for specific apps.
  - Adjust power settings or time server as needed.
- **Testing**: Test in a virtual machine to avoid unintended changes. Verify reboots, registry edits, and file operations.
- **Logging**: Check console output for detailed success/failure logs.
- **Reboot**: Some changes (UCPD, computer rename) require a reboot; script prompts via GUI.

For contributions, bug reports, or feature requests, please refer to the [TCBCTim/BasicPrep repository](https://github.com/TCBCTim/BasicPrep).  
**Last Updated**: September 04, 2025

