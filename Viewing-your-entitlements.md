After completing the steps in [Exporting your entitlements](https://github.com/andshrew/PlayStation-Entitlements/wiki/Exporting-your-entitlements) you will have a JSON text file containing your accounts entitlements.  

You can view this file in any Text Editor, or import it into applications which support parsing JSON.  

This repository contains a simple HTML/JS based parser into which you can load your file.  

# Accessing the Entitlements Parser

A hosted version of the parser is available at: https://andshrew.github.io/PlayStation-Entitlements

Alternatively, download the latest version of `index.html` and then open this file in your web browser:  
https://github.com/andshrew/PlayStation-Entitlements/releases/latest

> Regardless of which option you use, all of the parsing of the data in the file is done locally in your browser.

# Using the Entitlements Parser

Click the `Browse` button and select your entitlements file created after following the [Exporting your entitlements](https://github.com/andshrew/PlayStation-Entitlements/wiki/Exporting-your-entitlements) steps.  
_By default on Windows this will have been saved to your User Profile folder (eg. `C:\Users\username`), and on Linux/MacOS/Unix saved to your Home folder (eg. `/home/username`)._

Your entitlements will be parsed into a table. You can sort the columns, or filter to find a specific item using the search box.  

Clicking on any row will display additional details about that entitlement.  

There are some built in filters:  
| Filter Name | Description |
| --- | --- |
| Subscription | Displays entitlements which have some association with a subscription like PS+ |
| Active | _Mostly_ only displays entitlements from the PS4 onwards

## Example Views

**Entitlements table**
![](https://github.com/user-attachments/assets/1dfd44a2-4a2a-4a32-9ac3-43f452ef92e4)

**Entitlement detail**  
![](https://github.com/user-attachments/assets/03324d9d-6684-411f-b431-2b947e4900a2)

**Entitlement with subscription association**  
![](https://github.com/user-attachments/assets/dfb2c4e9-63c7-4932-a246-bca370bc10b0)


