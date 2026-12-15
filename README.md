# Business Onboarding Automation

A workflow connecting HubSpot, Make, and Google Drive to standardize initial client folder setup after a deal is marked Closed Won.

## Project overview

Client onboarding at Vontavius Tech Support averages approximately three hours, including forms and administrative coordination. This project focuses on one repeatable part of that process: creating a consistent Google Drive folder structure when a deal reaches the **Closed Won** stage in HubSpot.

The automation is designed to reduce repetitive setup work and give each new client a standardized starting point. It does not automate the entire onboarding process.

## Technology stack

- **HubSpot:** CRM deal records and associated contact/company information.
- **Make:** Workflow orchestration, module execution, and scheduling.
- **Google Drive:** Main client folder and standard subfolder creation.

## Workflow architecture

1. Make monitors HubSpot for deals that reach **Closed Won**.
2. The workflow creates a Google Drive parent folder using the HubSpot deal name.
3. It creates seven standard subfolders inside that parent folder.
4. The scenario ends after the seventh subfolder action.

```mermaid
flowchart TD
    A[HubSpot: Watch Closed Won Deals] --> B[Create Google Drive parent folder]
    B --> C[Contract]
    C --> D[Client Submitted Info]
    D --> E[Meetings]
    E --> F[Kickoff Call]
    F --> G[Website]
    G --> H[Social Media]
    H --> I[Other Digital Assets]
    I --> J[Scenario ends]
```

## Standard folder structure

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

**Naming note:** The parent folder is initially created using the HubSpot deal name. It is manually renamed to the client or company name in the current process.

## Scheduling configuration

The scenario is configured to run every two hours on business days, Monday through Friday, during the 8:00 AM to 5:00 PM Central Time window. The schedule was adjusted from an hourly interval to reduce unnecessary executions and manage Make credit consumption.

## Current implementation status

| Component | Status |
|---|---|
| HubSpot Closed Won trigger | Configured |
| Google Drive parent folder creation | Configured |
| Seven standard subfolder actions | Configured |
| Business-day schedule | Configured |
| Automatic parent-folder renaming | Not implemented. Manual step |
| Duplicate-run prevention | Not confirmed |
| End-to-end folder-creation test | Successfully completed |

The updated scenario has successfully completed a test confirming creation of the parent folder and all seven subfolders. Duplicate-run prevention, error recovery, and production edge cases have not yet been verified. The full client onboarding process is not automated.

## Business impact

The workflow standardizes initial client folder preparation and reduces repetitive administrative setup. The overall onboarding process averages approximately three hours, including forms. Time saved specifically by this folder-creation automation has not yet been measured.

## Security and data handling

- Use test records and non-sensitive sample data when validating the workflow.
- Do not commit client names, contact details, deal information, private folder URLs, API keys, access tokens, or credentials.
- Keep connected-app credentials in the secure connection settings of HubSpot, Make, and Google Drive.
- Review Google Drive sharing and access permissions separately for each client.

## Potential next improvements

- Implement and verify duplicate-run prevention.
- Add error handling for partially completed folder creation.
- Evaluate using the associated company name for the parent folder at creation time.
- Document additional reliability tests, including duplicate-trigger and partial-failure behavior.
- Measure actual time saved by the folder setup automation.
- Add a sanitized workflow screenshot after removing client and account information.

## Author

**Vontavius Hurd**  
AI Strategy · Automation · Technology Innovation
