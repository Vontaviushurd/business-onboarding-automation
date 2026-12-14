# Workflow Architecture

## System components

| System | Responsibility |
|---|---|
| HubSpot | Source of deal stage and associated CRM records |
| Make | Detects qualifying deals, retrieves related records, and orchestrates folder creation |
| Google Drive | Stores the client parent folder and its standard subfolders |

## Execution sequence

1. **Trigger:** Make watches HubSpot deals for the Closed Won stage.
2. **Contact lookup:** The deal ID is used to retrieve the associated contact record.
3. **Company lookup:** The deal ID is used to retrieve the associated company record.
4. **Parent folder:** Make creates a Google Drive folder using the HubSpot deal name.
5. **Subfolder creation:** Make creates the seven standard subfolders in sequence.
6. **Completion:** The scenario ends after the final subfolder action.

## Sequence diagram

```mermaid
sequenceDiagram
    participant H as HubSpot
    participant M as Make
    participant D as Google Drive

    M->>H: Watch Closed Won deals
    H-->>M: Deal record and deal ID
    M->>H: Retrieve associated contact
    H-->>M: Contact record
    M->>H: Retrieve associated company
    H-->>M: Company record
    M->>D: Create parent folder using deal name
    D-->>M: Parent folder created
    loop Seven standard folders
        M->>D: Create next subfolder
        D-->>M: Subfolder creation result
    end
    Note over M,D: Scenario ends after the seventh subfolder
```

## Drive folder convention

```text
Client Folder
├── Contract
├── Client Submitted Info
├── Meetings
├── Kickoff Call
├── Website
├── Social Media
└── Other Digital Assets
```

The parent folder is currently created from the HubSpot deal name and manually renamed to the client or company name afterward.

## Schedule

Configured for a two-hour interval, Monday through Friday, within the 8:00 AM to 5:00 PM Central Time window. This replaced an hourly schedule to better manage Make operations.

## Known boundaries

- The workflow creates folders. It does not complete forms, send onboarding emails, or automate the entire client onboarding process.
- Parent-folder renaming remains manual.
- Duplicate-run prevention has not been confirmed.
- Error recovery and end-to-end production validation still need documentation.
