# Implementation Notes

## Trigger and CRM retrieval

The Make scenario monitors HubSpot deals for the **Closed Won** stage. The original Closed Won trigger starts the folder-creation workflow directly. Separate HubSpot contact and company lookup modules were removed from the streamlined scenario.

## Google Drive actions

After retrieving the associated CRM records, the scenario creates a parent folder in Google Drive using the HubSpot deal name. It then creates these seven subfolders:

1. Contract
2. Client Submitted Info
3. Meetings
4. Kickoff Call
5. Website
6. Social Media
7. Other Digital Assets

The scenario ends after the seventh subfolder action.

## Scheduling

The configured schedule is every two hours, Monday through Friday, from 8:00 AM to 5:00 PM Central Time. The interval was changed from hourly to reduce unnecessary Make executions and manage credit consumption.

## Manual operational step

The parent folder is initially named after the HubSpot deal. A team member manually renames it to the client or company name. Automatic naming from the associated company record is a potential future enhancement.

## Configuration checklist

- [x] HubSpot Closed Won trigger configured
- [x] Google Drive parent folder action configured
- [x] Seven subfolder creation actions configured
- [x] Business-day schedule configured
- [ ] Duplicate-run prevention verified
- [ ] Error handling and recovery documented
- [x] Test run confirmed parent folder and all seven subfolders were created
- [ ] Duplicate-trigger behavior tested
- [ ] Partial-failure recovery tested

## Credentials and privacy

The repository intentionally excludes live credentials, client records, private Drive links, and account identifiers. Connected-app credentials should remain stored in Make's secure connection settings.
