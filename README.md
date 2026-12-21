# Hi, I'm Mike 👋

![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white) ![Jamf](https://img.shields.io/badge/Jamf-blue) ![zshell](https://img.shields.io/badge/zshell-green) ![swiftDialog](https://img.shields.io/badge/swiftDialog-orange)

I'm a System Administrator who manages Apple devices and writes a lot of **zsh**. These are the scripts and extension attributes I use day to day, cleaned up so anyone can drop them into their own **Jamf Pro** environment, other management platforms, or even run standalone. 

**Find me on:**
- [MacAdmins Slack](https://www.macadmins.org): BeatleMike
- [Jamf Nation](https://community.jamf.com/members/beatlemike-28406): BeatleMike

---

## Repos

- [Jamf Extension Attributes](#jamf-extension-attributes)
- [Jamf Admin Tools](#jamf-admin-tools)
- [Accounts and Sign-In](#accounts-and-sign-in)
- [User Tools and Maintenance](#user-tools-and-maintenance)
- [Networking and Printing](#networking-and-printing)
- [App Deployment and Removal](#app-deployment-and-removal)
- [Security Agents](#security-agents)

### Jamf Extension Attributes

| | Repo | What it does |
|:-:|------|--------------|
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-AD-or-PSSO-Health/main/AD%20PSSO%20Health%20EA%20Icon.png" width="40"> | [Jamf EA AD or PSSO Health](https://github.com/beatlemike/Jamf-EA-AD-or-PSSO-Health) | Returns Active Directory bind health or Platform SSO registration status. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-Active-Directory-OU/main/AD%20OU%20EA%20Icon.png" width="40"> | [Jamf EA Active Directory OU](https://github.com/beatlemike/Jamf-EA-Active-Directory-OU) | Returns the Active Directory OU path for a bound Mac computer. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Adobe-Creative-Cloud/main/Adobe%20CC%20EA%20Icon.png" width="40"> | [Jamf EA for Adobe Creative Cloud](https://github.com/beatlemike/Jamf-EA-for-Adobe-Creative-Cloud) | Reports Adobe Shared Device License status and Self Service panel status. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Geolocation/main/Geolocation%20EA%20Icon.png" width="40"> | [Jamf EA for Geolocation](https://github.com/beatlemike/Jamf-EA-for-Geolocation) | Reports the city, region and country of a Mac computer's public IP address. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Google-Drive/main/Google%20Drive%20Mirroring%20EA%20Icon.png" width="40"> | [Jamf EA for Google Drive](https://github.com/beatlemike/Jamf-EA-for-Google-Drive) | Reports whether Google Drive is set to Mirror or On Demand mode. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Hidden-AI-Apps/main/Hidden%20AI%20Apps%20EA%20Icon.png" width="40"> | [Jamf EA for Hidden AI Apps](https://github.com/beatlemike/Jamf-EA-for-Hidden-AI-Apps) | Reports apps hidden in users' AI tool folders, with each app's bundle ID and signing Team ID. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Initial-OS-Install-Date/main/Jamf%20EA%20Scripts%20Icon.png" width="40"> | [Jamf EA for Initial OS Install Date](https://github.com/beatlemike/Jamf-EA-for-Initial-OS-Install-Date) | Reports the date macOS was first set up on a Mac computer. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Internet-Accounts/main/Internet%20Accounts%20EA%20Icon.png" width="40"> | [Jamf EA for Internet Accounts](https://github.com/beatlemike/Jamf-EA-for-Internet-Accounts) | Reports the Internet Accounts set up for each local user. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Jamf-Self-Service-Plus/main/Jamf%20EA%20Scripts%20Icon.png" width="40"> | [Jamf EA for Jamf Self Service Plus](https://github.com/beatlemike/Jamf-EA-for-Jamf-Self-Service-Plus) | Reports the last 5 reasons users gave when elevating to admin in Self Service+. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Java-Vendor/main/Java%20Vendor%20EA%20Icon.png" width="40"> | [Jamf EA for Java Vendor](https://github.com/beatlemike/Jamf-EA-for-Java-Vendor) | Reports the vendor of every installed Java JDK. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Java-Version/main/Java%20Version%20EA%20Icon.png" width="40"> | [Jamf EA for Java Version](https://github.com/beatlemike/Jamf-EA-for-Java-Version) | Reports every installed Java version and its vendor. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Local-Admin-Users/main/Local%20Admins%20EA%20Icon.png" width="40"> | [Jamf EA for Local Admin Users](https://github.com/beatlemike/Jamf-EA-for-Local-Admin-Users) | Reports which local accounts have admin rights. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Maximum-OS/main/Maximum%20OS%20EA%20Icon.png" width="40"> | [Jamf EA for Maximum OS](https://github.com/beatlemike/Jamf-EA-for-Maximum-OS) | Reports the newest macOS a Mac computer supports and how far behind it is, using SOFA. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Microsoft-Serializer/main/Serializer%20Version%20EA%20Icon.png" width="40"> | [Jamf EA for Microsoft Serializer](https://github.com/beatlemike/Jamf-EA-for-Microsoft-Serializer) | Reports which Microsoft Office Volume License Serializer is installed. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-NetBIOS-and-SMB1/main/NetBIOS%20SMB1%20EA%20Icon.png" width="40"> | [Jamf EA for NetBIOS and SMB1](https://github.com/beatlemike/Jamf-EA-for-NetBIOS-and-SMB1) | Reports whether NetBIOS and SMB1 are disabled. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Rapid7/main/Rapid7%20EA%20Icon.png" width="40"> | [Jamf EA for Rapid7](https://github.com/beatlemike/Jamf-EA-for-Rapid7) | Reports the Rapid7 Insight Agent version and its last collection time. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-SAP-Privileges/main/Jamf%20EA%20Scripts%20Icon.png" width="40"> | [Jamf EA for SAP Privileges](https://github.com/beatlemike/Jamf-EA-for-SAP-Privileges) | Reports SAP Privileges extension status and the last 5 elevation reasons. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Siri/main/Is%20Siri%20Disabled%20Icon.png" width="40"> | [Jamf EA for Siri](https://github.com/beatlemike/Jamf-EA-for-Siri) | Reports whether Siri is enabled for the logged-in user. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Software-Update-Status/main/Software%20Update%20Status%20EA%20Icon.png" width="40"> | [Jamf EA for Software Update Status](https://github.com/beatlemike/Jamf-EA-for-Software-Update-Status) | Reports queued macOS updates and the active DDM update deadline. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-TeamViewer-Host/main/TeamViewer%20Host%20Assignment%20EA%20Icon.png" width="40"> | [Jamf EA for TeamViewer Host](https://github.com/beatlemike/Jamf-EA-for-TeamViewer-Host) | Reports whether TeamViewer Host has been assigned to an account. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Unlock-with-TouchID/main/TouchID%20Unlock%20EA%20Icon.png" width="40"> | [Jamf EA for Unlock with TouchID](https://github.com/beatlemike/Jamf-EA-for-Unlock-with-TouchID) | Reports which users have Touch ID unlock turned on. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Unlock-with-Watch/main/Apple%20Watch%20Unlock%20EA%20Icon.png" width="40"> | [Jamf EA for Unlock with Watch](https://github.com/beatlemike/Jamf-EA-for-Unlock-with-Watch) | Reports which users have Apple Watch auto-unlock turned on. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-EA-for-Wi-Fi-Network-Service-State/main/WiFi%20Service%20State%20EA%20Icon.png" width="40"> | [Jamf EA for Wi-Fi Network Service State](https://github.com/beatlemike/Jamf-EA-for-Wi-Fi-Network-Service-State) | Reports whether the Wi-Fi network service is enabled, disabled or missing. |

### Jamf Admin Tools

| | Repo | What it does |
|:-:|------|--------------|
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-App-Installers-Cleanup/main/Clear%20App%20Installer%20Cache%20Icon.png" width="40"> | [Jamf App Installers Cleanup](https://github.com/beatlemike/Jamf-App-Installers-Cleanup) | Clears stuck Jamf App Installers and flushes MDM commands so installs start fresh. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Clear-Failed-MDM-Commands/main/Clear%20Failed%20MDM%20Commands%20Icon.png" width="40"> | [Jamf Clear Failed MDM Commands](https://github.com/beatlemike/Jamf-Clear-Failed-MDM-Commands) | Clears a Mac computer's failed MDM commands so Jamf Pro can re-push them. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-CSV-Device-Removal/main/Jamf%20Device%20Removal%20Icon.png" width="40"> | [Jamf CSV Device Removal](https://github.com/beatlemike/Jamf-CSV-Device-Removal) | Deletes computer and mobile device records from Jamf Pro using a CSV of serial numbers. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Flush-Policy-Logs/main/Flush%20Policy%20Logs%20Icon.png" width="40"> | [Jamf Flush Policy Logs](https://github.com/beatlemike/Jamf-Flush-Policy-Logs) | Flushes a policy's logs so computers run it again at their next check-in. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Policy-Deferral/main/Policy%20Deferral%20Icon.png" width="40"> | [Jamf Policy Deferral](https://github.com/beatlemike/Jamf-Policy-Deferral) | Lets users defer a Jamf policy a set number of times before it runs anyway. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Profile-Custom-Schema/main/Jamf%20Profile%20Schema%20Icon.png" width="40"> | [Jamf Profile Custom Schema](https://github.com/beatlemike/Jamf-Profile-Custom-Schema) | Custom schemas that turn preference domains into native Jamf Pro settings UIs. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Scheduled-Launch-Daemon/main/Scheduled%20Launch%20Daemon%20Icon.png" width="40"> | [Jamf Scheduled Launch Daemon](https://github.com/beatlemike/Jamf-Scheduled-Launch-Daemon) | Installs a Launch Daemon that runs a Jamf policy trigger on an interval. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Send-Blank-Push/main/Send%20Blank%20Push%20Icon.png" width="40"> | [Jamf Send Blank Push](https://github.com/beatlemike/Jamf-Send-Blank-Push) | Sends a Blank Push to every MDM-capable computer in Jamf Pro. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Set-Recovery-Lock-Password/main/Recovery%20Lock%20Password%20Icon.png" width="40"> | [Jamf Set Recovery Lock Password](https://github.com/beatlemike/Jamf-Set-Recovery-Lock-Password) | Generates a 28-digit Recovery Lock password and sets it through the Jamf Pro API. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Site-Chooser/main/Jamf%20Site%20Chooser%20Icon.png" width="40"> | [Jamf Site Chooser](https://github.com/beatlemike/Jamf-Site-Chooser) | Lets a user or tech pick a Jamf Pro Site from a swiftDialog list and moves the computer to it. |
| <img src="https://raw.githubusercontent.com/beatlemike/Refresh-MDM-Enrollment/main/Refresh%20MDM%20Icon.png" width="40"> | [Refresh MDM Enrollment](https://github.com/beatlemike/Refresh-MDM-Enrollment) | Refreshes the MDM profile certificate and prompts to approve a pending enrollment. |
| <img src="https://raw.githubusercontent.com/beatlemike/SOFA-Software-Update/main/Install%20macOS%20Update%20Icon.png" width="40"> | [SOFA Software Update](https://github.com/beatlemike/SOFA-Software-Update) | Compares macOS against the SOFA feed and creates a Jamf Pro managed software update. |

### Accounts and Sign-In

| | Repo | What it does |
|:-:|------|--------------|
| <img src="https://raw.githubusercontent.com/beatlemike/AD-Scripts/main/Rebind%20Active%20Directory%20Icon.png" width="40"> | [AD Scripts](https://github.com/beatlemike/AD-Scripts) | Binds, unbinds or rebinds a Mac computer to Active Directory, silently or with swiftDialog. |
| <img src="https://raw.githubusercontent.com/beatlemike/Add-Current-User-to-Sudoers/main/Add%20User%20to%20Sudoers%20Icon.png" width="40"> | [Add Current User to Sudoers](https://github.com/beatlemike/Add-Current-User-to-Sudoers) | Adds the logged-in user to sudoers with its own file in /etc/sudoers.d. |
| <img src="https://raw.githubusercontent.com/beatlemike/Change-User-Account-Password/main/Jamf%20MDM%20Password%20Reset%20Icon.png" width="40"> | [Change User Account Password](https://github.com/beatlemike/Change-User-Account-Password) | Audits local admin accounts and resets their passwords through Jamf Pro. |
| <img src="https://raw.githubusercontent.com/beatlemike/Cisco-Duo-Desktop/main/Cisco%20Duo%20Desktop%20Icon.png" width="40"> | [Cisco Duo Desktop](https://github.com/beatlemike/Cisco-Duo-Desktop) | Configures, uninstalls and grants privacy permissions to Cisco Duo Desktop. |
| <img src="https://raw.githubusercontent.com/beatlemike/Collect-Login-Logs/main/Collect%20FV%20PSSO%20Logs%20Icon.png" width="40"> | [Collect Login Logs](https://github.com/beatlemike/Collect-Login-Logs) | Zips up FileVault and Platform SSO logs for troubleshooting login issues. |
| <img src="https://raw.githubusercontent.com/beatlemike/Delete-Keychain-for-Current-User/main/Delete%20Keychain%20Icon.png" width="40"> | [Delete Keychain for Current User](https://github.com/beatlemike/Delete-Keychain-for-Current-User) | Deletes the logged-in user's keychains so macOS builds fresh ones at next login. |
| <img src="https://raw.githubusercontent.com/beatlemike/Demote-Admin-User/main/Demote%20Admin%20User%20Icon.png" width="40"> | [Demote Admin User](https://github.com/beatlemike/Demote-Admin-User) | Demotes the logged-in user from admin to standard at login. |
| <img src="https://raw.githubusercontent.com/beatlemike/Enable-PSSO-Autofill-Extensions/main/Enable%20PSSO%20Autofill%20Icon.png" width="40"> | [Enable PSSO Autofill Extensions](https://github.com/beatlemike/Enable-PSSO-Autofill-Extensions) | Enables the Entra Platform SSO and Autofill extensions for Company Portal. |
| <img src="https://raw.githubusercontent.com/beatlemike/Escrow-Bootstrap-Token/main/Bootstrap%20Token%20Escrow%20Icon.png" width="40"> | [Escrow Bootstrap Token](https://github.com/beatlemike/Escrow-Bootstrap-Token) | Prompts for local admin credentials to force a Bootstrap Token escrow to Jamf Pro. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Delete-Inactive-Users/main/Delete%20Inactive%20Users%20Icon.png" width="40"> | [Jamf Delete Inactive Users](https://github.com/beatlemike/Jamf-Delete-Inactive-Users) | Deletes local accounts that haven't logged in for a set number of days. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Update-FileVault-Password/main/Update%20FileVault%20Password%20Icon.png" width="40"> | [Jamf Update FileVault Password](https://github.com/beatlemike/Jamf-Update-FileVault-Password) | Prompts the user to sync their FileVault password with their new login password. |
| <img src="https://raw.githubusercontent.com/beatlemike/PSSO-Registration-Prompt/main/PSSO%20Registration%20Prompt%20Icon.png" width="40"> | [PSSO Registration Prompt](https://github.com/beatlemike/PSSO-Registration-Prompt) | Restarts AppSSOAgent to bring back the Platform SSO registration prompt. |
| <img src="https://raw.githubusercontent.com/beatlemike/PSSO-Reminder-Dialog/main/PSSO%20Reminder%20Dialog%20Icon.png" width="40"> | [PSSO Reminder Dialog](https://github.com/beatlemike/PSSO-Reminder-Dialog) | Reminds users to finish Platform SSO registration with a swiftDialog prompt. |

### User Tools and Maintenance

| | Repo | What it does |
|:-:|------|--------------|
| <img src="https://raw.githubusercontent.com/beatlemike/Apple-Intelligence-Asset-Removal/main/Apple%20Intelligence%20Removal%20Icon.png" width="40"> | [Apple Intelligence Asset Removal](https://github.com/beatlemike/Apple-Intelligence-Asset-Removal) | Reports on, removes and blocks re-download of Apple Intelligence model assets. |
| <img src="https://raw.githubusercontent.com/beatlemike/Caffeination-Dialog/main/Caffeinate%20Icon.png" width="40"> | [Caffeination Dialog](https://github.com/beatlemike/Caffeination-Dialog) | Keeps a Mac computer awake for 1 to 120 minutes, picked from a swiftDialog prompt. |
| <img src="https://raw.githubusercontent.com/beatlemike/Computer-Status/main/Computer%20Status%20Report%20Icon.png" width="40"> | [Computer Status](https://github.com/beatlemike/Computer-Status) | Builds a local HTML status report for desktop techs. |
| <img src="https://raw.githubusercontent.com/beatlemike/Delete-Browser-Data/main/Delete%20Browser%20Data%20Icon.png" width="40"> | [Delete Browser Data](https://github.com/beatlemike/Delete-Browser-Data) | Clears cache, history and cookies from installed browsers. |
| <img src="https://raw.githubusercontent.com/beatlemike/Disk-Usage-Report/main/Disk%20Usage%20Icon.png" width="40"> | [Disk Usage Report](https://github.com/beatlemike/Disk-Usage-Report) | Finds the 50 largest items on the disk and saves them in an HTML report. |
| <img src="https://raw.githubusercontent.com/beatlemike/Display-Sleep-Defaults/main/Display%20Sleep%20Defaults%20Icon.png" width="40"> | [Display Sleep Defaults](https://github.com/beatlemike/Display-Sleep-Defaults) | Sets the display sleep timers for battery and power adapter. |
| <img src="https://raw.githubusercontent.com/beatlemike/Jamf-Renaming/main/Name%20Computer%20Icon.png" width="40"> | [Jamf Renaming](https://github.com/beatlemike/Jamf-Renaming) | Renames a Mac computer from its Jamf Pro record (AD account or asset tag). |
| <img src="https://raw.githubusercontent.com/beatlemike/Maintenance-Optimization/main/macOS%20Maintenance%20Icon.png" width="40"> | [Maintenance Optimization](https://github.com/beatlemike/Maintenance-Optimization) | Lets users pick and run maintenance tasks from a swiftDialog checklist, an OnyX replacement. |
| <img src="https://raw.githubusercontent.com/beatlemike/Name-Computer/main/Name%20Computer%20Icon.png" width="40"> | [Name Computer](https://github.com/beatlemike/Name-Computer) | Prompts for a computer name and sets it. |
| <img src="https://raw.githubusercontent.com/beatlemike/swiftDialog-Notifications/main/swiftDialog%20Notifications%20Icon.png" width="40"> | [swiftDialog Notifications](https://github.com/beatlemike/swiftDialog-Notifications) | Shows native notifications through swiftDialog, with optional buttons. |
| <img src="https://raw.githubusercontent.com/beatlemike/Upgrade-Diagnostic/main/macOS%20Upgrade%20Diagnostic%20Icon.png" width="40"> | [Upgrade Diagnostic](https://github.com/beatlemike/Upgrade-Diagnostic) | Collects pre-flight info before a major macOS upgrade. |

### Networking and Printing

| | Repo | What it does |
|:-:|------|--------------|
| <img src="https://raw.githubusercontent.com/beatlemike/Collect-Printer-Logs/main/Collect%20Printer%20Logs%20Icon.png" width="40"> | [Collect Printer Logs](https://github.com/beatlemike/Collect-Printer-Logs) | Zips up printer logs, CUPS config and printer status for troubleshooting. |
| <img src="https://raw.githubusercontent.com/beatlemike/Modify-CUPS-Printer-Permissions/main/Repair%20Print%20Permissions%20Icon.png" width="40"> | [Modify CUPS Printer Permissions](https://github.com/beatlemike/Modify-CUPS-Printer-Permissions) | Restores cupsd.conf from system defaults. |
| <img src="https://raw.githubusercontent.com/beatlemike/NetBIOS-and-SMB1-Remediation/main/NetBIOS%20SMB1%20Remediation%20Icon.png" width="40"> | [NetBIOS and SMB1 Remediation](https://github.com/beatlemike/NetBIOS-and-SMB1-Remediation) | Disables NetBIOS and SMB1 for the SMB client and server. |
| <img src="https://raw.githubusercontent.com/beatlemike/Wi-Fi/main/WiFi%20Scripts%20Icon.png" width="40"> | [Wi-Fi](https://github.com/beatlemike/Wi-Fi) | Turns off Wi-Fi, disables the Wi-Fi service and removes it from Control Center. |

### App Deployment and Removal

| | Repo | What it does |
|:-:|------|--------------|
| <img src="https://raw.githubusercontent.com/beatlemike/Adobe-Acrobat-Uninstaller/main/Uninstall%20Acrobat%20Icon.png" width="40"> | [Adobe Acrobat Uninstaller](https://github.com/beatlemike/Adobe-Acrobat-Uninstaller) | Uninstalls Adobe Acrobat with Adobe's RemoverTool, then cleans up what's left. |
| <img src="https://raw.githubusercontent.com/beatlemike/Adobe-Creative-Cloud-Scripts/main/Adobe%20CC%20Scripts%20Icon.png" width="40"> | [Adobe Creative Cloud Scripts](https://github.com/beatlemike/Adobe-Creative-Cloud-Scripts) | Deploys, licenses and maintains Adobe Creative Cloud. |
| <img src="https://raw.githubusercontent.com/beatlemike/Adobe-RUM/main/Adobe%20RUM%20via%20swiftDialog%20Icon.png" width="40"> | [Adobe RUM](https://github.com/beatlemike/Adobe-RUM) | Checks for Adobe app updates with Remote Update Manager and installs them from a swiftDialog prompt. |
| <img src="https://raw.githubusercontent.com/beatlemike/Rave-AppArmor-Desktop-Notifications/main/Rave%20AppArmor%20Notifications%20Icon.png" width="40"> | [Rave AppArmor Desktop Notifications](https://github.com/beatlemike/Rave-AppArmor-Desktop-Notifications) | Pre and post install scripts for the RAVE AppArmor Desktop Notifications package. |
| <img src="https://raw.githubusercontent.com/beatlemike/Redsky-MyE911/main/RedSky%20MyE911%20Icon.png" width="40"> | [Redsky MyE911](https://github.com/beatlemike/Redsky-MyE911) | Installs and removes RedSky MyE911 alongside Cisco Jabber. |
| <img src="https://raw.githubusercontent.com/beatlemike/TeamViewer-Host-Assignment/main/Configure%20TeamViewer%20Host%20Assignment%20Icon.png" width="40"> | [TeamViewer Host Assignment](https://github.com/beatlemike/TeamViewer-Host-Assignment) | Assigns TeamViewer Host and sets the custom black screen image. |
| <img src="https://raw.githubusercontent.com/beatlemike/TechSmith-Scripts/main/TechSmith%20Design%20Apps%20Scripts%20Icon.png" width="40"> | [TechSmith Scripts](https://github.com/beatlemike/TechSmith-Scripts) | Removes old Camtasia and Snagit, installs the license key and sets enterprise preferences. |
| <img src="https://raw.githubusercontent.com/beatlemike/Uninstall-Applications/main/Uninstall%20Applications%20Icon.png" width="40"> | [Uninstall Applications](https://github.com/beatlemike/Uninstall-Applications) | Lets users pick and remove installed apps from a swiftDialog list. |
| <img src="https://raw.githubusercontent.com/beatlemike/Uninstall-Maxon-Cinema-4D/main/Uninstall%20Cinema%204D%20Icon.png" width="40"> | [Uninstall Maxon Cinema 4D](https://github.com/beatlemike/Uninstall-Maxon-Cinema-4D) | Removes Cinema 4D and all its Maxon support files. |
| <img src="https://raw.githubusercontent.com/beatlemike/Uninstall-SAP-Privileges/main/Uninstall%20SAP%20Privileges%20Icon.png" width="40"> | [Uninstall SAP Privileges](https://github.com/beatlemike/Uninstall-SAP-Privileges) | Fully removes SAP Privileges and all its files. |

### Security Agents

| | Repo | What it does |
|:-:|------|--------------|
| <img src="https://raw.githubusercontent.com/beatlemike/Crowdstrike-Scripts/main/CrowdStrike%20Scripts%20Icon.png" width="40"> | [Crowdstrike Scripts](https://github.com/beatlemike/Crowdstrike-Scripts) | Installs, uninstalls and reports on CrowdStrike Falcon. |
| <img src="https://raw.githubusercontent.com/beatlemike/Rapid7-Scripts/main/Rapid7%20Scripts%20Icon.png" width="40"> | [Rapid7 Scripts](https://github.com/beatlemike/Rapid7-Scripts) | Configures and removes the Rapid7 Insight Agent. |
| <img src="https://raw.githubusercontent.com/beatlemike/Trellix-Scripts/main/Trellix%20Scripts%20Icon.png" width="40"> | [Trellix Scripts](https://github.com/beatlemike/Trellix-Scripts) | Installs and removes Trellix (formerly McAfee) components. |
| <img src="https://raw.githubusercontent.com/beatlemike/Uninstall-Microsoft-Defender/main/Defender%20Uninstall%20Icon.png" width="40"> | [Uninstall Microsoft Defender](https://github.com/beatlemike/Uninstall-Microsoft-Defender) | Silently removes Microsoft Defender and reports anything left behind. |
