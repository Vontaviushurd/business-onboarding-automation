# Workflow Architecture

## System components

| System | Responsibility |
|---|---|
| HubSpot | Source of deal stage and associated CRM records |
| Make | Detects qualifying deals and orchestrates folder creation |
| Google Drive | Stores the client parent folder and its standard subfolders |

## Execution sequence

1. **Trigger:** Make watches HubSpot deals for the Closed Won stage.
2. **Parent folder:** Make creates a Google Drive folder using the HubSpot deal name.
3. **Subfolder creation:** Make creates the seven standard subfolders in sequence.
4. **Completion:** The scenario ends after the final subfolder action.

## Sequence diagram

```mermaid
sequenceDiagram
    participant H as HubSpot
    participant M as Make
    participant D as Google Drive

    M->>H: Watch Closed Won deals
    H-->>M: Deal record and deal ID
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
- A test run successfully created the parent folder and all seven subfolders.
- Duplicate-run prevention has not been confirmed.
- Error recovery and production edge cases still need testing.
