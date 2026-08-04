# 📧 Bulk External Contacts Manager for Exchange Online

[![PowerShell](https://docs.microsoft.com/en-us/powershell/)
[![Exchange Online](https://learn.microsoft.com/en-us/powershell/exchange/exchange-online-powershell-v2)

A comprehensive, production-ready guide and updated PowerShell commands for managing Mail Contacts in bulk within Microsoft 365 / Exchange Online.

---

## 📌 Features
* 📥 **Bulk Import:** Create external contacts and set First/Last name attributes from CSV.
* ✏️ **Bulk Modify:** Update existing contact details (e.g., DisplayName).
* 👁️ **GAL Visibility Management:** Hide individual or all mail contacts from the Global Address List (GAL).

---

## ⚙️ Modern Prerequisites & Connection

> ⚠️ **Important:** Basic authentication (`https://outlook.office365.com/powershell-liveid/`) has been completely deprecated by Microsoft. Always use the **Exchange Online PowerShell V3 (EXO V3)** module.

### Connect via Exchange Online V3 Module
```powershell
# Install Exchange Online V3 module (Run once as Administrator)
Install-Module -Name ExchangeOnlineManagement -AllowClobber -Force

# Connect to Exchange Online
Connect-ExchangeOnline -UserPrincipalName admin@yourdomain.com
```

---

## 🚀 Updated Usage Guide

### 1. Bulk Import External Contacts

1. Prepare a CSV file named `ExternalContacts.csv` with mandatory headers:
   ```csv
   ExternalEmailAddress,Name,FirstName,LastName
   user1@external.com,John Doe,John,Doe
   user2@external.com,Jane Smith,Jane,Smith
   ```

2. Run the updated import command (uses `New-MailContact` and `Set-Contact` together):
   ```powershell
   Import-Csv .\ExternalContacts.csv | ForEach-Object {
       # Step 1: Create Mail Contact
       New-MailContact -Name $_.Name -DisplayName $_.Name -ExternalEmailAddress $_.ExternalEmailAddress
       
       # Step 2: Set First Name & Last Name Attributes
       Set-Contact -Identity $_.ExternalEmailAddress -FirstName $_.FirstName -LastName $_.LastName
   }
   ```

---

### 2. Bulk Modify Existing Contacts

1. Prepare a CSV file (e.g., `Acontact.csv`) with required headers:
   ```csv
   Identity,DisplayName
   john.doe@external.com,John Doe (Vendor)
   jane.smith@external.com,Jane Smith (Consultant)
   ```

2. Run the update command:
   ```powershell
   Import-Csv C:\Users\munia\Desktop\Acontact.csv | ForEach-Object {
       Set-MailContact -Identity $_.Identity -DisplayName $_.DisplayName
   }
   ```

---

### 3. Hide Contacts from Shared Address Book (GAL)

* **Hide a specific contact:**
  ```powershell
  Set-MailContact -Identity "Pilar Pinilla" -HiddenFromAddressListsEnabled $true
  ```

* **Hide ALL external mail contacts (Optimized):**
  ```powershell
  Get-MailContact -ResultSize Unlimited | Set-MailContact -HiddenFromAddressListsEnabled $true
  ```

---

## 📚 Official Microsoft Documentation & References

* 🔗 [Connect to Exchange Online PowerShell (EXO V3)](https://learn.microsoft.com/en-us/powershell/exchange/connect-to-exchange-online-powershell)
* 🔗 [New-MailContact Cmdlet Reference](https://learn.microsoft.com/en-us/powershell/module/exchange/new-mailcontact)
* 🔗 [Set-Contact Cmdlet Reference](https://learn.microsoft.com/en-us/powershell/module/exchange/set-contact)
* 🔗 [Set-MailContact Cmdlet Reference](https://learn.microsoft.com/en-us/powershell/module/exchange/set-mailcontact)
* 🔗 [Bulk import external contacts to Exchange Online](https://learn.microsoft.com/en-us/microsoft-365/compliance/bulk-import-external-contacts)
