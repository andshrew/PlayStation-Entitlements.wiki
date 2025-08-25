# Exporting your entitlements

## Authentication

The Sony API which will be queried to download your entitlement data requires authentication. The scripts mimic how the PlayStation App authenticates requests, and this requires some prep work.

1. In your web browser access https://store.playstation.com/ and log in with a PSN account.
2. In the same browser access https://ca.account.sony.com/api/v1/ssocookie<br>
You should see a response with `npsso` followed by a string of letters and numbers. Highlight and copy this value. You will be prompted to paste this into the script. Do not include the "quotes" when pasting the value.<br><img width="709" height="154" alt="image" src="https://github.com/user-attachments/assets/18f87c5f-3ba3-45a8-b094-6f26878f43e0" />

