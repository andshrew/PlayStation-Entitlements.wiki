# Authentication

The Sony API which will be queried to download your entitlement data requires authentication. The scripts mimic how the PlayStation App authenticates requests, and this requires some prep work.

1. In your web browser access https://store.playstation.com/ and log in with a PSN account.
2. In the same browser access https://ca.account.sony.com/api/v1/ssocookie<br>
You should see a response with `npsso` followed by a string of letters and numbers. Highlight and copy this value. You will be prompted to paste this into the script. Do not include the "quotes" when pasting the value.<br><img width="709" height="154" alt="image" src="https://github.com/user-attachments/assets/18f87c5f-3ba3-45a8-b094-6f26878f43e0" />

# Run the downloader script

The script is going to make requests to the Sony API and save the JSON responses into a file.

## Bash (Linux, MacOS, Unix)

> The script is tested against Bash and requires both [curl](https://curl.se) for submitting web requests, and [jq](https://jqlang.org) for processing the JSON data response. If jq is not installed on your system see https://jqlang.org/download/ for installation instructions.  

1. Download the latest version of `psn-entitlements.sh`:  
https://github.com/andshrew/PlayStation-Entitlements/releases/latest

2. Mark the downloaded file as executable:  
`chmod +x psn-entitlements.sh`

3. Run the script:  
`./psn-entitlements.sh`<br><img width="859" height="563" alt="image" src="https://github.com/user-attachments/assets/cff80710-a7a7-4ca9-b177-764c4c7f27a0" />

## PowerShell (Windows, Linux, MacOS)

> The script is tested against Windows PowerShell (included with Windows) and PowerShell (available for download from https://github.com/PowerShell/PowerShell)

1. Download the latest version of `psn-entitlements.ps1`:  
https://github.com/andshrew/PlayStation-Entitlements/releases/latest

2. Run `powershell.exe` (Windows PowerShell) or `pwsh` (PowerShell). Navigate to the folder where you downloaded the script.

3. **_Windows Only_**  
Most default configurations of PowerShell restrict running of scripts under Windows. You can enable the execution of all scripts for the current session by running command:  
`Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process`

4. Run the script:  
`.\psn-entitlements.ps1`<br><img width="859" height="563" alt="image" src="https://github.com/user-attachments/assets/7d214155-3aef-4410-b504-d7c16ee502a4" />

# Export Complete

You should now have a file containing your entitlement data.  

By default on Windows this will have been saved to your User Profile folder (eg. `C:\Users\username`), and on Linux/MacOS/Unix saved to your Home folder (eg. `/home/username`).

You can view the contents in any Text Editor, or import in to software which supports parsing JSON data.  

<img width="758" height="530" alt="image" src="https://github.com/user-attachments/assets/d2e7263c-5700-4f47-8eea-9dc87cb4e29e" />

A simple HTML/JavaScript based parser is included in this repository. You can access a hosted version of it on GitHub pages:  
https://andshrew.github.io/PlayStation-Entitlements

Alternatively, download the latest version of `index.html`:  
https://github.com/andshrew/PlayStation-Entitlements/releases/latest

This file can be opened directly in your browser.  

See [Viewing your entitlements](https://github.com/andshrew/PlayStation-Entitlements/wiki/Viewing-your-entitlements) for further details.


