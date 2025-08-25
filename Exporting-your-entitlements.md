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
`./psn-entitlements.sh`
<img width="859" height="563" alt="image" src="https://github.com/user-attachments/assets/cff80710-a7a7-4ca9-b177-764c4c7f27a0" />


