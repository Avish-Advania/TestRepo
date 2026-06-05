# World Cup Sweepstake – Deployment Guide

## Overview

This document outlines the deployment process for the World Cup Sweepstake solution, including:

- Uploading and deploying the SPFx package
- Running the provisioning PowerShell script
- Verifying permissions and settings
- Manual fixes and validation checks after deployment

---

# 1. Create the Target Site Collection

1. Navigate to SharePoint Admin Centre
2. Go to **Active Sites**
3. Select **Create**
4. Create a new Team Site
5. Configure:
   - Site Name
   - Site URL
   - Site Owner
6. Create the site
7. Open the site and confirm Full Control access

Example site URL:
```text
https://contentandcodedev.sharepoint.com/sites/Avish-Sweepstakes
```

---

# 2. Upload the SPFx Package to the Tenant App Catalogue

## Upload Package

1. Navigate to the Tenant App Catalogue:
```text
https://contentandcodedev.sharepoint.com/sites/appcatalog
```

2. Open:
```text
Apps for SharePoint
```

3. Upload the generated `.sppkg` file

4. When prompted:
   - Select **Deploy**
   - Enable:
     ```text
     Make this solution available to all sites
     ```
     if required

---

# 3. Add the App to the Target Site Collection

1. Open the target sweepstake site
2. Navigate to:
```text
Settings → Site Contents
```

3. Select:
```text
Add an App
```

4. Select the deployed World Cup Sweepstake app

5. Confirm the app appears under Site Contents

---

# 4. Run the Provisioning Script

## Purpose

The provisioning script creates and configures:

- Participants list
- Admins list
- DrawAudit list
- Countries list
- Matches list

The script also:
- Creates required fields
- Seeds admin data
- Seeds countries data
- Seeds match fixture data

The script is idempotent and safe to re-run.

---

## PowerShell Requirements

Install PnP PowerShell:
```powershell
Install-Module PnP.PowerShell -Scope CurrentUser
```

---

## Run the Script

Open PowerShell and navigate to the provisioning folder:

```powershell
cd C:\projects\Advania.WorldCupSweepstake\provisioning
```

Run the provisioning script:

```powershell
.\Provision-SweepstakeLists.ps1 `
    -SiteUrl   "https://contentandcodedev.sharepoint.com/sites/Avish-Sweepstakes" `
    -ClientId  "45e3e021-72e5-4570-b6ff-a8cf78d40f18" `
    -AdminEmail "CCDEV3@contentandcodedev.onmicrosoft.com"
```

---

# 5. Expected Script Behaviour

During execution the script will:

- Connect to the SharePoint site
- Create missing lists
- Create missing fields
- Insert seed data
- Skip existing items if already present

Example output:
```text
[CREATE] List: Participants
[CREATE] Field: OID (OID)
[SKIP] Field already exists: Email
```

Successful completion:
```text
Done. All lists provisioned.
```

---

# 6. Permission Checks

After deployment, verify list permissions and advanced settings.

For each list:

- Participants
- Admins
- DrawAudit
- Countries
- Matches

Navigate to:
```text
List Settings → Advanced Settings
```

Verify:

## Item-Level Permissions

Read access:
```text
Read all items
```

Create and Edit access:
```text
Create items and edit items that were created by the user
```

---

## Attachments

Verify attachments are disabled if not required.

---

## Comments

Verify comments are disabled if not required.

---

## Folder Creation

Verify folders are disabled if not required.

---

## Search Visibility

Verify lists appear correctly in search if required.

---

# 7. Settings Checks

Validate the following after deployment.

## Lists Exist

Confirm the following lists were created:

- Participants
- Admins
- DrawAudit
- Countries
- Matches

---

## Data Validation

## Admins List
Confirm the admin seed row exists:
```text
CCDEV3@contentandcodedev.onmicrosoft.com
```

---

## Countries List
Confirm country records were created successfully.

---

## Matches List
Confirm match fixtures were created successfully.

---

## App Deployment

Confirm:
- App exists in Site Contents
- Web part loads successfully
- No missing API or permission errors occur

---

# 8. Manual Fixes After Deployment

## Internal SharePoint Column Names

SharePoint may occasionally alter internal field names during provisioning.

Example error:
```text
Column 'ISO2' does not exist
```

This can occur even if the display name appears correctly.

---

## Validate Internal Field Names

Run:

```powershell
Get-PnPField -List "Countries" | Select Title, InternalName
```

Verify internal names match expected values.

---

## Fix Option 1 – Recreate the List

If internal names are incorrect:

1. Delete the affected list
2. Re-run the provisioning script

---

## Fix Option 2 – Update Script Field References

If SharePoint renamed a field internally:

Example:
```text
ISO2 → ISO2_0
```

Update script references to use the actual internal name.

---

# 9. Re-running the Script

The script is safe to re-run.

Existing:
- Lists
- Fields
- Seed data

will be skipped automatically where already present.

---

# 10. Deployment Validation Checklist

- [ ] Site collection created
- [ ] SPFx package uploaded
- [ ] App deployed to tenant app catalogue
- [ ] App added to target site
- [ ] Provisioning script executed successfully
- [ ] Lists created successfully
- [ ] Countries data seeded
- [ ] Matches data seeded
- [ ] Admin seed row created
- [ ] Permissions validated
- [ ] Advanced settings validated
- [ ] Web part loads successfully

---
