# Troubleshooting Azure Storage Permissions with the Azure CLI

A hands-on walkthrough demonstrating how to diagnose a missing Azure Storage **data-plane** role, apply **least-privilege RBAC** at the **container scope**, and verify access boundaries using the Azure CLI in PowerShell.

---

## What is the Goal?

Think of a **delivery robot** (a deployment service principal) trying to put website files into a warehouse (an Azure Storage Account) with **two rooms**:

- **`site-release`** → Website room (**allowed**)
- **`release-audit`** → Secret room (**NOT allowed**)

Right now, the robot can **see** the warehouse from outside (`Reader`), but **cannot** drop files inside.

### Goal in 3 Simple Steps

1. **Give the robot a key** — only for the **Website room (`site-release`)**, so it can read, write, and delete files there.
2. **Test both rooms** — upload works in **`site-release`**, and **`release-audit`** still says "No Access" (proving you didn't grant too much power).
3. **Grab the prize** — download **`release-approved.txt`** from **`site-release`**, open it, and submit the flag inside.

---

## Target Architecture

```text
Azure Subscription (cybr-lab-pool-03)
└── Resource Group: lab-cmycrupi000oiog0959c32pyc-release-access
    │   (Deployment Bot has "Reader" here — management plane only)
    │
    └── Storage Account: labreleasecmycrupi000oio
        ├── Tag: "deployment-principal-id"  <-- Stores the Bot's Object ID
        │
        ├── Container: site-release         <-- TARGET TO UNLOCK (Website files)
        │   ├── day-5-access-check.txt      <-- Test file uploaded after the fix
        │   └── release-approved.txt        <-- Approval file containing the flag
        │
        └── Container: release-audit        <-- MUST STAY BLOCKED (Private audit files)
```

---

## Before vs. After Permissions

| Action | Before (`Reader` on RG) | After (`+ Storage Blob Data Contributor` on `site-release`) |
| :--- | :---: | :---: |
| View storage account & tags | Allowed | Allowed |
| Upload/download files in **`site-release`** | Blocked | **Allowed** |
| List/read files in **`release-audit`** | Blocked | **Still Blocked** |
| Manage storage account or assign roles | Blocked | **Still Blocked** |

---

## Prerequisites

- [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli) (`az`) installed
- PowerShell terminal (keep the **same window** open so variables persist across logins)
- Credentials for the two service principals (secrets redacted below for security):
  - **Deployment Identity**: `2bf382ad-d86f-4286-baf8-5c8d5ffbea0f` / `<DEPLOYMENT_CLIENT_SECRET>`
  - **Access Administrator**: `38a93b58-1cf7-4d81-b22d-dee7735d5145` / `<ACCESS_ADMIN_CLIENT_SECRET>`
  - **Tenant ID**: `fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe`

> **Security Note:** Client secrets are redacted as placeholders in this file. Never commit real credentials or lab flags to a public repository.

---

## Step-by-Step Walkthrough

### Step 1: Sign in as the Deployment Identity (The Broken Bot)

```powershell
PS C:\Users\kllk> az login --service-principal --username 2bf382ad-d86f-4286-baf8-5c8d5ffbea0f --password "<DEPLOYMENT_CLIENT_SECRET>" --tenant fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe
```

```json
[
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe",
    "id": "4950f820-ccb9-435b-ae5e-17f6f5e53736",
    "isDefault": true,
    "managedByTenants": [],
    "name": "cybr-lab-pool-03",
    "state": "Enabled",
    "tenantId": "fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe",
    "user": {
      "name": "2bf382ad-d86f-4286-baf8-5c8d5ffbea0f",
      "type": "servicePrincipal"
    }
  }
]
```

List the resource groups this identity can see:

```powershell
PS C:\Users\kllk> az group list --output table
Name                                          Location    Status
--------------------------------------------  ----------  ---------
lab-cmycrupi000oiog0959c32pyc-release-access  eastus      Succeeded
```

- **What it does:** Lists every resource group accessible to the deployment identity in a readable table.
- **Expected:** Exactly 1 resource group ending in `-release-access`.

---

### Step 2: Inspect the Release Target & Save Info in Variables

Saving values in variables is cleaner, avoids typos, works with dynamic lab names, and reflects real-world Azure CLI usage.

Save the resource group and storage account names:

```powershell
PS C:\Users\kllk> $RELEASE_RESOURCE_GROUP = az group list --query "[?ends_with(name, '-release-access')].name | [0]" --output tsv
PS C:\Users\kllk> $RELEASE_RESOURCE_GROUP

PS C:\Users\kllk> $RELEASE_STORAGE_ACCOUNT = az storage account list --resource-group $RELEASE_RESOURCE_GROUP --query "[0].name" --output tsv
PS C:\Users\kllk> $RELEASE_STORAGE_ACCOUNT
```

Read the storage account tags:

```powershell
PS C:\Users\kllk> az storage account show --name $RELEASE_STORAGE_ACCOUNT --resource-group $RELEASE_RESOURCE_GROUP --query tags
```

```json
{
  "CostCenter": "Labs",
  "DeploymentId": "cmycrupi000oiog0959c32pyc",
  "Environment": "LabAccount",
  "LabScenario": "azure-repair-deployment-role",
  "Lifetime": "Temporary",
  "Name": "labreleasecmycrupi000oio",
  "Organization": "cybr",
  "Owner": "LabsTeam",
  "deployment-principal-id": "ff78ca73-3581-491f-9686-1873e6dea39c",
  "deployment-status": "blocked - missing blob data role",
  "release-owner": "m.chen",
  "target-container": "site-release"
}
```

#### PowerShell JMESPath Quoting Fix

Running `--query 'tags."deployment-principal-id"'` directly in Windows PowerShell strips the inner double quotes before Azure CLI receives the argument, causing a JMESPath parsing error:

```powershell
PS C:\Users\kllk> $DEPLOYMENT_OBJECT_ID = az storage account show --name $RELEASE_STORAGE_ACCOUNT --resource-group $RELEASE_RESOURCE_GROUP --query 'tags."deployment-principal-id"' --output tsv
ERROR: argument --query: invalid jmespath_type value: 'tags.deployment-principal-id'
To learn more about --query, please visit: 'https://learn.microsoft.com/cli/azure/query-azure-cli'
```

**Workaround:** Parse the JSON output natively with PowerShell's `ConvertFrom-Json`:

```powershell
PS C:\Users\kllk> $RELEASE_TAGS = az storage account show --name $RELEASE_STORAGE_ACCOUNT --resource-group $RELEASE_RESOURCE_GROUP --query tags --output json | ConvertFrom-Json
PS C:\Users\kllk> $DEPLOYMENT_OBJECT_ID = $RELEASE_TAGS.'deployment-principal-id'
```

Check the deployment identity's current role assignments on the resource group:

```powershell
PS C:\Users\kllk> az role assignment list --assignee-object-id $DEPLOYMENT_OBJECT_ID --resource-group $RELEASE_RESOURCE_GROUP --fill-principal-name false
```

```json
[
  {
    "createdBy": "8017aeb3-d49d-4fd6-91d0-a23f5ac72937",
    "createdOn": "2027-01-01T09:10:14.547714+00:00",
    "description": "",
    "id": "/subscriptions/4950f820-ccb9-435b-ae5e-17f6f5e53736/resourceGroups/lab-cmycrupi000oiog0959c32pyc-release-access/providers/Microsoft.Authorization/roleAssignments/628e130e-3e51-daca-c76f-e5930db99bf7",
    "name": "628e130e-3e51-daca-c76f-e5930db99bf7",
    "principalId": "ff78ca73-3581-491f-9686-1873e6dea39c",
    "principalType": "ServicePrincipal",
    "resourceGroup": "lab-cmycrupi000oiog0959c32pyc-release-access",
    "roleDefinitionId": "/subscriptions/4950f820-ccb9-435b-ae5e-17f6f5e53736/providers/Microsoft.Authorization/roleDefinitions/acdd72a7-3385-48ef-bd42-f606fba81ae7",
    "roleDefinitionName": "Reader",
    "scope": "/subscriptions/4950f820-ccb9-435b-ae5e-17f6f5e53736/resourceGroups/lab-cmycrupi000oiog0959c32pyc-release-access",
    "type": "Microsoft.Authorization/roleAssignments",
    "updatedBy": "8017aeb3-d49d-4fd6-91d0-a23f5ac72937",
    "updatedOn": "2027-01-01T09:10:14.547714+00:00"
  }
]
```

- **What it does:** Lists the roles the deployment identity currently holds on the resource group — here, only **`Reader`**.
- **Why `--fill-principal-name false`?** By default, Azure CLI queries Microsoft Graph to resolve principal IDs into display names. Because this restricted identity lacks Microsoft Graph permissions, skipping name resolution avoids an extra authorization error.

Save the storage account resource ID for scoping the role assignment in Step 4:

```powershell
PS C:\Users\kllk> $STORAGE_ACCOUNT_RESOURCE_ID = az storage account show --name $RELEASE_STORAGE_ACCOUNT --resource-group $RELEASE_RESOURCE_GROUP --query id --output tsv
```

---

### Step 3: Reproduce the Failure (Confirm the Diagnosis)

Try uploading a test file to `site-release` using Azure RBAC (`--auth-mode login`):

```powershell
PS C:\Users\kllk> az storage blob upload --account-name $RELEASE_STORAGE_ACCOUNT --container-name site-release --name day-5-access-check.txt --data "Day 5 role repair complete" --auth-mode login --overwrite true
Argument '--data' is in preview and under development. Reference and support levels: https://aka.ms/CLI_refstatus

You do not have the required permissions needed to perform this operation.
Depending on your operation, you may need to be assigned one of the following roles:
    "Storage Blob Data Owner"
    "Storage Blob Data Contributor"
    "Storage Blob Data Reader"
    "Storage Queue Data Contributor"
    "Storage Queue Data Reader"
    "Storage Table Data Contributor"
    "Storage Table Data Reader"

If you want to use the old authentication method and allow querying for the right account key, please use the "--auth-mode" parameter and "key" value.
```

| Flag | Purpose |
| :--- | :--- |
| `--container-name site-release` | Destination container |
| `--name day-5-access-check.txt` | Name of the blob to create |
| `--data "Day 5 role repair complete"` | File contents |
| `--auth-mode login` | Enforces Entra ID / Azure RBAC instead of storage account keys |
| `--overwrite true` | Replaces the blob if it already exists |

- **Result:** Fails as expected (`AuthorizationPermissionMismatch`). `Reader` grants visibility into the storage account resource (management plane), **not** access to the blobs inside it (data plane).

---

### Step 4: Switch to the Access Administrator & Assign the Role

Because of separation of duties, the deployment identity cannot grant itself permissions. Sign in as the access administrator:

> **Note:** Switching accounts with `az login` does **not** clear your PowerShell variables (`$DEPLOYMENT_OBJECT_ID`, `$STORAGE_ACCOUNT_RESOURCE_ID`, etc.).

```powershell
PS C:\Users\kllk> az login --service-principal --username 38a93b58-1cf7-4d81-b22d-dee7735d5145 --password "<ACCESS_ADMIN_CLIENT_SECRET>" --tenant fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe
```

```json
[
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe",
    "id": "4950f820-ccb9-435b-ae5e-17f6f5e53736",
    "isDefault": true,
    "managedByTenants": [],
    "name": "cybr-lab-pool-03",
    "state": "Enabled",
    "tenantId": "fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe",
    "user": {
      "name": "38a93b58-1cf7-4d81-b22d-dee7735d5145",
      "type": "servicePrincipal"
    }
  }
]
```

Assign **`Storage Blob Data Contributor`** scoped **strictly** to the `site-release` container:

```powershell
PS C:\Users\kllk> az role assignment create --assignee-object-id $DEPLOYMENT_OBJECT_ID --assignee-principal-type ServicePrincipal --role "Storage Blob Data Contributor" --scope "$STORAGE_ACCOUNT_RESOURCE_ID/blobServices/default/containers/site-release"
```

```json
{
  "condition": null,
  "conditionVersion": null,
  "createdBy": null,
  "createdOn": "2027-01-01T09:37:29.750161+00:00",
  "delegatedManagedIdentityResourceId": null,
  "description": null,
  "id": "/subscriptions/4950f820-ccb9-435b-ae5e-17f6f5e53736/resourceGroups/lab-cmycrupi000oiog0959c32pyc-release-access/providers/Microsoft.Storage/storageAccounts/labreleasecmycrupi000oio/blobServices/default/containers/site-release/providers/Microsoft.Authorization/roleAssignments/d78b48dd-f438-4190-96a5-526ba7d895f6",
  "name": "d78b48dd-f438-4190-96a5-526ba7d895f6",
  "principalId": "ff78ca73-3581-491f-9686-1873e6dea39c",
  "principalType": "ServicePrincipal",
  "resourceGroup": "lab-cmycrupi000oiog0959c32pyc-release-access",
  "roleDefinitionId": "/subscriptions/4950f820-ccb9-435b-ae5e-17f6f5e53736/providers/Microsoft.Authorization/roleDefinitions/ba92f5b4-2d11-453d-a403-e96b0029c9fe",
  "scope": "/subscriptions/4950f820-ccb9-435b-ae5e-17f6f5e53736/resourceGroups/lab-cmycrupi000oiog0959c32pyc-release-access/providers/Microsoft.Storage/storageAccounts/labreleasecmycrupi000oio/blobServices/default/containers/site-release",
  "systemData": null,
  "type": "Microsoft.Authorization/roleAssignments",
  "updatedBy": "7a5d4593-e95e-473d-9568-68020d396827",
  "updatedOn": "2027-01-01T09:37:29.909159+00:00"
}
```

- **Check the `scope` field:** It ends in `/blobServices/default/containers/site-release`, confirming access applies **only** to `site-release` — not the entire storage account, resource group, or `release-audit`.

---

### Step 5: Switch Back to the Deployment Identity & Prove the Fix

```powershell
PS C:\Users\kllk> az login --service-principal --username 2bf382ad-d86f-4286-baf8-5c8d5ffbea0f --password "<DEPLOYMENT_CLIENT_SECRET>" --tenant fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe
```

```json
[
  {
    "cloudName": "AzureCloud",
    "homeTenantId": "fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe",
    "id": "4950f820-ccb9-435b-ae5e-17f6f5e53736",
    "isDefault": true,
    "managedByTenants": [],
    "name": "cybr-lab-pool-03",
    "state": "Enabled",
    "tenantId": "fc5c9ede-fd67-4b68-be5f-630d0ebb2dfe",
    "user": {
      "name": "2bf382ad-d86f-4286-baf8-5c8d5ffbea0f",
      "type": "servicePrincipal"
    }
  }
]
```

> **Tip:** Azure RBAC changes can take up to **10 minutes** to propagate. If Test 1 still fails initially, wait 1 minute, sign in again as the deployment identity, and retry.

#### Test 1: Upload to `site-release` (MUST SUCCEED)

```powershell
PS C:\Users\kllk> az storage blob upload --account-name $RELEASE_STORAGE_ACCOUNT --container-name site-release --name day-5-access-check.txt --data "Day 5 role repair complete" --auth-mode login --overwrite true
Argument '--data' is in preview and under development. Reference and support levels: https://aka.ms/CLI_refstatus
Finished[#############################################################]  100.0000%
```

```json
{
  "client_request_id": "314d90be-05c7-11f2-9fa4-388d3d902a67",
  "content_md5": "fG58KrpU4B4UcCochhb3Zw==",
  "date": "2027-01-01T09:39:09+00:00",
  "encryption_key_sha256": null,
  "encryption_scope": null,
  "etag": "\"0x8DF67EB161D7BA9\"",
  "lastModified": "2027-01-01T09:39:09+00:00",
  "request_id": "3a23579f-501e-0049-38d3-993443000000",
  "request_server_encrypted": true,
  "structured_body": null,
  "version": "2026-04-06",
  "version_id": null
}
```

**Status:** Passed — upload to `site-release` succeeded.

#### Test 2: List `release-audit` (MUST FAIL)

```powershell
PS C:\Users\kllk> az storage blob list --account-name $RELEASE_STORAGE_ACCOUNT --container-name release-audit --auth-mode login --output table

You do not have the required permissions needed to perform this operation.
Depending on your operation, you may need to be assigned one of the following roles:
    "Storage Blob Data Owner"
    "Storage Blob Data Contributor"
    "Storage Blob Data Reader"
    "Storage Queue Data Contributor"
    "Storage Queue Data Reader"
    "Storage Table Data Contributor"
    "Storage Table Data Reader"

If you want to use the old authentication method and allow querying for the right account key, please use the "--auth-mode" parameter and "key" value.
```

**Status:** Passed — `release-audit` remains blocked, confirming least-privilege scoping.

#### Test 3: Download the Approval File (MUST SUCCEED)

```powershell
PS C:\Users\kllk> az storage blob download --account-name $RELEASE_STORAGE_ACCOUNT --container-name site-release --name release-approved.txt --file release-approved.txt --auth-mode login
Finished[#############################################################]  100.0000%
```

```json
{
  "container": "site-release",
  "content": "",
  "contentMd5": null,
  "deleted": false,
  "encryptedMetadata": null,
  "encryptionKeySha256": null,
  "encryptionScope": null,
  "hasLegalHold": null,
  "hasVersionsOnly": null,
  "immutabilityPolicy": {
    "expiryTime": null,
    "policyMode": null
  },
  "isAppendBlobSealed": null,
  "isCurrentVersion": null,
  "lastAccessedOn": null,
  "metadata": {},
  "name": "release-approved.txt",
  "objectReplicationDestinationPolicy": null,
  "objectReplicationSourceProperties": [],
  "properties": {
    "appendBlobCommittedBlockCount": null,
    "blobTier": null,
    "blobTierChangeTime": null,
    "blobTierInferred": null,
    "blobType": "BlockBlob",
    "contentLength": 291,
    "contentRange": "bytes 0-290/291",
    "contentSettings": {
      "cacheControl": null,
      "contentDisposition": null,
      "contentEncoding": null,
      "contentLanguage": null,
      "contentMd5": null,
      "contentType": "text/plain"
    },
    "copy": {
      "completionTime": null,
      "destinationSnapshot": null,
      "id": null,
      "incrementalCopy": null,
      "progress": null,
      "source": null,
      "status": null,
      "statusDescription": null
    },
    "creationTime": "2027-01-01T09:10:45+00:00",
    "deletedTime": null,
    "etag": "\"0x8DF67E71EC2F032\"",
    "lastModified": "2027-01-01T09:10:46+00:00",
    "lease": {
      "duration": null,
      "state": "available",
      "status": "unlocked"
    },
    "pageBlobSequenceNumber": null,
    "pageRanges": null,
    "rehydrationStatus": null,
    "remainingRetentionDays": null,
    "serverEncrypted": true
  },
  "rehydratePriority": null,
  "requestServerEncrypted": true,
  "snapshot": null,
  "tagCount": null,
  "tags": null,
  "versionId": null
}
```

**Status:** Passed — `release-approved.txt` downloaded locally.

---

### Step 6: Read the Flag

```powershell
PS C:\Users\kllk> Get-Content release-approved.txt
```

Submit the flag shown inside the file (keep actual lab flags out of public repos).

---

## Key Takeaways

- **Management Plane ≠ Data Plane:** `Reader` lets you view Azure resource metadata and tags, not read or write blobs inside a Storage Account.
- **Least-Privilege Role:** `Storage Blob Data Contributor` grants blob read/write/delete without granting storage account management or role-assignment privileges.
- **Container-Level Scoping:** Assigning roles to `.../blobServices/default/containers/site-release` prevents lateral access to sibling containers such as `release-audit`.
- **Separation of Duties:** The deployment identity cannot elevate its own permissions; an access administrator must perform the assignment.
- **PowerShell Quoting:** When JMESPath expressions require nested double quotes (like hyphenated tag keys), piping `--output json | ConvertFrom-Json` is a reliable cross-version workaround.
