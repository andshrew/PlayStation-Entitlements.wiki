[ps-store-searcher.pages.dev](https://ps-store-searcher.pages.dev) is a web site for directly querying the PlayStation Store search and content APIs. It can display more technical information than you would typically see on https://store.playstation.com - such as which entitlements are granted when purchasing a particular SKU, or which entitlements are being checked as part of a SKU eligibility check.  

The web site can now import the entitlement data that you have saved using the scripts in this repository, and in turn it will display a badge on search results indicating what content you own. You can also supply your own data if you format it correctly, see [bring your own data](#bring-your-own-data).  

<img width="632" height="163" alt="image" src="https://github.com/user-attachments/assets/81fffb5d-46c4-4728-94bb-c25b73479db6" />

***

# Data Processing and Storage
Entitlement data loaded in to the web site is processed entirely within your browser; it will extract the Entitlement Id, SKU Id, Product Id and an indicator of whether or not the entitlement is tied to a subscription such as PS+ from the file that you load. This is then stored in memory for the duration of your session (ie. until you close the browser tab). You can optionally persist the imported data in your browsers local storage so that it can be automatically loaded each time you visit the web site.

# Usage

## Download entitlement data

Follow the steps in [Exporting your entitlements](https://github.com/andshrew/PlayStation-Entitlements/wiki/Exporting-your-entitlements) to save a JSON file containing your accounts entitlements.

## Import entitlement data

On [ps-store-searcher.pages.dev](https://ps-store-searcher.pages.dev) click the `Import` button.  

Click `Choose File`. Select the JSON file created in the previous step.  

Click `Save imported data in this browser for future sessions` if you want to save your data so that you don't have to import it each time you use the web site.

> Note if you use the `New tab` functionality you will need to use this option to save data, as each tab is considered an individual session and so your entitlement data won't persist between them.

Click `Import`. If the import is successful the dialog will update to display how many entitlements have been imported.  

<img width="602" height="315" alt="image" src="https://github.com/user-attachments/assets/2968abda-9afa-4150-936e-d1954b69a186" />

Click `Close`. Your data is now imported and an `Owned` or `Owned (Sub)` badge will be displayed against content in search results.

The `Import` button now has a green outline to indicate that entitlement data is currently loaded:

<img width="360" height="68" alt="image" src="https://github.com/user-attachments/assets/eb68605a-f57d-4a5c-baf4-a479c544b1ab" />

# Examples

The badge can display in the main search results (matches on Product Id):  

<img width="627" height="510" alt="image" src="https://github.com/user-attachments/assets/3e5ecdfc-d8a8-4486-be35-226f57819e3d" />

It will also display in the entitlements section of a products SKU (matches on Entitlement Id):

<img width="963" height="418" alt="image" src="https://github.com/user-attachments/assets/af4748b8-82c7-4c47-8911-953a6f1fb2ab" />

If a product has Related Products then it will display there too (matches on Product Id):

<img width="931" height="408" alt="image" src="https://github.com/user-attachments/assets/c617d376-a73a-4898-a83e-b863866081c1" />

If something is 'owned' via subscription the badge will indicate this:

<img width="630" height="153" alt="image" src="https://github.com/user-attachments/assets/fa20e09f-a319-46ca-9919-3dabd27de8bb" />

At the moment it doesn't differentiate between the type of subscription (ie. a monthly PS+ Essential game or PS+ Extra Game Catalog game, or non-PS+ subscription such as EA Access). 

# Bring your own data

If you have your own source of entitlement data you can import that in to the site too. The page is looking for a simple JSON formatted file with a minimum of the Entitlement Id.

You should supply the Entitlement Id as `id`; optionally the Product Id as `productId` and SKU Id as `skuId`. The subscription indicator logic is currently looking for `rewardMeta.retentionPolicy` greater than 0 in the data, but again this is optional.

At a minimum you need a JSON file that looks like this:
```
[
    {
        "id": "EB0324-PPSA21703_00-PLUSTRIALTRACKER"
    },
    {
        "id": "EB0324-PPSA21703_00-VAMPIRESURVIVORS"
    },
]
```

If you have a jailbroken PS4 you can extract this information from `entitlements.db` or with a jailbroken PS5 from `entitlement4.db`. This will only include your PS4 and PS5 entitlement data.